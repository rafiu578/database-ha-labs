# PostgreSQL 17 High Availability with Patroni and etcd (3 nodes)

A three-node, self-healing **PostgreSQL 17** cluster on Oracle Linux 8.10, built with **Vagrant + VirtualBox** on a Windows laptop. **Patroni** manages PostgreSQL and fails over automatically; **etcd** stores the cluster's shared state.

> **Status: working, verified live on 2026-12-21.** All 3 etcd members healthy; Patroni cluster `postgres-ha` with 1 leader, 1 synchronous standby and 1 replica, all on timeline 6 with **0 lag**.

---

## Contents

1. [What you will build](#1-what-you-will-build)
2. [Key terms for beginners](#2-key-terms-for-beginners)
3. [How to read this guide](#3-how-to-read-this-guide)
4. [Requirements and versions](#4-requirements-and-versions)
5. [Network and ports](#5-network-and-ports)
6. [Step 1 – Create the three VMs with Vagrant](#6-step-1--create-the-three-vms-with-vagrant)
7. [Step 2 – Basic OS setup (all nodes)](#7-step-2--basic-os-setup-all-nodes)
8. [Step 3 – Install PostgreSQL 17 (all nodes)](#8-step-3--install-postgresql-17-all-nodes)
9. [Step 4 – Install and start etcd (all nodes)](#9-step-4--install-and-start-etcd-all-nodes)
10. [Step 5 – Install and configure Patroni (all nodes)](#10-step-5--install-and-configure-patroni-all-nodes)
11. [Step 6 – Start the cluster](#11-step-6--start-the-cluster)
12. [Step 7 – Verify the cluster](#12-step-7--verify-the-cluster)
13. [Step 8 – Test replication](#13-step-8--test-replication)
14. [Switchover and failover](#14-switchover-and-failover)
15. [Backup and restore](#15-backup-and-restore)
16. [Daily operations: start, stop, after a reboot](#16-daily-operations-start-stop-after-a-reboot)
17. [Troubleshooting](#17-troubleshooting)
18. [Limitations](#18-limitations)
19. [Known gaps: verify before reproducing](#19-known-gaps-verify-before-reproducing)
20. [Safety rules](#20-safety-rules)

---

## 1. What you will build

```mermaid
flowchart LR
    subgraph HOST["Windows laptop · VirtualBox + Vagrant"]
        subgraph N1["pg-node1 · 192.168.56.20"]
            E1["etcd"] --- P1["Patroni"] --- G1[("PostgreSQL 17")]
        end
        subgraph N2["pg-node2 · 192.168.56.21"]
            E2["etcd"] --- P2["Patroni"] --- G2[("PostgreSQL 17")]
        end
        subgraph N3["pg-node3 · 192.168.56.22"]
            E3["etcd"] --- P3["Patroni"] --- G3[("PostgreSQL 17")]
        end
        E1 <-. "Raft (2380)" .-> E2
        E2 <-. "Raft (2380)" .-> E3
        E1 <-. "Raft (2380)" .-> E3
        G2 == "WAL streaming (5432)" ==> G1
        G2 == "WAL streaming (5432)" ==> G3
    end
```

**In plain words:**
- Each VM runs three programs: **PostgreSQL** (the database), **Patroni** (its manager) and **etcd** (a small shared notebook).
- One PostgreSQL is the **leader**. It accepts writes and streams every change to the other two, which keep identical read-only copies.
- Patroni writes "who is the leader" into etcd. If the leader dies, the Patroni processes on the other nodes see it in etcd, agree on a new leader and promote it automatically. No human is needed.

---

## 2. Key terms for beginners

| Term | Meaning |
|---|---|
| **Leader / primary** | The one PostgreSQL that accepts writes. |
| **Replica / standby** | A read-only copy that continuously replays the leader's changes. |
| **Synchronous standby** | A standby the leader waits for before confirming a commit, so a committed transaction exists on two nodes. |
| **WAL** (Write-Ahead Log) | PostgreSQL's change log. Replication means sending WAL to standbys. |
| **Timeline (TL)** | A counter that goes up every time a standby is promoted. TL 6 means there have been 5 promotions since the cluster was created. |
| **Patroni** | A Python program that starts, stops, configures and promotes PostgreSQL, using etcd to coordinate. |
| **etcd** | A distributed key-value store. Patroni keeps the leader lock and cluster config there. **It does not hold your table data.** |
| **DCS** | "Distributed configuration store", Patroni's term for etcd. |
| **Quorum** | etcd needs a majority of members alive: **2 out of 3**. With only 1 left, it stops accepting writes, so Patroni cannot elect a leader. |
| **Switchover / failover** | Switchover = planned leader change. Failover = automatic promotion after the leader fails. |
| **Vagrant** | A tool that creates VirtualBox VMs from a short text file (`Vagrantfile`). |

---

## 3. How to read this guide

| Label | Meaning |
|---|---|
| ✅ **RECORDED** | Taken directly from this lab: config files, package history (`dnf history`) and shell history read from the VMs on 2026-12-21. |
| 🔧 **RECONSTRUCTED** | The exact command wasn't preserved. This is the standard way, using the lab's recorded values. **Check before running.** |
| 💡 **OPTIONAL / BEST PRACTICE** | An improvement, not what the lab did. |

Where to run each command is shown at the top of each block: `# [Windows PowerShell]`, `# [ALL NODES]`, `# [pg-node1]`, etc.

- **Windows PowerShell** is for `vagrant` commands.
- **Inside a VM**, after `vagrant ssh pg-node1`, the prompt is `[vagrant@pg-node1 ~]$`.

---

## 4. Requirements and versions

### Host

| Item | Lab value |
|---|---|
| OS | Windows 11 |
| VirtualBox | 7.2 |
| Vagrant | 2.4.9 |
| Free RAM | ~6 GB for the three VMs (2 GB each) |
| Lab folder | `C:\Users\<you>\OracleLinux-HA-Lab` |

### Software inside the VMs (✅ RECORDED, from `rpm -qa` / `--version` on 2026-12-21)

| Software | Version | Source |
|---|---|---|
| Vagrant box | `oraclelinux/8`, version `8.10.700` | Vagrant Cloud |
| Oracle Linux | 8.10, kernel `5.15.0-320.202.8.5.el8uek` | box |
| PostgreSQL | **17.12** (`postgresql17-server-17.12-1PGDG.rhel8.10`) | PGDG yum repo |
| Patroni | **4.1.5** (`patroni`, `patroni-etcd`) | PGDG yum repo |
| python-etcd | `python3.12-etcd-0.4.5` (pulled in by `patroni-etcd`) | PGDG yum repo |
| etcd | **3.7.3** (binary tarball in `/usr/local/bin`) | etcd GitHub/GCS release |

> **Version history:** an earlier workbook (November 2026) listed PostgreSQL 17.11. The live VMs now run 17.12 because the PGDG repository delivers the latest 17.x minor release.

---

## 5. Network and ports

### Addresses (✅ RECORDED, from the `Vagrantfile` and `/etc/hosts`)

| Node | Private IP (eth1) | Vagrant NAT (eth0) |
|---|---|---|
| pg-node1 | `192.168.56.20` | `10.0.2.15` (same on every VM, internet access only) |
| pg-node2 | `192.168.56.21` | `10.0.2.15` |
| pg-node3 | `192.168.56.22` | `10.0.2.15` |

> Older notes mention `192.168.1.20–.22`. The working cluster uses **`192.168.56.20–.22`**: that is what's in the Vagrantfile, `etcd.yml` and `patroni.yml`.

### Ports (✅ RECORDED, from configs and firewall)

| Port | Used by | Purpose |
|---|---|---|
| 5432/tcp | PostgreSQL | Client connections and replication |
| 2379/tcp | etcd | Client API (Patroni talks to etcd here) |
| 2380/tcp | etcd | Peer traffic between etcd members |
| 8008/tcp | Patroni | REST API (health checks, `patronictl`) |

---

## 6. Step 1 – Create the three VMs with Vagrant

### 6.1 Install the tools (🔧 RECONSTRUCTED)

Install VirtualBox and Vagrant on Windows from their official websites, or with:

```powershell
# [Windows PowerShell]
winget install --id Oracle.VirtualBox -e
winget install --id Hashicorp.Vagrant -e
```

Open a **new** PowerShell window afterwards so `vagrant` is on your PATH.

### 6.2 Create the Vagrantfile (✅ RECORDED, the exact file used)

```powershell
# [Windows PowerShell]
mkdir $HOME\OracleLinux-HA-Lab
cd $HOME\OracleLinux-HA-Lab
notepad Vagrantfile      # paste the content below, save, close
```

```ruby
Vagrant.configure("2") do |config|

  config.vm.box = "oraclelinux/8"

  config.vm.define "pg-node1" do |node|
    node.vm.hostname = "pg-node1"
    node.vm.network "private_network", ip: "192.168.56.20"

    node.vm.provider "virtualbox" do |vb|
      vb.name = "pg-node1"
      vb.memory = 2048
      vb.cpus = 2
    end
  end

  config.vm.define "pg-node2" do |node|
    node.vm.hostname = "pg-node2"
    node.vm.network "private_network", ip: "192.168.56.21"

    node.vm.provider "virtualbox" do |vb|
      vb.name = "pg-node2"
      vb.memory = 2048
      vb.cpus = 2
    end
  end

  config.vm.define "pg-node3" do |node|
    node.vm.hostname = "pg-node3"
    node.vm.network "private_network", ip: "192.168.56.22"

    node.vm.provider "virtualbox" do |vb|
      vb.name = "pg-node3"
      vb.memory = 2048
      vb.cpus = 2
    end
  end

end
```

> The `oraclelinux/8` box needs its URL on some Vagrant versions. If `vagrant up` says the box can't be found, add the official box first: `vagrant box add oraclelinux/8 https://oracle.github.io/vagrant-projects/boxes/oraclelinux/8.json`.

### 6.3 Start the VMs

```powershell
# [Windows PowerShell]  (inside the lab folder)
vagrant up            # first run downloads the box; takes several minutes
vagrant status        # all three should say "running (virtualbox)"
vagrant ssh pg-node1  # log in; type "exit" to come back to Windows
```

The first boot runs as a fresh install, so there is nothing to provision: everything below is done by hand inside the VMs.

---

## 7. Step 2 – Basic OS setup (all nodes)

Log in to each node with `vagrant ssh pg-nodeN` and repeat every block marked **ALL NODES**.

### 7.1 Check the machine (✅ RECORDED commands)

```bash
# [ALL NODES]
whoami
hostname
cat /etc/oracle-release        # Oracle Linux Server release 8.10
ip -4 -br addr                 # eth1 must show 192.168.56.2x
```

### 7.2 Name resolution: `/etc/hosts` (✅ RECORDED content)

```bash
# [ALL NODES]
sudo vi /etc/hosts
```

Make it contain **exactly** these three lines (plus the default localhost lines), with no old or duplicate entries:

```text
192.168.56.20 pg-node1
192.168.56.21 pg-node2
192.168.56.22 pg-node3
```

```bash
# [ALL NODES]
getent ahostsv4 pg-node1 pg-node2 pg-node3   # each name → its 192.168.56.x address
ping -c 3 192.168.56.21
```

> **vi basics:** press `i` to type, `Esc` to stop typing, `:wq` + Enter to save and quit, `:q!` to quit without saving.

### 7.3 Internet DNS fix (✅ RECORDED on pg-node1)

If `dnf` can't reach the internet (`getent hosts yum.oracle.com` returns nothing), set public DNS servers on the NAT connection:

```bash
# [the affected node]
sudo nmcli connection modify "System eth0" ipv4.dns "8.8.8.8 1.1.1.1" ipv4.ignore-auto-dns yes
sudo nmcli connection up "System eth0"
getent hosts yum.oracle.com
```

### 7.4 Firewall (✅ RECORDED end state: firewalld **active**, SELinux **enforcing**)

This lab keeps both security layers **on** and opens only what the cluster needs.

```bash
# [ALL NODES]
sudo systemctl unmask firewalld                  # ✅ RECORDED (it was masked on pg-node1)
sudo systemctl enable --now firewalld            # ✅ RECORDED
sudo firewall-cmd --permanent --add-service=postgresql     # ✅ RECORDED  (5432)
# 🔧 RECONSTRUCTED commands; ✅ RECORDED resulting rules (same pattern the lab used for MySQL):
for p in 2379 2380 8008; do
  sudo firewall-cmd --permanent --zone=public \
    --add-rich-rule="rule family=\"ipv4\" source address=\"192.168.56.0/24\" port port=\"$p\" protocol=\"tcp\" accept"
done
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

**Expected** (✅ RECORDED on pg-node1): `services: ... postgresql ssh` and rich rules for ports `2379`, `2380` and `8008` from `192.168.56.0/24`.

> The rich rules only allow the cluster's own private network, not the whole world. Safer than opening the ports to everyone.

---

## 8. Step 3 – Install PostgreSQL 17 (all nodes)

✅ **RECORDED** (the exact `dnf history` commands):

```bash
# [ALL NODES]
sudo dnf makecache
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-8-x86_64/pgdg-redhat-repo-latest.noarch.rpm
sudo dnf -qy module disable postgresql     # hide Oracle Linux's own, older PostgreSQL module
sudo dnf install -y postgresql17-server postgresql17
psql --version                             # psql (PostgreSQL) 17.x
```

> **Do NOT run `initdb` and do NOT enable `postgresql-17.service`.** Patroni creates the database and starts PostgreSQL itself. If systemd started PostgreSQL too, two managers would fight over the same data directory. ✅ RECORDED state: `postgresql-17` is **inactive / disabled** on every node.

Fix the SELinux labels of the data area (✅ RECORDED):

```bash
# [ALL NODES]
sudo restorecon -Rv /var/lib/pgsql/17
```

---

## 9. Step 4 – Install and start etcd (all nodes)

etcd is installed from the official release tarball (✅ RECORDED, from shell history).

### 9.1 Download and install the binaries

```bash
# [ALL NODES]
sudo dnf install -y curl tar
curl -L https://storage.googleapis.com/etcd/v3.7.3/etcd-v3.7.3-linux-amd64.tar.gz -o /tmp/etcd-v3.7.3-linux-amd64.tar.gz
tar -xzf /tmp/etcd-v3.7.3-linux-amd64.tar.gz -C /tmp
sudo cp /tmp/etcd-v3.7.3-linux-amd64/etcd    /usr/local/bin/
sudo cp /tmp/etcd-v3.7.3-linux-amd64/etcdctl /usr/local/bin/
sudo cp /tmp/etcd-v3.7.3-linux-amd64/etcdutl /usr/local/bin/
etcd --version          # etcd Version: 3.7.3
```

> 💡 **BEST PRACTICE:** check the download against the `SHA256SUMS` file published with the etcd release before installing it.

### 9.2 Service user and folders (✅ RECORDED)

```bash
# [ALL NODES]
sudo useradd --system --home-dir /var/lib/etcd --shell /sbin/nologin etcd
sudo mkdir -p /etc/etcd /var/lib/etcd
sudo chown -R etcd:etcd /etc/etcd /var/lib/etcd
```

### 9.3 Configuration file `/etc/etcd/etcd.yml` (✅ RECORDED)

This is **pg-node1's** file. On the other nodes change only the lines marked `# CHANGE`.

```bash
# [ALL NODES]  (edit the marked values per node)
sudo tee /etc/etcd/etcd.yml <<'EOF'
name: 'pg-node1'                                                     # CHANGE: pg-node2 / pg-node3
data-dir: '/var/lib/etcd'

listen-peer-urls: 'http://192.168.56.20:2380'                        # CHANGE: .21 / .22
listen-client-urls: 'http://127.0.0.1:2379,http://192.168.56.20:2379' # CHANGE: .21 / .22

initial-advertise-peer-urls: 'http://192.168.56.20:2380'             # CHANGE: .21 / .22
advertise-client-urls: 'http://192.168.56.20:2379'                   # CHANGE: .21 / .22

initial-cluster: 'pg-node1=http://192.168.56.20:2380,pg-node2=http://192.168.56.21:2380,pg-node3=http://192.168.56.22:2380'
initial-cluster-state: 'new'
initial-cluster-token: '<CHOOSE-A-CLUSTER-TOKEN>'                    # same value on all 3 nodes
EOF
sudo chown etcd:etcd /etc/etcd/etcd.yml
sudo chmod 640 /etc/etcd/etcd.yml
```

| Setting | What it means |
|---|---|
| `name` | This member's name. Must match its entry in `initial-cluster`. |
| `listen-*-urls` | Addresses this etcd listens on. |
| `advertise-*-urls` | Addresses it tells the others to use. |
| `initial-cluster` | The full list of members. **Identical on all nodes.** |
| `initial-cluster-state: new` | Used only the very first time the cluster forms. |

### 9.4 systemd service (✅ RECORDED, `/etc/systemd/system/etcd.service`)

```bash
# [ALL NODES]
sudo tee /etc/systemd/system/etcd.service <<'EOF'
[Unit]
Description=etcd distributed key-value store
Documentation=https://etcd.io/docs/
After=network-online.target
Wants=network-online.target

[Service]
User=etcd
Group=etcd
Type=notify
ExecStart=/usr/local/bin/etcd --config-file=/etc/etcd/etcd.yml
Restart=on-failure
RestartSec=5
LimitNOFILE=40000

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
```

### 9.5 Start etcd on all three nodes

Run this on the three nodes **one right after the other**. The first member waits until a majority (2) has joined.

```bash
# [ALL NODES]   ✅ RECORDED
sudo systemctl enable --now etcd
sudo systemctl status etcd --no-pager
```

### 9.6 Check etcd

```bash
# [any node]
EP=http://192.168.56.20:2379,http://192.168.56.21:2379,http://192.168.56.22:2379
etcdctl --endpoints=$EP endpoint health -w table
etcdctl --endpoints=$EP endpoint status -w table
etcdctl --endpoints=$EP member list -w table
```

**Expected** (✅ RECORDED, 2026-12-21): all three endpoints `HEALTH true`, all on version `3.7.3`, exactly one with `IS LEADER true`, the same `RAFT TERM` and `RAFT INDEX` on all three.

> etcd 3.7 always uses the v3 API. Setting `ETCDCTL_API=3` now only prints a harmless "unrecognized environment variable" warning (✅ RECORDED).

---

## 10. Step 5 – Install and configure Patroni (all nodes)

### 10.1 Install (✅ RECORDED)

```bash
# [ALL NODES]
sudo dnf install -y patroni patroni-etcd
patroni --version      # patroni 4.1.5
```

> ✅ RECORDED: the lab also ran `dnf install -y python3-pip` and `python3.11 python3.11-pip` before this. The PGDG `patroni` packages bring their own Python dependencies (`python3.12-etcd`), so those extra packages are probably **not needed**.

### 10.2 Generate passwords

Patroni needs three passwords: the PostgreSQL superuser (`postgres`), the replication user (`replicator`) and an admin user (`admin`). ✅ The lab generated random ones with:

```bash
openssl rand -hex 32
```

> ⚠️ **Never paste a password into a command line, as the "prompt" text of `read -p`, or into a file you will publish.** It ends up in `~/.bash_history` in plain text. Keep passwords in a password manager.

### 10.3 `/etc/patroni.yml` (✅ RECORDED structure and values, passwords replaced)

This is **pg-node1's** file. On the other nodes change only the lines marked `# CHANGE`. The passwords must be **the same on all three nodes**.

```bash
# [ALL NODES]
sudo vi /etc/patroni.yml
```

```yaml
scope: postgres-ha
namespace: /service/
name: pg-node1                                   # CHANGE: pg-node2 / pg-node3

restapi:
  listen: 0.0.0.0:8008
  connect_address: 192.168.56.20:8008            # CHANGE: .21 / .22

etcd3:
  hosts:
    - 192.168.56.20:2379
    - 192.168.56.21:2379
    - 192.168.56.22:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    synchronous_mode: true
    synchronous_mode_strict: false
    postgresql:
      use_pg_rewind: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        wal_log_hints: "on"
        max_wal_senders: 10
        max_replication_slots: 10
        wal_keep_size: 512MB
        max_connections: 200
        password_encryption: scram-sha-256

  initdb:
    - encoding: UTF8
    - data-checksums

  pg_hba:
    - local all all peer
    - host all all 127.0.0.1/32 scram-sha-256
    - host replication replicator 192.168.56.0/24 scram-sha-256
    - host all all 192.168.56.0/24 scram-sha-256

  users:
    admin:
      password: "<ADMIN_PASSWORD>"
      options:
        - createrole
        - createdb

postgresql:
  listen: 0.0.0.0:5432
  connect_address: 192.168.56.20:5432            # CHANGE: .21 / .22
  data_dir: /var/lib/pgsql/17/data
  bin_dir: /usr/pgsql-17/bin

  authentication:
    superuser:
      username: postgres
      password: "<POSTGRES_SUPERUSER_PASSWORD>"
    replication:
      username: replicator
      password: "<REPLICATION_PASSWORD>"

  parameters:
    unix_socket_directories: '/var/run/postgresql'
```

What the important settings do:

| Setting | Meaning |
|---|---|
| `scope: postgres-ha` | The cluster name. Must be identical on all nodes. |
| `ttl: 30` | If the leader doesn't renew its lock in etcd for 30 s, a failover starts. |
| `maximum_lag_on_failover: 1048576` | A replica more than 1 MB behind is not allowed to become leader. |
| `synchronous_mode: true` | One standby is always synchronous: committed data exists on 2 nodes. |
| `synchronous_mode_strict: false` | If no standby is available, the leader keeps accepting writes rather than blocking. |
| `use_pg_rewind: true` | An old leader can rejoin as a replica without a full re-copy. |
| `data-checksums` | Detects disk corruption in data pages. |
| `pg_hba` | Who may connect: local peer login, and password (SCRAM) logins from the cluster network only. |

Protect the file, since it holds passwords (✅ RECORDED: `root:postgres`, mode `640`):

```bash
# [ALL NODES]
sudo chown root:postgres /etc/patroni.yml
sudo chmod 640 /etc/patroni.yml
```

### 10.4 Point the service at `/etc/patroni.yml` (✅ RECORDED override)

The packaged unit expects `/etc/patroni/patroni.yml`. The lab keeps the file at `/etc/patroni.yml` and overrides the path with a systemd drop-in. (🔧 the command is reconstructed; ✅ the file content is recorded.)

```bash
# [ALL NODES]
sudo mkdir -p /etc/systemd/system/patroni.service.d
sudo tee /etc/systemd/system/patroni.service.d/override.conf <<'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/patroni /etc/patroni.yml
EOF
sudo systemctl daemon-reload
systemctl cat patroni | tail -4
```

---

## 11. Step 6 – Start the cluster

🔧 RECONSTRUCTED order. Start **one node first** so it can create the database, then the others.

```bash
# [pg-node1]
sudo systemctl enable --now patroni
sudo journalctl -u patroni -f       # wait for "I am (pg-node1), the leader with the lock"; Ctrl+C to stop watching
```

What happens: Patroni sees no cluster in etcd, runs `initdb` in `/var/lib/pgsql/17/data`, starts PostgreSQL, creates the `replicator` and `admin` users, and takes the leader lock.

```bash
# [pg-node2], then [pg-node3]
sudo systemctl enable --now patroni
```

Patroni on each of these nodes finds an existing leader, copies the leader's data with `pg_basebackup` and starts streaming as a replica.

---

## 12. Step 7 – Verify the cluster

```bash
# [any node]
sudo patronictl -c /etc/patroni.yml list
```

✅ **RECORDED live output (2026-12-21):**

```text
+ Cluster: postgres-ha (7714298251583782807) ---------+----+-------------+-----+------------+-----+
| Member   | Host          | Role         | State     | TL | Receive LSN | Lag | Replay LSN | Lag |
+----------+---------------+--------------+-----------+----+-------------+-----+------------+-----+
| pg-node1 | 192.168.56.20 | Replica      | streaming |  6 |   0/6002B70 |   0 |  0/6002B70 |   0 |
| pg-node2 | 192.168.56.21 | Leader       | running   |  6 |             |     |            |     |
| pg-node3 | 192.168.56.22 | Sync Standby | streaming |  6 |   0/6002B70 |   0 |  0/6002B70 |   0 |
+----------+---------------+--------------+-----------+----+-------------+-----+------------+-----+
```

How to read it: exactly **one Leader**; the others are `streaming`; the same `TL` everywhere; `Lag` 0. Your leader may be a different node: roles move after failovers.

Check replication from inside PostgreSQL:

```bash
# [the LEADER node]
sudo -iu postgres psql -X -c "SELECT application_name, client_addr, state, sync_state, replay_lsn FROM pg_stat_replication ORDER BY 1"
```

✅ **RECORDED output (leader pg-node2):**

```text
 application_name |  client_addr  |   state   | sync_state | replay_lsn
------------------+---------------+-----------+------------+------------
 pg-node1         | 192.168.56.20 | streaming | async      | 0/6002B70
 pg-node3         | 192.168.56.22 | streaming | sync       | 0/6002B70
```

```bash
# [a STANDBY node]
sudo -iu postgres psql -XAt -c "SELECT pg_is_in_recovery();"     # t = standby, f = leader
```

---

## 13. Step 8 – Test replication

✅ RECORDED: the lab created this table on the leader and saw the row on another node. (Training example; exact historical commands may have differed slightly.)

```bash
# [the LEADER node]
sudo -iu postgres psql
```

```sql
CREATE DATABASE labdb;
\c labdb
CREATE TABLE ha_test (
    id BIGSERIAL PRIMARY KEY,
    message TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);
INSERT INTO ha_test (message) VALUES ('PostgreSQL HA replication is working!');
SELECT * FROM ha_test;
\q
```

```bash
# [a STANDBY node]  -- the row should already be there
sudo -iu postgres psql -d labdb -c "SELECT * FROM ha_test;"
sudo -iu postgres psql -d labdb -c "INSERT INTO ha_test (message) VALUES ('x');"   # fails: read-only standby (expected)
```

---

## 14. Switchover and failover

✅ RECORDED history: pg-node1 was originally leader with pg-node2 as sync standby; later pg-node2 became leader with pg-node3 as sync standby. The cluster is now on **timeline 6**, so leadership has changed several times.

### Planned switchover (💡 BEST PRACTICE procedure)

1. Check the cluster is healthy: `patronictl list` shows no lag, and etcd shows 3 healthy members.
2. Run:
   ```bash
   # [any node]
   sudo patronictl -c /etc/patroni.yml switchover postgres-ha
   ```
   Answer the prompts: current leader, new candidate (pick the sync standby), when (`now`), then confirm.
3. Run `patronictl list` again. The new leader is shown; the old leader rejoins as a replica (with `pg_rewind` if needed).

### Automatic failover

If the leader node dies, its lock in etcd expires after `ttl` (30 s), and Patroni promotes the healthiest standby within lag limits. To test it safely, stop Patroni on the leader (`sudo systemctl stop patroni`) and watch `patronictl list` from another node. **Don't** use `kill -9` or pull the power as a casual test.

---

## 15. Backup and restore

✅ RECORDED training example (logical backup of one database):

```bash
# [the LEADER node]
sudo -iu postgres pg_dump -Fc labdb -f /tmp/labdb.dump
ls -lh /tmp/labdb.dump && file /tmp/labdb.dump
sudo -iu postgres createdb labdb_restore
sudo -iu postgres pg_restore -d labdb_restore /tmp/labdb.dump
sudo -iu postgres psql -d labdb_restore -c "SELECT * FROM ha_test;"     # proves the restore worked
```

> A backup isn't proven until a restore works. Copy backups **off** the VMs.
> 💡 For real systems, add physical backups with point-in-time recovery (e.g. pgBackRest). Replication is **not** a backup: a `DROP TABLE` replicates too.

---

## 16. Daily operations: start, stop, after a reboot

```powershell
# [Windows PowerShell]  (lab folder)
vagrant halt        # clean shutdown of all three VMs
vagrant up          # start all three
```

> ⚠️ **Known issue after `vagrant up` (✅ RECORDED, 2026-12-21).** Vagrant boots the VMs **one after another**. pg-node1's Patroni starts while etcd on pg-node2/3 isn't reachable yet, waits 30 s (`TimeoutSec=30` in the unit), and systemd marks it **failed**. The other two nodes come up fine and elect a leader.
>
> **Fix:** once all three are up, restart Patroni on the failed node. It rejoins as a replica by itself:
> ```bash
> # [the node where `systemctl is-active patroni` says failed]
> sudo systemctl restart patroni
> sudo patronictl -c /etc/patroni.yml list
> ```
> 💡 **Permanent fix (optional, not applied in the lab):** give Patroni more start time and let it retry:
> ```bash
> sudo systemctl edit patroni      # add:
> # [Service]
> # TimeoutStartSec=180
> # Restart=on-failure
> # RestartSec=15
> ```

---

## 17. Troubleshooting

| Symptom | First checks |
|---|---|
| Node can't resolve another node | `/etc/hosts`, `getent ahostsv4 pg-node2`, no duplicate or old `192.168.x` lines |
| `dnf` can't download | `getent hosts yum.oracle.com`; apply the DNS fix in Section 7.3 |
| etcd inactive | `systemctl status etcd`, `journalctl -u etcd -n 100`, ownership of `/var/lib/etcd` and `/etc/etcd/etcd.yml` |
| etcd endpoint unhealthy | `member list`, ports 2379/2380 open (`firewall-cmd --list-all`), quorum (2 of 3 up) |
| Patroni `failed` after boot | `journalctl -u patroni -b`. If it shows "Failed to get list of machines … waiting on etcd", see [Section 16](#16-daily-operations-start-stop-after-a-reboot) |
| Patroni won't start | YAML indentation, file path in the override, owner/mode `root:postgres 640`, etcd reachable |
| No PostgreSQL on 5432 | `patronictl list`, `journalctl -u patroni`, `sudo ss -lntp \| grep 5432` |
| Standby not replicating | `pg_stat_replication` on the leader, `pg_hba` entry for `replicator`, firewall, passwords match on all nodes |
| Disk filling | `df -h`, `du -xhd1 /var/lib/pgsql`. **Never** delete WAL files by hand |

**Logs:** `sudo journalctl -u patroni -n 100 --no-pager`, `sudo journalctl -u etcd -n 100 --no-pager`.

---

## 18. Limitations

- **No TLS:** etcd, the Patroni REST API and PostgreSQL connections use plain HTTP/TCP on a private lab network.
- **No etcd authentication:** anyone on `192.168.56.0/24` can read and write etcd.
- **No connection router:** there is no HAProxy, PgBouncer or virtual IP in front of the cluster. Clients must find the leader themselves (or use a multi-host connection string with `target_session_attrs=read-write`).
- **No watchdog:** Patroni's watchdog (softdog) is not configured, so a frozen leader is not forcibly fenced.
- **etcd on the same VMs as PostgreSQL:** losing 2 VMs loses both etcd quorum and the database.
- **Small VMs:** 2 GB RAM each; not a performance reference.
- **Boot-order issue:** see [Section 16](#16-daily-operations-start-stop-after-a-reboot).
- **Backups:** only logical `pg_dump` examples; no scheduled or point-in-time backups.

---

## 19. Known gaps: verify before reproducing

- [ ] The exact order in which Patroni was first started on each node (the guide uses the standard order).
- [ ] The exact firewall commands for ports 2379/2380/8008 (the resulting rules are recorded; the commands follow the recorded MySQL pattern).
- [ ] Whether `python3.11` / `python3-pip` are actually needed.
- [ ] Full history of the failovers/switchovers that moved the cluster from timeline 1 to 6.
- [ ] Whether `/etc/hosts` was the same on all nodes at all times (earlier notes mention stale `192.168.56.x`/`192.168.1.x` lines and a duplicate `pg-node2` entry that had to be cleaned).

---

## 20. Safety rules

- Don't start `postgresql-17.service` while Patroni manages the data directory.
- Don't delete `/var/lib/pgsql/17/data` or `/var/lib/etcd` to "fix" a service.
- Don't run `etcdctl del` on Patroni's keys (`/service/postgres-ha/…`).
- Don't force-promote a replica because it looks stopped. Check `patronictl list` and etcd quorum first.
- Change IPs or node names on **all** nodes together, never on one.
- Keep passwords out of Git, screenshots and shell history.
