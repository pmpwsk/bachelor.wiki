# YDB (development)
As described in the thesis, this version does not support multi-node clusters.

## Installation
- `sudo docker container rm -f ydb-postgres` (only if the container already exists)
- `sudo docker run --name ydb-postgres -d --pull always -p 5431:5432 -p 8765:8765 -e POSTGRES_USER=root -e POSTGRES_PASSWORD=123 -e YDB_EXPERIMENTAL_PG=1 -e YDB_USE_IN_MEMORY_PDISKS=true ghcr.io/ydb-platform/local-ydb:nightly`
- `sudo docker container stop ydb-postgres` to stop
- `sudo docker container start ydb-postgres` to start

## Connection
- `psql postgresql://root:123@localhost:5431/local`