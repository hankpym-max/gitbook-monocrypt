# 🔑 Установка KeyService

### Назначение

На этом этапе выполняется установка клиентского `KeyService` и  базы данных, необходимой для его работы.

После завершения этого этапа на сервере клиента будут запущены:

* `keyservice`
* `postgresql`

`KeyService` будет доступен только по внутреннему VPN-адресу клиента, а база данных — только локально на сервере.

***

### Перед началом

Перед установкой убедитесь, что уже завершен инфраструктурный этап:

* сервер подготовлен;
* Docker установлен;
* WireGuard установлен;
* туннель между Monocrypt и сервером клиента поднят;
* VPN IP клиента доступен на сервере;
* команда `ip a show wg0` показывает внутренний VPN-адрес клиента.

***

### Что будет установлено

В рамках этого этапа:

* создается директория для `KeyService`;
* размещается `.env` файл с переменными окружения;
* создается `docker-compose.yml`;
* запускается контейнер `postgresql`;
* создается база данных `key_db`;
* запускается контейнер `keyservice`;
* выполняется проверка доступности сервиса по VPN IP.

***

### Схема работы

В данной конфигурации:

* `keyservice` слушает на порту `3001` внутри контейнера;
* наружу он публикуется только на VPN IP клиента:
  * `10.20.0.2:3010 -> 3001`
* `postgresql` публикуется только локально:
  * `127.0.0.1:5432 -> 5432`

Это означает:

* Monocrypt сможет обращаться к `KeyService` по адресу:
  * `http://10.20.0.2:3010`
* база данных не будет доступна извне и останется только внутри сервера клиента.

***

### Шаг 1. Подготовка директорий

Создайте рабочие директории:

```bash
sudo mkdir -p /var/lib/docker/app/envs/keyservice
```

Перейдите в рабочую директорию:

```bash
cd /var/lib/docker/app
```

#### Зачем это нужно

* `/var/lib/docker/app/envs/keyservice` — хранение `.env` файла;
* `/var/lib/docker/app` — хранение `docker-compose.yml` и запуск контейнеров.

***

### Шаг 2. Подготовка `.env` файла

Создайте `.env` файл:

```bash
nano /var/lib/docker/app/envs/keyservice/.env
```

Заполните его значениями, полученными от команды Monocrypt.

Пример:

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

#### Важно

Значения в примере приведены только как шаблон.\
Используйте реальные параметры, выданные командой Monocrypt.

***

### Шаг 3. Создание `docker-compose.yml`

Создайте файл:

```bash
nano /var/lib/docker/app/docker-compose.yml
```

Добавьте следующий конфиг:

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
      POSTGRES_PASSWORD: admin # your sequrity password #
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

### Важное замечание по базе данных

В этой конфигурации **база `key_db` должна быть создана отдельно**.

Поэтому после запуска `postgresql` нужно вручную создать базу `key_db`.

Это обязательный шаг.

***

### Шаг 4. Запуск PostgreSQL

Запустите сначала контейнер с базой данных:

```bash
cd /var/lib/docker/app
docker compose up -d postgresql
```

Проверьте, что контейнер поднялся:

```bash
docker logs -f postgresql --tail=50
```

***

### Шаг 5. Создание базы данных `key_db`

После запуска PostgreSQL выполните команду:

```bash
docker exec -it postgresql psql -U admin -d postgres -c "CREATE DATABASE key_db;"
```

#### Проверка

Проверьте список баз:

```bash
docker exec -it postgresql psql -U admin -d postgres -c "\l"
```

В списке должна появиться база:

```bash
key_db
```

#### Если база уже существует

Если вы видите ошибку вида:

```
ERROR:  database "key_db" already exists
```

это означает, что база уже создана, и можно переходить к следующему шагу.

***

### Шаг 6. Запуск KeyService

После того как база `key_db` создана, запустите весь стек:

```
docker compose up -d
```

Проверьте статус контейнеров:

```
docker compose ps -a
```

Ожидается, что будут запущены:

* `keyservice`
* `postgresql`

***

### Шаг 7. Проверка публикации порта

Проверьте, что `keyservice` опубликован только на VPN IP клиента:

```
sudo ss -ltnp | grep 3010
```

Ожидаемый результат:

```
10.20.0.2:3010
```

Это означает, что сервис доступен только по внутреннему VPN-адресу клиента и не публикуется на всех интерфейсах сервера.

***

### Шаг 8. Локальная проверка KeyService

На сервере клиента выполните:

```
curl -v http://10.20.0.2:3010
```

Если сервис работает корректно, вы должны получить ответ от приложения.

***

### Шаг 9. Проверка доступности со стороны Monocrypt

После локальной проверки команда **Monocrypt** должна проверить доступность сервиса со своей стороны по VPN IP клиента:

```
curl -v http://10.20.0.2:3010
```

Если ответ получен, значит:

* туннель работает;
* порт опубликован корректно;
* `keyservice` доступен Monocrypt processing по внутреннему адресу.

***

### Шаг 10. Проверка логов

При успешном подключении к БД и первом старте должен выполнить все миграции, в логах должно быть:

```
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

### Что считается успешным результатом

Этап установки `KeyService` считается завершенным, если:

* `.env` файл размещен;
* `docker-compose.yml` создан;
* контейнер `postgresql` запущен;
* база `key_db` создана;
* контейнер `keyservice` запущен;
* `keyservice` слушает `10.20.0.2:3010`;
* сервис отвечает локально на сервере клиента;
* сервис доступен со стороны Monocrypt по VPN IP.

***

### Обновление сервиса

Для обновления образов используйте:

```
cd /var/lib/docker/app
docker compose pull keyservice
docker compose stop keyservice
docker compose up -d keyservice
```

***

### Частые ошибки

#### 1. База `key_db` не создана

Симптом:

* `keyservice` не стартует;
* в логах ошибки подключения к базе.

Решение:

```
docker exec -it postgresql psql -U admin -d postgres -c "CREATE DATABASE key_db;"
```

#### 2. Ошибка в `depends_on`

Симптом:

* `docker compose` ругается на неизвестный сервис;
* `keyservice` запускается некорректно.

Решение:\
Убедитесь, что используется:

```
depends_on:
  - postgresql
```

#### 3. Порт опубликован не на VPN IP

Симптом:

* сервис слушает не только внутренний адрес.

Решение:\
Убедитесь, что в `ports` указано:

```
- 10.20.0.2:3010:3001
```

а не:

```
- 3010:3001
```

#### 4. Monoсrypt не может достучаться до сервиса

Симптом:

* локально сервис работает;
* со стороны Monoсrypt `curl` висит или timeout.

Проверьте:

* WireGuard-туннель;
* `AllowedIPs`;
* маршрут через `wg0`;
* firewall;
* что сервис действительно слушает `10.20.0.2:3010`.
