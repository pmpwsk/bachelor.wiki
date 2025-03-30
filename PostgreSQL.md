# PostgreSQL setup
PostgreSQL was installed as a single node, so no replication will be set up.

## Installation
- `sudo apt install postgresql postgresql-client`

## Configuration
- `sudo nano /etc/postgresql/17/main/postgresql.conf` (set line `port = 5433`)

## Connection
- `sudo -i -u postgres psql` (exit using `\q`)