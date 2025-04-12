# pgbench
The last step is to be repeated with the different client configuration values instead of 40 and 8:
- 5 and 1
- 10 and 2
- 40 and 8
- 320 and 64
- 1000 and 200
- 5000 and 1000

The password is always "123".

## PostgreSQL
- `pgbench -i -s 100 -h localhost -p 5433 -U pgb --no-vacuum pgb`
- `pgbench -c 40 -j 8 -T 10 -h localhost -p 5433 -U pgb --no-vacuum pgb`

## CockroachDB
- `pgbench -i -s 100 -h 10.0.0.10 -p 2000 -U pgb --no-vacuum pgb`
- `pgbench -c 40 -j 8 -T 10 -h 10.0.0.10 -p 2000 -U pgb --no-vacuum pgb`

## Citus
- `pgbench -i -s 100 -h localhost -p 5434 -U pgb --no-vacuum pgb`
- Run SQL commands on database "pgb": `SELECT create_distributed_table('pgbench_accounts', 'aid'); SELECT create_distributed_table('pgbench_branches', 'bid'); SELECT create_distributed_table('pgbench_history', 'aid'); SELECT create_distributed_table('pgbench_tellers', 'tid');`
- `pgbench -c 40 -j 8 -T 10 -h localhost -p 5434 -U pgb --no-vacuum pgb`

## YDB
- `pgbench -i -s 100 -h localhost -p 5431 -U root --no-vacuum local`
- `pgbench -c 40 -j 8 -T 10 -h localhost -p 5431 -U root --no-vacuum local`