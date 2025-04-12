# YDB (stable)
As described in the thesis, this version does not offer proper PostgreSQL compatibility.

The installation requires a second disk that is entirely dedicated to the YDB data. In my test environment, each node received an additional 128GB virtual drive on the same physical drive as the rest of the environment. The guide assumes that the drive is called "/dev/vdb".

## Installation
On all nodes:
- `sudo groupadd ydb`
- `sudo useradd ydb -g ydb`
- `sudo usermod -aG disk ydb`
- `mkdir ydbd-stable-linux-amd64`
- `curl -L https://binaries.ydb.tech/release/24.3.15.5/ydbd-24.3.15.5-linux-amd64.tar.gz | tar -xz --strip-component=1 -C ydbd-stable-linux-amd64`
- `sudo mkdir -p /opt/ydb /opt/ydb/cfg`
- `sudo cp -iR ydbd-stable-linux-amd64/bin /opt/ydb/`
- `sudo cp -iR ydbd-stable-linux-amd64/lib /opt/ydb/`
- `sudo chown -R root:bin /opt/ydb`
- `sudo apt install parted`
- `sudo parted /dev/vdb mklabel gpt -s`
- `sudo parted -a optimal /dev/vdb mkpart primary 0% 100%`
- `sudo parted /dev/vdb name 1 ydb_disk_ssd_01`
- `sudo partx --u /dev/vdb`
- `sudo LD_LIBRARY_PATH=/opt/ydb/lib /opt/ydb/bin/ydbd admin bs disk obliterate /dev/disk/by-partlabel/ydb_disk_ssd_01`
- `sudo nano /opt/ydb/cfg/config.yaml` (insert [my config](https://github.com/pmpwsk/bachelor/blob/main/YDB%20config/config.yaml))
- Ensure that all nodes can reach all other nodes using their hostname, such as by adding them to each node's `/etc/hosts` file

On bt0:
- `mkdir ydb`
- `cd ydb`
- `nano ydb-ca-nodes.txt` (add a line with every hostname in the cluster, so bt0, bt1 and bt2)
- `curl -L https://raw.githubusercontent.com/ydb-platform/ydb/refs/heads/main/ydb/deploy/tls_cert_gen/ydb-ca-update.sh | sudo bash`
- `sudo chown -R bt ~/ydb`
- Copy the "ydb" folder to bt1 and bt2

On bt0:
- `cd ~/ydb/CA/certs/2025-04-12_03-20-07/bt0` (replace `2025-04-12_03-20-07` with the folder that was created)

On bt1:
- `cd ~/ydb/CA/certs/2025-04-12_03-20-07/bt1` (replace `2025-04-12_03-20-07` with the folder that was created)

On bt2:
- `cd ~/ydb/CA/certs/2025-04-12_03-20-07/bt2` (replace `2025-04-12_03-20-07` with the folder that was created)

On all nodes:
- `sudo mkdir -p /opt/ydb/certs`
- `sudo cp -v ../ca.crt /opt/ydb/certs/`
- `sudo cp -v node.crt /opt/ydb/certs/`
- `sudo cp -v node.key /opt/ydb/certs/`
- `sudo cp -v web.pem /opt/ydb/certs/`
- `sudo chown -R ydb:ydb /opt/ydb/certs`
- `sudo chmod 700 /opt/ydb/certs`
- `sudo nano /etc/systemd/system/ydbd-storage.service` (insert [my service](https://github.com/pmpwsk/bachelor/blob/main/YDB%20config/ydbd-storage.service))
- `sudo systemctl start ydbd-storage`
- `sudo systemctl status ydbd-storage`
- `sudo journalctl -u ydbd-storage`

On bt0:
- `export LD_LIBRARY_PATH=/opt/ydb/lib`
- `sudo chmod 777 -R /opt/ydb/certs`
- `/opt/ydb/bin/ydbd --ca-file /opt/ydb/certs/ca.crt -s grpcs://bt0:2135 admin blobstorage config init --yaml-file /opt/ydb/cfg/config.yaml`
- `/opt/ydb/bin/ydbd --ca-file /opt/ydb/certs/ca.crt -s grpcs://bt0:2135 admin database /Root/testdb create ssd:1`

## Connection
- `sudo psql -h 10.0.0.10 -p 5432 Root/testdb`
