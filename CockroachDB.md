# CockroachDB

## Installation
On all nodes:
- `wget https://binaries.cockroachdb.com/cockroach-v25.1.2.linux-amd64.tgz`
- `tar xvf cockroach-v25.1.2.linux-amd64.tgz`
- `cd cockroach-v25.1.2.linux-amd64`
- `sudo cp cockroach /usr/local/bin/`
- `sudo mkdir -p /usr/local/lib/cockroach`
- `sudo cp -i lib/libgeos.so /usr/local/lib/cockroach/`
- `sudo cp -i lib/libgeos_c.so /usr/local/lib/cockroach/`
- `cockroach version`
- `cd ..`
- `mkdir crdb`
- `cd crdb`
- `mkdir certs`

On bt0:
- `mkdir keys`
- `cockroach cert create-ca --certs-dir=certs --ca-key=keys/ca.key`
- `cockroach cert create-node localhost 10.0.0.12 --certs-dir=certs --ca-key=keys/ca.key`
- Copy the "certs" folder's content to bt2
- `cockroach cert create-node localhost 10.0.0.11 --certs-dir=certs --ca-key=keys/ca.key --overwrite`
- Copy the "certs" folder's content to bt1
- `cockroach cert create-node localhost 10.0.0.10 --certs-dir=certs --ca-key=keys/ca.key --overwrite`

On all nodes:
- `sudo cp certs/ca.crt /usr/local/share/ca-certificates/crdb.crt`
- `sudo update-ca-certificates`

On bt0:
- `cockroach cert create-client root --certs-dir=/home/bt/crdb/certs --ca-key=/home/bt/crdb/keys/ca.key`
- `cockroach start --certs-dir=/home/bt/crdb/certs --store=node --listen-addr=10.0.0.10:2000 --http-addr=10.0.0.10:8080 --join=10.0.0.10:2000,10.0.0.11:2000,10.0.0.12:2000`

On bt1:
- `cockroach start --certs-dir=/home/bt/crdb/certs --store=node --listen-addr=10.0.0.11:2000 --http-addr=10.0.0.11:8080 --join=10.0.0.10:2000,10.0.0.11:2000,10.0.0.12:2000`

On bt2:
- `cockroach start --certs-dir=/home/bt/crdb/certs --store=node --listen-addr=10.0.0.12:2000 --http-addr=10.0.0.12:8080 --join=10.0.0.10:2000,10.0.0.11:2000,10.0.0.12:2000`

On bt0:
- `cockroach init --certs-dir=/home/bt/crdb/certs --host=10.0.0.10:2000`
- `sudo cockroach sql --certs-dir=/home/bt/crdb/certs --host=10.0.0.10:2000`
- Set a license (an "Enterprise Free License" was used)

## Connection
- `sudo cockroach sql --certs-dir=/home/bt/crdb/certs --host=10.0.0.10:2000`