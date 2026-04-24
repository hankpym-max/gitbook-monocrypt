# 🛠️ Infrastructure Setup

This guide describes how to prepare the client server for **Non-Custody** mode in Monocrypt.

At this stage, the base infrastructure is configured:

* preparing the Linux server;
* installing Docker;
* installing and configuring WireGuard;
* creating a secure tunnel between Monocrypt and the client server;
* verifying network reachability of the client environment.

After completing this stage, the client server will be ready for `KeyService` installation.

***

### What will be configured

By the end of this guide:

* Docker will be installed on the client server;
* a VPN tunnel between Monocrypt and the client environment will be up;
* Monocrypt will be able to access the client-hosted `KeyService` via its internal VPN address;
* no public access to `KeyService` will be required.

***

### Server requirements

To host `KeyService`, use a dedicated Linux server.

#### Recommended requirements

* **CPU:** 8 vCPU
* **RAM:** 8 GB
* **Disk:** 160 GB SSD
* **OS:** Ubuntu 24.04 LTS
* **Network:** stable connectivity with no restrictions on inbound or outbound UDP traffic required by WireGuard

#### Additional requirements

The client server must:

* be dedicated to `KeyService` or used within an isolated environment;
* be able to open a UDP port for WireGuard;
* have persistent internet connectivity.

***

### What to prepare in advance

Before installation, prepare the following.

#### From Monocrypt

Monocrypt provides the client with:

* the public IP address of the Monocrypt server;
* the Monocrypt WireGuard public key;
* the Monocrypt internal VPN address;
* the client internal VPN address.

#### Example VPN network

This guide uses the following example addresses:

* **Monocrypt VPN IP:** `10.20.0.1`
* **Client VPN IP:** `10.20.0.2`

These values may differ in your environment. Use only the addresses provided by the **Monocrypt** team.

***

### Network scheme

In Non-Custody mode, Monocrypt communicates with `KeyService` over a private VPN channel.

Example scheme:

```text
Monocrypt --> WireGuard tunnel --> Client Server (VPN IP) --> KeyService
```

In this model:

* `KeyService` is hosted on the client side;
* Monocrypt does not use a public endpoint to reach `KeyService`;
* communication runs through the internal VPN IP over a WireGuard tunnel.

***

### Step 1. Prepare the server

Connect to the client server over SSH and update the system:

```bash
sudo apt update && sudo apt upgrade -y
```

After that, install the base packages:

```bash
sudo apt install -y ca-certificates curl gnupg lsb-release ufw
```

#### Why this is needed

* `ca-certificates` for correct HTTPS communication;
* `curl` for network checks and downloading files;
* `gnupg` for repository keys;
* `lsb-release` for identifying the OS version;
* `ufw` for basic firewall configuration.

***

### Step 2. Configure the firewall

Allow SSH and the WireGuard port:

```bash
sudo ufw allow 51820/udp
sudo ufw enable
sudo ufw status
```

#### Why this is needed

* `51820/udp` is used by WireGuard for the tunnel between Monocrypt and the client server.

At this stage, you do **not** need to expose the `KeyService` port publicly.

***

### Step 3. Install Docker

Remove potential conflicting packages:

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt remove -y $pkg
done
```

Add the official Docker repository:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Update package lists and install Docker:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Enable Docker on startup:

```bash
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
```

Verify the installation:

```bash
sudo docker version
sudo docker compose version
```

#### Why this is needed

`KeyService` is deployed as a Docker container.\
Docker provides:

* standardized service startup;
* simpler updates;
* environment isolation;
* predictable deployment behavior.

***

### Step 4. Install WireGuard

Install WireGuard:

```bash
sudo apt update
sudo apt install -y wireguard
```

#### Why this is needed

WireGuard is used to create the secure tunnel between **Monocrypt** and the client server.

Through this tunnel, **Monocrypt** reaches `KeyService` using the internal VPN address.

***

### Step 5. Generate WireGuard keys

On the client server, generate a key pair:

```bash
umask 077
wg genkey | tee ~/wg-private.key | wg pubkey > ~/wg-public.key
```

Display the public key:

```bash
cat ~/wg-public.key
```

#### What to do next

The client should send the Monocrypt team:

* `Client Public IP`
* `Client WireGuard Public Key`

After that, Monocrypt provides the client with:

* `Monocrypt Public IP`
* `Monocrypt WireGuard Public Key`
* `Client VPN IP`
* `Monocrypt VPN IP`

***

### Step 6. Configure the tunnel

Create the configuration file:

```bash
sudo vi /etc/wireguard/wg0.conf
```

Example configuration:

```ini
[Interface]
Address = 10.20.0.2/24
ListenPort = 51820
PrivateKey = <CLIENT_PRIVATE_KEY>

[Peer]
PublicKey = <MONOCRYPT_PUBLIC_KEY>
Endpoint = <MONOCRYPT_PUBLIC_IP>:51820
AllowedIPs = 10.20.0.1/32
PersistentKeepalive = 25
```

#### What the parameters mean

**`[Interface]`**

These are the settings for the client server.

* `Address` is the client's internal VPN address;
* `ListenPort` is the WireGuard port;
* `PrivateKey` is the client's private key.

**`[Peer]`**

These are the parameters of the remote side, Monocrypt.

* `PublicKey` is the Monocrypt WireGuard public key;
* `Endpoint` is the public IP and port of the Monocrypt server;
* `AllowedIPs` are the addresses reachable through this peer;
* `PersistentKeepalive = 25` helps keep the tunnel active.

#### How to insert the private key

Display the private key:

```bash
cat ~/wg-private.key
```

Copy the value into `PrivateKey`.

#### Protect the configuration file

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
```

***

### Step 7. Bring up the tunnel

Start the WireGuard interface:

```bash
sudo wg-quick up wg0
```

Enable automatic startup:

```bash
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

***

### Step 8. Verify the tunnel

Check WireGuard status:

```bash
sudo wg
```

Check the interface VPN address:

```bash
ip a show wg0
```

Check reachability of the Monocrypt VPN IP:

```bash
ping 10.20.0.1
```

#### Expected result

* the `wg0` interface is up;
* it has the client VPN IP assigned;
* the Monocrypt peer is visible;
* a `latest handshake` is present;
* `ping` to the Monocrypt VPN IP succeeds.

***

### Step 9. Verify routing

Make sure the Monocrypt VPN address is routed through WireGuard:

```bash
ip route get 10.20.0.1
```

The route is expected to go through `wg0`.

#### Why this is needed

If the route does not use `wg0`, the traffic will not enter the tunnel and Monocrypt will not be able to use the client-hosted `KeyService`.

***

### Step 10. Verify inbound connectivity from the Monocrypt side

Once the tunnel is up, the Monocrypt team should verify connectivity from their side.

After `KeyService` is installed, Monocrypt will access it through the client's internal VPN IP, for example:

```text
http://10.20.0.2:<service-port>
```

At this stage, it is enough to confirm:

* the tunnel is up;
* the VPN network is working correctly;
* the client server is reachable over VPN.

***

### What counts as a successful result

The infrastructure stage is considered complete if:

* the server is prepared;
* Docker is installed and running;
* WireGuard is installed;
* WireGuard keys are generated;
* `wg0.conf` is created and applied;
* the tunnel is up;
* `ping` to the Monocrypt VPN IP succeeds;
* the route to the Monocrypt VPN IP goes through `wg0`.

After that, you can proceed to the next stage: **`KeyService` installation**.

***

### What the client sends to Monocrypt after completing this stage

After setup is complete, the client should send the Monocrypt team:

* confirmation that the server is ready;
* `Client Public IP`;
* `Client WireGuard Public Key`;
* confirmation that the tunnel is up;
* if needed, the output of:
* `sudo wg`
* `ip a show wg0`
* `ip route get <monocrypt-vpn-ip>`

***

### Next step

After completing this stage, continue to:

**🔑 KeyService Setup**
