# 🔑 KeyService Setup

### Purpose

At this stage, you install the client-hosted `KeyService` and the database required for it to operate.

After completing this stage, the following services will be running on the client server:

* `keyservice`
* `postgresql`

`KeyService` will be reachable only via the client's internal VPN address, while the database will be available only locally on the server.

***

### Before you begin

Before installation, make sure the infrastructure stage has already been completed:

* the server is prepared;
* Docker is installed;
* WireGuard is installed;
* the tunnel between Monocrypt and the client server is up;
* the client VPN IP is available on the server;
* the `ip a show wg0` command displays the internal VPN address.

***

### What will be installed

During this stage:

* a working directory for `KeyService` is created;
* an `.env` file with environment variables is placed on the server;
* a `docker-compose.yml` file is created;
* the `postgresql` container is started;
* the `key_db` database is created;
* the `keyservice` container is started;
* service availability via the VPN IP is verified.

***

### Runtime model

In this configuration:

* `keyservice` listens on port `3001` inside the container;
* it is published externally only on the client VPN IP:
* `10.20.0.2:3010 -> 3001`
* `postgresql` is published locally only:
* `127.0.0.1:5432 -> 5432`

This means:

* Monocrypt can access `KeyService` at:
* `http://10.20.0.2:3010`
* the database is not exposed externally and remains available only inside the client server.

***

### Step 1. Prepare directories

Create the working directories:

```bash
sudo mkdir -p /var/lib/docker/app/envs/keyservice
```

Move to the working directory:

```bash
cd /var/lib/docker/app
```

#### Why this is needed

* `/var/lib/docker/app/envs/keyservice` stores the `.env` file;
* `/var/lib/docker/app` stores `docker-compose.yml` and is used to run the containers.

***

### Step 2. Prepare the `.env` file

Create the `.env` file:

```bash
nano /var/lib/docker/app/envs/keyservice/.env
```

Populate it with the values provided by the Monocrypt team.

Example:

```dotenv
# App
DEPLOY_PORT=3001
IS_SIGNATURE=true
API_KEY=mFg2SQ4LdxldU7UQAsW4Zwznb88A7P2mMjg4R5qJqjFe7Mc8OeXQjpDhf1IcgVxP
SYSTEM_SECRET=your_custom_secret_key
CORS=*
APP_SENTRY_DSN=your_sentry_url // not required

# Database
DATABASE_URL=postgres://admin:admin@postgresql:5432/key_db
MAX_DATABASE_CONNECTION=2000
ACQUIRE=600000
IDLE=300000

# Blockchain Nodes
# TRON
TRON_FULL_HOST=http://{{TRON_NODE}}:8090
# ETH
ETH_NETWORK_URL={{ETH_NODE}}
#ETH_ALCHEMY_URL=eth-sepolia.g.alchemy.com/v2/9BdOXee4kPJR6Yl0vAkFv

# BTC
BTC_WALLET_PASSWORD={{YOUR_RPC_PASSWORD}}
BTC_WALLET_NAME={{BTC_WALLET_NAME}}

# Bitcoin Core rpc
BITCOIN_NETWORK_ID=mainnet
BITCOIN_NETWORK_HOST=BTC_NODE
BITCOIN_NETWORK_PORT=18332
BITCOIN_RPC_USERNAME={{BTC_USER}}
BITCOIN_RPC_PASSWORD={{BTC_PASSWORD}}

HCV_ENABLE=false
HCV_URL=your_hashicorp_url
HCV_TOKEN=token
HCV_CLIENT=name
```

#### Important

The values above are only a template.\
Use the actual parameters provided by the Monocrypt team.

***

### Step 3. Create `docker-compose.yml`

Create the file:

```bash
nano /var/lib/docker/app/docker-compose.yml
```

Add the following configuration:

```yml
version: "3.8"

services:
  keyservice:
    image: monocrypt/keyservice
    restart: always
    labels:
      logging: "true"
    container_name: keyservice
    volumes:
      - /var/lib/docker/app/envs/keyservice/.env:/usr/app/.env
    logging:
      driver: "json-file"
      options:
        max-size: "10M"
    depends_on:
      - postgresql
    ports:
      - 10.20.0.2:3010:3001

  postgresql:
    image: postgres
    restart: always
    container_name: postgresql
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin # your security password #
      PGDATA: /var/lib/postgresql/data/pgdata
    command: postgres -c 'max_connections=500'
    ports:
      - 127.0.0.1:5432:5432
    volumes:
      - postgresql:/var/lib/postgresql/data/pgdata

volumes:
  postgresql:
```

***

### Important note about the database

In this configuration, the **`key_db` database must be created separately**.

After `postgresql` starts, create the `key_db` database manually.

This step is mandatory.

***

### Step 4. Start PostgreSQL

Start the database container first:

```bash
cd /var/lib/docker/app
docker compose up -d postgresql
```

Check that the container is running:

```bash
docker logs -f postgresql --tail=50
```

***

### Step 5. Create the `key_db` database

After PostgreSQL starts, run:

```bash
docker exec -it postgresql psql -U admin -d postgres -c "CREATE DATABASE key_db;"
```

#### Verification

Check the database list:

```bash
docker exec -it postgresql psql -U admin -d postgres -c "\l"
```

The following database should appear in the list:

```bash
key_db
```

#### If the database already exists

If you see an error like:

```text
ERROR:  database "key_db" already exists
```

that means the database has already been created and you can continue to the next step.

***

### Step 6. Start KeyService

Once the `key_db` database has been created, start the full stack:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps -a
```

The following containers should be running:

* `keyservice`
* `postgresql`

***

### Step 7. Verify port publishing

Check that `keyservice` is published only on the client VPN IP:

```bash
sudo ss -ltnp | grep 3010
```

Expected result:

```bash
10.20.0.2:3010
```

This confirms that the service is reachable only via the client's internal VPN address and is not exposed on all server interfaces.

***

### Step 8. Local KeyService check

Run the following on the client server:

```bash
curl -v http://10.20.0.2:3010
```

If the service is working correctly, you should receive an application response.

***

### Step 9. Availability check from the Monocrypt side

After the local verification, the **Monocrypt** team should verify service availability from their side using the client VPN IP:

```bash
curl -v http://10.20.0.2:3010
```

If a response is received, then:

* the tunnel is working;
* the port is published correctly;
* `keyservice` is reachable from Monocrypt Processing over the internal address.

***

### Step 10. Check the logs

On the first successful startup with a valid database connection, the service should run all migrations. The logs should contain output similar to:

```text
docker logs keyservice --tail=100

yarn run v1.22.18
$ sequelize-cli db:migrate

Sequelize CLI [Node: 16.15.0, CLI: 6.6.1, ORM: 6.32.1]

Loaded configuration file "config/config.js".
Using environment "development".
(node:29) [SEQUELIZE0004] DeprecationWarning: A boolean value was passed to options.operatorsAliases. This is a no-op with v5 and should be removed.
(Use `node --trace-deprecation ...` to show where the warning was created)
== 20200522081141-coinTypes: migrating =======
== 20200522081141-coinTypes: migrated (0.018s)

== 20200522091125-keys: migrating =======
== 20200522091125-keys: migrated (0.009s)

Done in 0.68s.
```

***

### What counts as a successful result

The `KeyService` installation stage is considered complete if:

* the `.env` file is in place;
* `docker-compose.yml` has been created;
* the `postgresql` container is running;
* the `key_db` database has been created;
* the `keyservice` container is running;
* `keyservice` is listening on `10.20.0.2:3010`;
* the service responds locally on the client server;
* the service is reachable from Monocrypt over the VPN IP.

***

### Service update

To update the images, use:

```bash
cd /var/lib/docker/app
docker compose pull keyservice
docker compose stop keyservice
docker compose up -d keyservice
```

***

### Common issues

#### 1. The `key_db` database was not created

Symptoms:

* `keyservice` does not start;
* the logs contain database-connection errors.

Solution:

```bash
docker exec -it postgresql psql -U admin -d postgres -c "CREATE DATABASE key_db;"
```

#### 2. Incorrect `depends_on` configuration

Symptoms:

* `docker compose` reports an unknown service;
* `keyservice` starts incorrectly.

Solution:\
Make sure the configuration contains:

```yaml
depends_on:
  - postgresql
```

#### 3. The port is not published on the VPN IP

Symptoms:

* the service listens on more than the internal address.

Solution:\
Make sure the `ports` section contains:

```yaml
- 10.20.0.2:3010:3001
```

and not:

```yaml
- 3010:3001
```

#### 4. Monocrypt cannot reach the service

Symptoms:

* the service works locally;
* from the Monocrypt side, `curl` hangs or times out.

Check the following:

* the WireGuard tunnel;
* `AllowedIPs`;
* routing through `wg0`;
* the firewall;
* that the service is actually listening on `10.20.0.2:3010`.
