# PostgreSQL setup
PostgreSQL was installed as a single node, so no replication will be set up.

## Installation
- `sudo apt install postgresql postgresql-client`
- `sudo nano /etc/postgresql/17/main/postgresql.conf` (set line `port = 5433`)
- `sudo systemctl restart postgresql@17-main`

## Connection
- `sudo -i -u postgres psql -p 5433` (exit using `\q`)