# 🛠️ Установка инфраструктуры

Эта инструкция описывает подготовку клиентского сервера для работы Monocrypt в режиме **Non-Custody**.

На этом этапе выполняется базовая инфраструктурная настройка:

* подготовка Linux-сервера
* установка Docker
* установка и настройка WireGuard
* создание защищенного туннеля между Monocrypt и сервером клиента
* проверка сетевой доступности клиентского контура.

После завершения этого этапа сервер клиента будет готов к установке `KeyService`.

***

### Что будет настроено

В результате выполнения этой инструкции:

* на сервере клиента будет установлен Docker
* будет поднят VPN-туннель между Monocrypt и инфраструктурой клиента
* Monocrypt сможет обращаться к клиентскому `KeyService` по внутреннему VPN-адресу
* публичный доступ к `KeyService` не потребуется.

***

### Требования к серверу

Для размещения `KeyService` требуется отдельный Linux-сервер.

#### Рекомендуемые требования

* **CPU:** 8 vCPU
* **RAM:** 8 GB
* **Disk:** 160 GB SSD
* **OS:** Ubuntu 24.04 LTS
* **Network:** стабильный канал без ограничений на исходящий и входящий UDP-трафик для WireGuard

#### Дополнительные требования

Клиентский сервер должен:

* быть выделен под `KeyService` или использоваться в изолированном контуре;
* иметь возможность открыть UDP-порт для WireGuard;
* поддерживать постоянное интернет-соединение;

***

### Что нужно подготовить заранее

Перед началом установки подготовьте:

#### Со стороны Monocrypt

Monocrypt предоставляет клиенту:

* публичный IP-адрес сервера Monocrypt;
* публичный ключ WireGuard MonoCrypt;
* внутренний VPN-адрес MonoCrypt;
* внутренний VPN-адрес клиента.

#### Пример VPN-сети

В рамках этой инструкции используются следующие примерные адреса:

* **Monocrypt VPN IP:** `10.20.0.1`
* **Client VPN IP:** `10.20.0.2`

Эти значения могут отличаться в вашей установке. Используйте только те адреса, которые вы получили от команды **Monocrypt**.

***

### Сетевая схема

В режиме Non-Custody Monocrypt взаимодействует с `KeyService` по приватному VPN-каналу.

Пример схемы:

```
Monocrypt --> WireGuard tunnel --> Client Server (VPN IP) --> KeyService
```

В этой модели:

* `KeyService` размещается на стороне клиента
* Monocrypt не использует публичный endpoint для доступа к `KeyService`
* связь идет по внутреннему VPN IP через туннель WireGuard.

***

### Шаг 1. Подготовка сервера

Подключитесь к серверу клиента по SSH и выполните обновление системы:

```bash
sudo apt update && sudo apt upgrade -y
```

После обновления установите базовые пакеты:

```bash
sudo apt install -y ca-certificates curl gnupg lsb-release ufw
```

#### Зачем это нужно

* `ca-certificates` — для корректной работы HTTPS-соединений;
* `curl` — для сетевых проверок и загрузки файлов;
* `gnupg` — для работы с ключами репозиториев;
* `lsb-release` — для определения версии ОС;
* `ufw` — для базовой настройки firewall.

***

### Шаг 2. Настройка firewall

Разрешите SSH и порт WireGuard:

```bash
sudo ufw allow 51820/udp
sudo ufw enable
sudo ufw status
```

#### Зачем это нужно

* `51820/udp` используется WireGuard для туннеля между Monocrypt и сервером клиента.

На этом этапе **не нужно** открывать публичный доступ к порту `KeyService`.

***

### Шаг 3. Установка Docker

Удалите возможные конфликтующие пакеты:

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt remove -y $pkg
done
```

Добавьте официальный Docker repository:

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

Обновите список пакетов и установите Docker:

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Включите Docker при старте системы:

```bash
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
```

Проверьте установку:

```bash
sudo docker version
sudo docker compose version
```

#### Зачем это нужно

`KeyService` разворачивается в Docker-контейнере.\
Docker нужен для:

* стандартизированного запуска сервиса
* упрощения обновлений
* изоляции окружения
* предсказуемого деплоя.

***

### Шаг 4. Установка WireGuard

Установите WireGuard:

```bash
sudo apt update
sudo apt install -y wireguard
```

#### Зачем это нужно

WireGuard используется для создания защищенного туннеля между **Monocrypt** и сервером клиента.

Через этот туннель **Monocrypt** получает доступ к `KeyService` по внутреннему VPN-адресу.

***

### Шаг 5. Генерация WireGuard-ключей

На сервере клиента сгенерируйте пару ключей:

```bash
umask 077
wg genkey | tee ~/wg-private.key | wg pubkey > ~/wg-public.key
```

Посмотреть публичный ключ:

```bash
cat ~/wg-public.key
```

#### Что делать дальше

Клиент должен передать команде Monocrypt:

* `Client Public IP`
* `Client WireGuard Public Key`

После этого Monocrypt передает клиенту:

* `Monocrypt Public IP`
* `Monocrypt WireGuard Public Key`
* `Client VPN IP`
* `Monocrypt VPN IP`

***

### Шаг 6. Настройка туннеля

Создайте файл конфигурации:

```zsh
vi /etc/wireguard/wg0.conf
```

Пример конфигурации:

```ssh-config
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

#### Что означают параметры

**`[Interface]`**

Это настройки клиентского сервера.

* `Address` — внутренний VPN-адрес клиента;
* `ListenPort` — порт WireGuard;
* `PrivateKey` — приватный ключ клиента.

**`[Peer]`**

Это параметры удаленной стороны — Monocrypt.

* `PublicKey` — публичный WireGuard-ключ Monocrypt;
* `Endpoint` — публичный IP и порт сервера Monocrypt;
* `AllowedIPs` — адреса, которые будут доступны через этот peer;
* `PersistentKeepalive = 25` — помогает удерживать туннель активным.

#### Как подставить приватный ключ

Посмотреть приватный ключ:

```bash
cat ~/wg-private.key
```

Скопируйте значение в `PrivateKey`.

#### Защитите файл конфигурации

```shellscript
sudo chmod 600 /etc/wireguard/wg0.conf
```

***

### Шаг 7. Поднять туннель

Запустите интерфейс WireGuard:

```shellscript
sudo wg-quick up wg0
```

Включите автозапуск:

```bash
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

***

### Шаг 8. Проверка туннеля

Проверьте статус WireGuard:

```bash
sudo wg
```

Проверьте VPN-адрес интерфейса:

```bash
ip a show wg0
```

Проверьте доступность Monocrypt по VPN IP:

```bash
ping 10.20.0.1
```

#### Ожидаемый результат

* интерфейс `wg0` поднят;
* у него назначен VPN IP клиента;
* виден peer Monocrypt;
* есть `latest handshake`;
* `ping` до VPN IP Monocrypt проходит.

***

### Шаг 9. Проверка маршрута

Убедитесь, что VPN-адрес Monocrypt маршрутизируется через WireGuard:

```bash
ip route get 10.20.0.1
```

Ожидается, что маршрут будет идти через `wg0`.

#### Зачем это нужно

Если маршрут идет не через `wg0`, значит трафик не попадет в туннель, и Monocrypt не сможет использовать клиентский `KeyService`.

***

### Шаг 10. Проверка входящего доступа со стороны Monocrypt

После того как туннель поднят, команда Monocrypt должна проверить соединение со своей стороны.

Когда `KeyService` будет установлен, Monocrypt будет обращаться к нему по внутреннему VPN IP клиента, например:

```bash
http://10.20.0.2:<service-port>
```

На текущем этапе достаточно подтвердить:

* туннель поднят;
* VPN-сеть работает корректно;
* клиентский сервер доступен по VPN.

***

### Что считается успешным результатом

Инфраструктурный этап считается завершенным, если:

* сервер подготовлен;
* Docker установлен и запущен;
* WireGuard установлен;
* ключи WireGuard сгенерированы;
* `wg0.conf` создан и применен;
* туннель поднят;
* `ping` до Monocrypt VPN IP проходит;
* маршрут до Monocrypt VPN IP идет через `wg0`.

После этого можно переходить к следующему этапу: **установке `KeyService`**.

***

### Что клиент передает Monocrypt после завершения этапа

После завершения настройки клиент должен передать команде Monocrypt:

* подтверждение готовности сервера;
* `Client Public IP`;
* `Client WireGuard Public Key`;
* подтверждение, что туннель поднят;
* при необходимости — результат команд:
  * `sudo wg`
  * `ip a show wg0`
  * `ip route get <monocrypt-vpn-ip>`



***

### Что дальше

После завершения этого этапа переходите к странице:

**🔑 Установка KeyService**

