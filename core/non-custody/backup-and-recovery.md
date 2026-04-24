# 🧰 Backup and Recovery

For `KeyService`, Monocrypt recommends configuring **daily backups**.

The recommended schedule is **once per day** using `cron`.

### Install cron

Check whether `cron` is installed:

```bash
which crontab
```

If `cron` is not installed:

```bash
sudo apt update
sudo apt install -y cron
sudo systemctl enable cron
sudo systemctl start cron
```

***

### Backup script

Create the file:

```bash
sudo mkdir -p /opt/monocrypt/scripts
sudo nano /opt/monocrypt/scripts/backup-keyservice.sh
```

File contents:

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

Make the file executable:

```bash
sudo chmod +x /opt/monocrypt/scripts/backup-keyservice.sh
```

***

### Test the script

Before adding it to `cron`, run the script manually:

```bash
sudo /opt/monocrypt/scripts/backup-keyservice.sh
```

***

### Configure cron

Open `crontab`:

```bash
sudo crontab -e
```

Add a daily run at `02:00`:

```bash
0 2 * * * /opt/monocrypt/scripts/backup-keyservice.sh >> /var/log/keyservice-backup.log 2>&1
```

Check the saved job:

```bash
sudo crontab -l
```

Check the log:

```bash
tail -f /var/log/keyservice-backup.log
```

***

### What should be included in the backup

The backup should include:

* PostgreSQL dump;
* the `KeyService` `.env` file;
* any secrets required for service recovery.

***

### Recommendation

Store backups in an **external S3-compatible storage system** and periodically verify that they can be restored on a test server.
