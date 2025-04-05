# pgbench

## PostgreSQL
- `pgbench -i -s 100 -h localhost -p 5433 -U pgb --no-vacuum pgb`
- `pgbench -c 10 -j 2 -t 10000 -h localhost -p 5433 -U pgb --no-vacuum pgb`

## CockroachDB
- `pgbench -i -s 100 -h 10.0.0.10 -p 2000 -U pgb --no-vacuum pgb`
- `pgbench -c 10 -j 2 -t 10000 -h 10.0.0.10 -p 2000 -U pgb --no-vacuum pgb`

## Citus
- `pgbench -i -s 100 -h localhost -p 5434 -U pgb --no-vacuum pgb`
- Run SQL commands on database "pgb": `SELECT create_distributed_table('pgbench_accounts', 'aid'); SELECT create_distributed_table('pgbench_branches', 'bid'); SELECT create_distributed_table('pgbench_history', 'aid'); SELECT create_distributed_table('pgbench_tellers', 'tid');`
- `pgbench -c 10 -j 2 -t 10000 -h localhost -p 5434 -U pgb --no-vacuum pgb`

## YDB
- `pgbench -i -s 100 -h localhost -p 5431 -U root --no-vacuum local`
- `pgbench -c 10 -j 2 -t 10000 -h localhost -p 5431 -U root --no-vacuum local`