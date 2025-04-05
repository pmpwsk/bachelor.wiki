# Citus

## Installation
On all nodes:
- `sudo apt install curl`
- `curl https://install.citusdata.com/community/deb.sh | sudo bash`
- `sudo apt install postgresql-17-citus-13.0`
- `sudo pg_createcluster 17 citus --port=5434`
- `sudo pg_ctlcluster 17 citus start`
- `sudo pg_conftool 17 citus set shared_preload_libraries citus`
- `sudo pg_conftool 17 citus set listen_addresses '*'`
- `sudo nano /etc/postgresql/17/citus/pg_hba.conf` (add the following lines)
    - `host all all 10.0.0.0/24 trust`
    - `host all all 127.0.0.1/32 trust`
    - `host all all ::1/128 trust`
- `sudo systemctl restart postgresql@17-citus`
- `pg_lsclusters`
- `sudo -i -u postgres psql -p 5434 -c "CREATE EXTENSION citus;"`

On bt0:
- `sudo -i -u postgres psql -p 5434 -c "SELECT citus_set_coordinator_host('10.0.0.10', 5434);"`
- `sudo -i -u postgres psql -p 5434 -c "SELECT * from citus_add_node('10.0.0.11', 5434);"`
- `sudo -i -u postgres psql -p 5434 -c "SELECT * from citus_add_node('10.0.0.12', 5434);"`
- `sudo -i -u postgres psql -p 5434 -c "SELECT * FROM citus_get_active_worker_nodes();"`

## Connection
- `sudo -i -u postgres psql -p 5434`