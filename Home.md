# Test environment

## Prerequisites
The environment uses three identical machines running Debian 12 with Docker installed.
In my tests, I used virtual machines with the KVM hypervisor, running on Arch Linux.
The host system consists of an AMD Ryzen 9 7950X, 2x32GB of DDR-6000 memory and a 4TB Samsung 990 PRO drive.
Each virtual machine was allocated with 4 CPU cores (8 threads), 16GB of memory and 128GB of disk space.

The machines need an internet connection for the installation procedure, the network needs to be shared between the machines so they can communicate with each other.
The guide assumes the username "bt" for each node as well as the following host names and IP addresses:
- bt0: 10.0.0.10
- bt1: 10.0.0.11
- bt2: 10.0.0.12

## Databases
There are instructions for both versions of YDB, but the test guides specify the usage for YDB's development version as it has the highest chances of being compatible enough.

[PostgreSQL](PostgreSQL)

[CockroachDB](CockroachDB)

[Citus](Citus)

[YDB (stable)](YDB%20(stable))

[YDB (development)](YDB%20(development))

## Database access
For each database, you need to set up the necessary access method.

This is not necessary for YDB as it uses different settings and does not support most of the following statements.

For Citus, execute the "CREATE DATABASE" queries on every node, not just the primary one, as it does not propagate such commands.
After that, run the "CREATE EXTENSION" from [Citus](Citus) on every node after selecting each database, then run the "citus_set_coordinator_host" and "citus_add_node" commands on the first node for each database. 

[Database access](Database%20access)

## Tests
The tests were executed on the first node (bt0), which in Citus' case, is also the coordinator node.

[PostgreSQL Compatibility Index](PCI)

[Nextcloud](Nextcloud)

[pgbench](pgbench)