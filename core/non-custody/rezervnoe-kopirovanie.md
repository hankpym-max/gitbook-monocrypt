# 🧰 Резервное копирование

Для `KeyService` рекомендуется настроить **ежедневное резервное копирование**.

Monocrypt рекомендует выполнять backup **1 раз в сутки** с помощью `cron`.

### Установка cron

Проверьте, установлен ли `cron`:

```bash
which crontab
```

Если `cron` не установлен:

```bash
sudo apt update
sudo apt install -y cron
sudo systemctl enable cron
sudo systemctl start cron
```

***

### Скрипт резервного копирования

Создайте файл:

```bash
sudo mkdir -p /opt/monocrypt/scripts
sudo nano /opt/monocrypt/scripts/backup-keyservice.sh
```

Содержимое файла:

```bash
#!/bin/bash
set -euo pipefail

export AWS_ACCESS_KEY_ID=""
export AWS_SECRET_ACCESS_KEY=""

DATE=$(date '+%Y-%m-%d_%H-%M-%S')
IP=$(hostname -I | awk '{print $1}')
WORK_DIR="/tmp/keyservice_backup_${DATE}"
S3_BUCKET="self-hosted"
S3_ENDPOINT="https://your.bucket.com"

mkdir -p "$WORK_DIR"

# Dump PostgreSQL
docker exec postgresql bash -c "pg_dumpall -U admin -f /tmp/${DATE}.sql"
docker cp postgresql:/tmp/${DATE}.sql "$WORK_DIR/${DATE}.sql"
docker exec postgresql bash -c "rm -f /tmp/${DATE}.sql"

# Backup .env
cp /var/lib/docker/app/envs/keyservice/.env "$WORK_DIR/.env"

# Archive
tar -czf "/tmp/backup_${DATE}.tar.gz" -C "$WORK_DIR" .

# Upload to S3-compatible storage
aws configure set default.s3.signature_version s3v4
aws --endpoint-url "$S3_ENDPOINT" s3 cp "/tmp/backup_${DATE}.tar.gz" "s3://${S3_BUCKET}/${IP}/"

# Cleanup
rm -rf "$WORK_DIR"
rm -f "/tmp/backup_${DATE}.tar.gz"
```

Сделайте файл исполняемым:

```bash
sudo chmod +x /opt/monocrypt/scripts/backup-keyservice.sh
```

***

### Проверка скрипта

Перед добавлением в `cron` выполните скрипт вручную:

```bash
sudo /opt/monocrypt/scripts/backup-keyservice.sh
```

***

### Настройка cron

Откройте `crontab`:

```bash
sudo crontab -e
```

Добавьте задачу ежедневного запуска в `02:00`:

```bash
0 2 * * * /opt/monocrypt/scripts/backup-keyservice.sh >> /var/log/keyservice-backup.log 2>&1
```

Проверить сохраненную задачу:

```bash
sudo crontab -l
```

Проверить лог:

```bash
tail -f /var/log/keyservice-backup.log
```

***

### Что должно попадать в backup

Рекомендуется сохранять:

* PostgreSQL dump
* `.env` файл `KeyService`
* секреты, необходимые для восстановления сервиса

***

### Рекомендация

Храните резервные копии во **внешнем S3-совместимом хранилище** и периодически проверяйте возможность восстановления на тестовом сервере.
