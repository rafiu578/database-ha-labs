# MySQL 8.4 InnoDB Cluster (3 nodes, single-primary)

A three-node **MySQL 8.4 LTS InnoDB Cluster** on Oracle Linux 8.10, built with **Vagrant + VirtualBox** on a Windows laptop and managed with **MySQL Shell**. Group Replication keeps all three copies in sync and automatically elects a new primary if the current one fails.

> **Status: working, verified live on 2026-12-21.** Cluster `internshipCluster` is `OK`: "Cluster is ONLINE and can tolerate up to ONE failure." `pg-node1` is PRIMARY (read/write), `pg-node2` and `pg-node3` are SECONDARY (read-only), and all three are ONLINE on MySQL 8.4.13.

> The VMs are named `pg-node1..3` because this cluster runs on the **same three VMs** as the separate [PostgreSQL + Patroni lab](../postgresql-patroni/README.md). The two clusters are independent: different software, ports and data. Neither depends on the other.

---

## Contents

1. [What you will build](#1-what-you-will-build)
2. [Key terms for beginners](#2-key-terms-for-beginners)
3. [How to read this guide](#3-how-to-read-this-guide)
4. [Requirements and versions](#4-requirements-and-versions)
5. [Network and ports](#5-network-and-ports)
6. [Step 1 – Create the three VMs](#6-step-1--create-the-three-vms)
7. [Step 2 – Name resolution and firewall (all nodes)](#7-step-2--name-resolution-and-firewall-all-nodes)
8. [Step 3 – Install MySQL 8.4 and MySQL Shell (all nodes)](#8-step-3--install-mysql-84-and-mysql-shell-all-nodes)
9. [Step 4 – First start and root password (all nodes)](#9-step-4--first-start-and-root-password-all-nodes)
10. [Step 5 – Prepare each instance for the cluster (all nodes)](#10-step-5--prepare-each-instance-for-the-cluster-all-nodes)
11. [Step 6 – Create the cluster and add members](#11-step-6--create-the-cluster-and-add-members)
12. [Step 7 – Verify the cluster](#12-step-7--verify-the-cluster)
13. [Step 8 – Test replication](#13-step-8--test-replication)
14. [Failover and switching the primary](#14-failover-and-switching-the-primary)
15. [Starting the cluster after all nodes were shut down](#15-starting-the-cluster-after-all-nodes-were-shut-down)
16. [MySQL Router (not installed in this lab)](#16-mysql-router-not-installed-in-this-lab)
17. [Backup and restore](#17-backup-and-restore)
18. [Troubleshooting](#18-troubleshooting)
19. [Limitations](#19-limitations)
20. [Known gaps: verify before reproducing](#20-known-gaps-verify-before-reproducing)

---

## 1. What you will build

```mermaid
flowchart LR
    subgraph HOST["Windows laptop · VirtualBox + Vagrant"]
        N1[("pg-node1 · 192.168.56.20<br/>PRIMARY · R/W")]
        N2[("pg-node2 · 192.168.56.21<br/>SECONDARY · R/O")]
        N3[("pg-node3 · 192.168.56.22<br/>SECONDARY · R/O")]
        N1 <== "Group Replication" ==> N2
        N1 <== "Group Replication" ==> N3
        N2 <== "Group Replication" ==> N3
    end
    APP["Application / mysql client"] -- "writes → 3306" --> N1
    SH["MySQL Shell (AdminAPI)"] -. "manages" .-> N1
```

**In plain words:**
- Three MySQL servers form a **group**. One is the **primary** and accepts writes; the other two are **secondaries** and are read-only.
- Every transaction is agreed by the group before it commits, so all three always hold the same data.
- If the primary fails, the remaining two (a majority) automatically elect a new primary.
- **MySQL Shell** (`mysqlsh`) is the admin tool that builds and manages the cluster with simple commands like `dba.createCluster()`.

---

## 2. Key terms for beginners

| Term | Meaning |
|---|---|
| **InnoDB Cluster** | MySQL's built-in HA solution: Group Replication + MySQL Shell (+ optionally MySQL Router). |
| **Group Replication (GR)** | The plugin that keeps the servers in sync. Members agree on each transaction before it commits. |
| **Single-primary mode** | Only one member accepts writes. This lab's mode. |
| **Primary / secondary** | The read/write member / the read-only members. |
| **Quorum / majority** | The group needs more than half its members (2 of 3) to keep working. |
| **MySQL Shell / AdminAPI** | `mysqlsh` is the command-line admin tool. **AdminAPI** is its set of commands: `dba.*` for setup, `cluster.*` for a running cluster. |
| **GTID** | Global Transaction ID, a unique ID on every transaction. GR requires GTIDs. |
| **Clone** | Copies a whole server's data from a donor to a new member. The easiest way to add a member. |
| **MySQL Router** | A small proxy that sends application connections to the current primary automatically. |
| **JS / SQL mode** | MySQL Shell runs in JavaScript (`\js`), Python (`\py`) or SQL (`\sql`) mode. **AdminAPI commands only work in JS or Python mode.** |

---

## 3. How to read this guide

| Label | Meaning |
|---|---|
| ✅ **RECORDED** | Taken directly from this lab: package history (`dnf history`), shell history and MySQL Shell logs read from the VMs, and live output from 2026-12-21. |
| 🔧 **RECONSTRUCTED** | The exact command wasn't preserved. This is the standard way to do the step (based on the MySQL 8.4 documentation), using the lab's recorded names. **Check before running.** |
| 💡 **OPTIONAL / BEST PRACTICE** | An improvement, not what the lab did. |

Where to run each command is shown at the top of each block: `# [Windows PowerShell]`, `# [ALL NODES]`, `# [pg-node1]`, `# [MySQL Shell, JS mode]`.

---

## 4. Requirements and versions

| Item | Value |
|---|---|
| Host | Windows 11, VirtualBox 7.2, Vagrant 2.4.9, ~6 GB free RAM |
| Vagrant box | `oraclelinux/8` version `8.10.700` (Oracle Linux 8.10) |
| MySQL Server | **8.4.13** (`mysql-community-server-8.4.13.1-1.el8`) ✅ RECORDED |
| MySQL Shell | **8.4.10** (`mysql-shell-8.4.10-1.el8`) ✅ RECORDED |
| Repository | MySQL official yum repo, `mysql-8.4-lts-community` ✅ RECORDED |
| Cluster name | `internshipCluster` ✅ RECORDED |
| Cluster admin account | `icadmin` ✅ RECORDED |

---

## 5. Network and ports

| Node | IP (private network) |
|---|---|
| pg-node1 | `192.168.56.20` |
| pg-node2 | `192.168.56.21` |
| pg-node3 | `192.168.56.22` |

| Port | Purpose | Firewall in this lab |
|---|---|---|
| 3306/tcp | MySQL clients, and Group Replication traffic (MySQL 8.4's default "MYSQL" communication stack runs over 3306) | ✅ allowed from `192.168.56.0/24` |
| 33061/tcp | Group Replication on the older "XCOM" communication stack | ✅ allowed from `192.168.56.0/24` |
| 33060/tcp | MySQL X Protocol (used by MySQL Shell/Router X sessions) | listening; not opened in the firewall |

---

## 6. Step 1 – Create the three VMs

The VMs are created with Vagrant exactly as in the PostgreSQL guide: same `Vagrantfile`, three VMs with 2 GB RAM and 2 vCPUs each.
→ Follow **[PostgreSQL guide, Step 1](../postgresql-patroni/README.md#6-step-1--create-the-three-vms-with-vagrant)**, then come back here.

If you build **only** the MySQL cluster, that is all you need from the other guide. MySQL does not need PostgreSQL, Patroni or etcd.

```powershell
# [Windows PowerShell]  (lab folder)
vagrant up
vagrant ssh pg-node1          # repeat the following steps on pg-node2 and pg-node3
```

---

## 7. Step 2 – Name resolution and firewall (all nodes)

### 7.1 `/etc/hosts` (✅ RECORDED content)

Group Replication members find each other **by host name**, so every node must resolve every other node to its private IP.

```bash
# [ALL NODES]
sudo vi /etc/hosts       # add these 3 lines; remove any old/duplicate pg-node lines
```

```text
192.168.56.20 pg-node1
192.168.56.21 pg-node2
192.168.56.22 pg-node3
```

```bash
# [ALL NODES]
getent hosts pg-node1; getent hosts pg-node2; getent hosts pg-node3
```

> A node resolving **its own** name may return an IPv6 address from the Vagrant NAT adapter (✅ observed 2026-12-21). That is harmless here, because the other members resolve it through `/etc/hosts`, and MySQL reports itself as `pg-nodeN:3306`.

### 7.2 Firewall (✅ RECORDED, exact commands from pg-node3's history)

```bash
# [ALL NODES]
sudo systemctl enable --now firewalld
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="192.168.56.0/24" port port="3306" protocol="tcp" accept'
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="192.168.56.0/24" port port="33061" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-rich-rules
```

SELinux stays **enforcing** (✅ RECORDED). The packaged `mysqld` runs fine under the default policy on standard ports.

### 7.3 Internet access check

If `dnf` can't reach the internet, see the DNS fix in the [PostgreSQL guide, Section 7.3](../postgresql-patroni/README.md#7-step-2--basic-os-setup-all-nodes).

---

## 8. Step 3 – Install MySQL 8.4 and MySQL Shell (all nodes)

### 8.1 Add the MySQL repository (✅ RECORDED)

```bash
# [ALL NODES]
sudo dnf install -y https://repo.mysql.com/mysql84-community-release-el8-3.noarch.rpm
sudo dnf module disable mysql -y        # hide Oracle Linux's own MySQL module so the official packages are used
```

### 8.2 Make sure the 8.4 LTS repo is the active one (✅ RECORDED)

On this system the repo package enabled the **9.7** LTS repos by default. The lab switched to 8.4:

```bash
# [ALL NODES]
sudo dnf config-manager --set-disabled mysql-9.7-lts-community mysql-tools-9.7-lts-community
sudo dnf config-manager --set-enabled  mysql-8.4-lts-community mysql-tools-8.4-lts-community
dnf repolist --enabled | grep mysql
```

**Expected** (✅ RECORDED): `mysql-8.4-lts-community`, `mysql-connectors-community` and `mysql-tools-8.4-lts-community`.

### 8.3 Install a pinned server version, and the shell (✅ RECORDED)

```bash
# [ALL NODES]
sudo dnf list --showduplicates mysql-community-server       # shows available versions
sudo dnf install -y mysql-community-server-8.4.13.1-1.el8   # same exact version on every node
sudo dnf install -y mysql-shell
mysql --version      # Ver 8.4.13 ...
mysqlsh --version    # Ver 8.4.10 ...
```

> ✅ **Lesson recorded on pg-node2:** it was first installed **without** a version number while the wrong repo was enabled, which pulled a newer release. It then had to be downgraded with:
> ```bash
> sudo dnf downgrade mysql-community-server-8.4.13.1-1.el8 mysql-community-client-8.4.13.1-1.el8 mysql-community-client-plugins-8.4.13.1-1.el8 mysql-community-common-8.4.13.1-1.el8 mysql-community-icu-data-files-8.4.13.1-1.el8 mysql-community-libs-8.4.13.1-1.el8
> ```
> **Pin the version** so all members run the same release.

The server config stays the package default (✅ RECORDED `/etc/my.cnf`):

```ini
[mysqld]
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
log-error=/var/log/mysqld.log
pid-file=/var/run/mysqld/mysqld.pid
```

All cluster settings (GTIDs, server ID, Group Replication) are written later by MySQL Shell into `/var/lib/mysql/mysqld-auto.cnf`. **You don't edit `my.cnf` by hand.**

---

## 9. Step 4 – First start and root password (all nodes)

```bash
# [ALL NODES]   ✅ RECORDED
sudo systemctl enable --now mysqld
sudo systemctl status mysqld --no-pager
sudo grep 'temporary password' /var/log/mysqld.log      # MySQL generates a one-time root password on first start
mysql -u root -p                                        # paste the temporary password when asked
```

You must change the temporary password before doing anything else (🔧 RECONSTRUCTED):

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '<NEW_STRONG_ROOT_PASSWORD>';
EXIT;
```

> MySQL's default password policy needs upper and lower case, a digit and a symbol, 8+ characters. Type passwords at the prompt. Never put them on the command line (`-pSecret`) or in Git.

---

## 10. Step 5 – Prepare each instance for the cluster (all nodes)

Open MySQL Shell **on each node** and let it check and fix the instance configuration.

```bash
# [ALL NODES]
mysqlsh root@localhost:3306
```

MySQL Shell starts in JS mode (prompt ends with `JS >`). If it shows `SQL >`, type `\js` first.

✅ RECORDED that these AdminAPI calls ran on all three nodes (from each node's MySQL Shell log, 2026-12-01). The exact arguments were not preserved, so the arguments below are 🔧 RECONSTRUCTED:

```js
// [MySQL Shell, JS mode, ALL NODES]
dba.checkInstanceConfiguration()                                  // lists what must change
dba.configureInstance('root@localhost:3306', {clusterAdmin: "'icadmin'@'%'"})
```

- `checkInstanceConfiguration` reports missing settings (GTID mode, server ID, etc.).
- `configureInstance` applies them (saved in `mysqld-auto.cnf`) and creates the cluster admin account **`icadmin`**. It asks for a new password for `icadmin`: **use the same password on all three nodes.** If it says a restart is needed, answer **y** to let it restart MySQL.

> In the MySQL Shell log you will see `MySQL Error 1141 … There is no such grant defined for user 'icadmin'`. ✅ That's normal: the shell checks whether `icadmin` exists before creating it.

Check again; it should now say the instance is ready:

```js
dba.checkInstanceConfiguration()      // expect: "The instance 'pg-nodeN:3306' is valid for InnoDB Cluster usage."
\q
```

---

## 11. Step 6 – Create the cluster and add members

✅ RECORDED: the cluster was created on **2026-12-01** from MySQL Shell on **pg-node3**, connected as **`icadmin@192.168.56.20:3306`** (so `pg-node1` became the first member/primary). Then the other members were added with `cluster.addInstance(...)`. The exact option values were not preserved; the commands below are 🔧 RECONSTRUCTED.

### 11.1 Create the cluster on pg-node1

```bash
# [any node]
mysqlsh icadmin@192.168.56.20:3306
```

```js
// [MySQL Shell, JS mode]
var cluster = dba.createCluster('internshipCluster')
```

This turns on Group Replication on pg-node1 and makes it the first member and **primary**, in **single-primary** mode (the default).

### 11.2 Add pg-node2 and pg-node3

```js
// [MySQL Shell, JS mode, same session]
cluster.addInstance('icadmin@pg-node2:3306', {recoveryMethod: 'clone'})
cluster.addInstance('icadmin@pg-node3:3306', {recoveryMethod: 'clone'})
```

- `recoveryMethod: 'clone'` copies a full snapshot from an existing member. It's the safest choice for a brand-new member. The shell restarts the new member during the clone. That is expected.
- Wait until each command reports **"The instance … was successfully added to the cluster."**

### 11.3 Save the login (optional, ✅ RECORDED)

MySQL Shell offered to save the passwords, and the lab accepted. On pg-node1 the saved logins are `icadmin@192.168.56.20:3306`, `icadmin@localhost:3306` and `root@localhost:3306`, stored in `~/.mylogin.cnf` (obfuscated, not encrypted). Convenient, but anyone with access to the `vagrant` account can use them.

---

## 12. Step 7 – Verify the cluster

```bash
# [any node]
mysqlsh icadmin@192.168.56.20:3306
```

```js
// [MySQL Shell, JS mode]
var cluster = dba.getCluster()
cluster.status()
```

✅ **RECORDED live output (2026-12-21):**

```json
{
    "clusterName": "internshipCluster",
    "defaultReplicaSet": {
        "name": "default",
        "primary": "pg-node1:3306",
        "ssl": "REQUIRED",
        "status": "OK",
        "statusText": "Cluster is ONLINE and can tolerate up to ONE failure.",
        "topology": {
            "pg-node1:3306": { "memberRole": "PRIMARY",   "mode": "R/W", "status": "ONLINE", "version": "8.4.13", "replicationLag": "applier_queue_applied" },
            "pg-node2:3306": { "memberRole": "SECONDARY", "mode": "R/O", "status": "ONLINE", "version": "8.4.13", "replicationLag": "applier_queue_applied" },
            "pg-node3:3306": { "memberRole": "SECONDARY", "mode": "R/O", "status": "ONLINE", "version": "8.4.13", "replicationLag": "applier_queue_applied" }
        },
        "topologyMode": "Single-Primary"
    },
    "groupInformationSourceMember": "pg-node1:3306"
}
```

*(Formatting condensed; `address`, `readReplicas` and `role: HA` fields omitted.)*

**How to read it:**
- `status: OK` with "can tolerate up to ONE failure" means healthy.
- Exactly one `PRIMARY` / `R/W`.
- All three `ONLINE`.
- `applier_queue_applied` means no transactions are waiting to be applied.

Same check with plain SQL, from any node:

```sql
SELECT MEMBER_HOST, MEMBER_STATE, MEMBER_ROLE, MEMBER_VERSION
FROM performance_schema.replication_group_members;
```

---

## 13. Step 8 – Test replication

💡 Suggested test (not part of the recorded history):

```bash
# [pg-node1 = PRIMARY]
mysqlsh icadmin@192.168.56.20:3306 --sql
```

```sql
CREATE DATABASE labdb;
CREATE TABLE labdb.ha_test (
  id INT AUTO_INCREMENT PRIMARY KEY,            -- Group Replication requires a primary key
  message VARCHAR(200) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO labdb.ha_test (message) VALUES ('MySQL InnoDB Cluster replication is working!');
```

```bash
# [pg-node2 = SECONDARY]
mysqlsh icadmin@192.168.56.21:3306 --sql -e "SELECT * FROM labdb.ha_test;"                  # row is there
mysqlsh icadmin@192.168.56.21:3306 --sql -e "INSERT INTO labdb.ha_test (message) VALUES ('x');"
# ↑ fails with "--super-read-only" error: secondaries are read-only (expected)
```

---

## 14. Failover and switching the primary

> ✅ RECORDED scope: a successful failover test is **not** confirmed in this lab's records. These are the standard procedures (💡).

**Planned primary change:**

```js
// [MySQL Shell, JS mode]
var cluster = dba.getCluster()
cluster.setPrimaryInstance('pg-node2:3306')
cluster.status()            // pg-node2 now PRIMARY
```

**Automatic failover test (lab only):** stop MySQL on the primary (`sudo systemctl stop mysqld`), then run `cluster.status()` from another node. One secondary becomes PRIMARY within seconds. Start the stopped node again (`sudo systemctl start mysqld`); it rejoins automatically as a SECONDARY. If it doesn't, run `cluster.rejoinInstance('icadmin@pg-node1:3306')`.

---

## 15. Starting the cluster after all nodes were shut down

When **all three** members are stopped (for example `vagrant halt` then `vagrant up`), no group exists for them to rejoin. Each node tries, fails and gives up. ✅ RECORDED on 2026-12-21, in each node's `/var/log/mysqld.log`:

```text
[GCS] Error connecting to all peers. Member join failed. Local port: 3306
[GCS] The member was unable to join the group. Local port: 3306
Timeout on wait for view after joining group
```

This is called a **complete outage**. `mysqld` is running, but Group Replication isn't. It does not fix itself.

**Fix (✅ RECORDED, the exact procedure used on 2026-12-21):**

```bash
# [Windows PowerShell]
cd $HOME\OracleLinux-HA-Lab
vagrant ssh pg-node1
```

```bash
# [pg-node1]
mysqlsh icadmin@192.168.56.20:3306
```

```js
// [MySQL Shell] -- if the prompt shows "SQL >", type \js first
var cluster = dba.rebootClusterFromCompleteOutage('internshipCluster')
cluster.status()
```

What it does (✅ RECORDED output): it checks all three members' transaction history, restarts the group on the most up-to-date member (`pg-node1:3306 was restored`), then rejoins `pg-node2` and `pg-node3` ("Incremental state recovery was selected because it seems to be safely usable"), and ends with **"The Cluster was successfully rebooted."**

> If it reports that **another** node has newer transactions, **don't force it.** Exit (`\q`) and run the same command from that node instead.
> The notes `User 'mysql_innodb_cluster_…' already existed … will be deleted and created again with a new password` are normal: the shell rotates its internal replication accounts.

> ⚠️ **Common mistake (✅ RECORDED):** typing the command at the `SQL >` prompt. The shell then shows `->` continuation lines and waits for a `;`. Type `\c` to cancel, `\js` to switch modes, then run it again.

---

## 16. MySQL Router (not installed in this lab)

✅ RECORDED: `mysqlrouter` is **not installed** on any node. Applications must connect to the current primary themselves.

💡 To add it (standard procedure, not done in this lab):

```bash
# [the application host or any node]
sudo dnf install -y mysql-router-community
sudo mysqlrouter --bootstrap icadmin@192.168.56.20:3306 --user=mysqlrouter
sudo systemctl enable --now mysqlrouter
# then connect apps to port 6446 (read/write → primary) or 6447 (read-only → secondaries)
```

---

## 17. Backup and restore

💡 Simple logical backup with MySQL Shell's dump utility (not part of the recorded history):

```bash
# [any node]
mysqlsh icadmin@192.168.56.20:3306 -- util dump-schemas labdb --outputUrl=/tmp/labdb-dump
mysqlsh icadmin@192.168.56.20:3306 -- util load-dump /tmp/labdb-dump   # restore (into a test server, or after dropping the schema)
```

> Replication is **not** a backup: a `DROP TABLE` replicates to every member instantly. Copy backups off the VMs and test restores.

---

## 18. Troubleshooting

| Symptom | Meaning / fix |
|---|---|
| `->` lines after an AdminAPI command | You're in SQL mode. `\c`, `\js`, retry. |
| All members `OFFLINE` after a reboot, "Member join failed" in `mysqld.log` | Complete outage → [Section 15](#15-starting-the-cluster-after-all-nodes-were-shut-down). |
| One member `OFFLINE` / `(MISSING)` | `sudo systemctl status mysqld` on it; then `cluster.rejoinInstance('icadmin@pg-nodeN:3306')`. |
| `Error on opening a connection to peer node pg-nodeX:3306` | That peer is down or unreachable: check `/etc/hosts`, firewall rich rules, `mysqld` running there. |
| `addInstance` fails with an errant GTID message | The new member has transactions the cluster doesn't. Use `recoveryMethod: 'clone'`. |
| Wrong MySQL version installed | Wrong repo enabled; see Section 8.2 and pin the version. |
| `Access denied for user 'icadmin'` | `icadmin` must exist with the **same password** on every node (created by `configureInstance`). |
| Can't log in as root after install | Use the temporary password from `sudo grep 'temporary password' /var/log/mysqld.log`, then `ALTER USER`. |

**Useful logs:** `/var/log/mysqld.log` (server), `~/.mysqlsh/mysqlsh.log` (MySQL Shell, including every AdminAPI call).

---

## 19. Limitations

- **No MySQL Router:** no automatic client redirection after a primary change.
- **Failover not formally tested:** the records don't confirm a failover test (the complete-outage recovery *was* exercised on 2026-12-21).
- **Shares VMs with the PostgreSQL lab:** both databases compete for 2 GB RAM per VM. Fine for learning only.
- **Complete-outage restart is manual** after every full shutdown ([Section 15](#15-starting-the-cluster-after-all-nodes-were-shut-down)).
- **Saved credentials** in `~/.mylogin.cnf` are obfuscated, not encrypted.
- **No scheduled backups.**
- **Single region, single host:** the "three servers" are three VMs on one laptop.

---

## 20. Known gaps: verify before reproducing

- [ ] The exact `configureInstance`, `createCluster` and `addInstance` options (only the calls themselves and the connection used were recorded).
- [ ] The recovery method used when the members were first added (clone or incremental).
- [ ] `server_id` values and the Group Replication communication stack (`cluster.options()` shows them).
- [ ] Whether the 33061 firewall rule is still needed (it is only used by the XCOM stack).
- [ ] Failover test results.

To read the live settings:

```js
// [MySQL Shell, JS mode]
dba.getCluster().options()
```
