# Citus

## Installation
On all nodes:
- `sudo apt install curl`
- `curl https://install.citusdata.com/community/deb.sh | sudo bash`
- `sudo apt install postgresql-16-citus-12.1`
- `sudo pg_conftool 16 main set shared_preload_libraries citus`
- `sudo pg_conftool 16 main set listen_addresses '*'`
- `sudo nano /etc/postgresql/16/main/pg_hba.conf` (add the following lines)
    - `host all all 10.0.0.0/24 trust`
    - `host all all 127.0.0.1/32 trust`
    - `host all all ::1/128 trust`
- `sudo systemctl restart postgresql@16-main`
- `pg_lsclusters`

On bt0:
- `sudo -i -u postgres psql -p 5434 -c "CREATE EXTENSION citus;"`

On bt1 and bt2:
- `sudo -i -u postgres psql -p 5432 -c "CREATE EXTENSION citus;"`

On bt0:
- `sudo -i -u postgres psql -p 5434 -c "SELECT citus_set_coordinator_host('10.0.0.10', 5434);"`
- `sudo -i -u postgres psql -p 5434 -c "SELECT * from citus_add_node('10.0.0.11', 5432);"`
- `sudo -i -u postgres psql -p 5434 -c "SELECT * from citus_add_node('10.0.0.12', 5432);"`
- `sudo -i -u postgres psql -p 5434 -c "SELECT * FROM citus_get_active_worker_nodes();"`

## Connection
- `sudo -i -u postgres psql -p 5434`