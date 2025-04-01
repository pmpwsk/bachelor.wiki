# pgbench

## PostgreSQL
- `/usr/lib/postgresql/17/bin/pgbench -i -s 100 -h localhost -p 5433 -U test --no-vacuum postgres`
- `/usr/lib/postgresql/17/bin/pgbench -c 10 -j 2 -t 10000 -h localhost -p 5433 -U test --no-vacuum postgres`

## CockroachDB
- `/usr/lib/postgresql/17/bin/pgbench -i -s 100 -h 10.0.0.10 -p 2000 -U test --no-vacuum postgres`
- `/usr/lib/postgresql/17/bin/pgbench -c 10 -j 2 -t 10000 -h 10.0.0.10 -p 2000 -U test --no-vacuum postgres`

## Citus
- `/usr/lib/postgresql/17/bin/pgbench -i -s 100 -h localhost -p 5434 -U test --no-vacuum postgres`
- Run SQL commands: `SELECT create_distributed_table('pgbench_accounts', 'aid'); SELECT create_distributed_table('pgbench_branches', 'bid'); SELECT create_distributed_table('pgbench_history', 'aid'); SELECT create_distributed_table('pgbench_tellers', 'tid');`
- `/usr/lib/postgresql/17/bin/pgbench -c 10 -j 2 -t 10000 -h localhost -p 5434 -U test --no-vacuum postgres`

## YDB
- `/usr/lib/postgresql/17/bin/pgbench -i -s 100 -h localhost -p 5431 -U test --no-vacuum local`
- `/usr/lib/postgresql/17/bin/pgbench -c 10 -j 2 -t 10000 -h localhost -p 5431 -U test --no-vacuum local`