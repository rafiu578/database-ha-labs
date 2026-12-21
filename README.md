# Database High-Availability Labs

Three database clusters, each built from scratch on a single Windows laptop with VirtualBox and documented step by step: from creating the virtual machines to verifying failover-ready clusters.

| Lab | Technology | Nodes | Status | Guide |
|---|---|---|---|---|
| **Oracle RAC** | Oracle Database 19c (19.3) RAC · Grid Infrastructure · ASM · Oracle Linux 8.10 | 2 | ✅ Fully operational as a learning lab (both instances open). Unpatched base release, no paid support files used | [oracle-rac-19c](oracle-rac-19c/README.md) |
| **PostgreSQL HA** | PostgreSQL 17.12 · Patroni 4.1.5 · etcd 3.7.3 · Oracle Linux 8.10 | 3 | ✅ Verified 2026-12-21: leader + sync standby + replica, 0 lag | [postgresql-patroni](postgresql-patroni/README.md) |
| **MySQL HA** | MySQL 8.4.13 InnoDB Cluster · Group Replication · MySQL Shell · Oracle Linux 8.10 | 3 | ✅ Verified 2026-12-21: 3/3 ONLINE, tolerates 1 failure | [mysql-innodb-cluster](mysql-innodb-cluster/README.md) |

Each guide stands on its own and is written for readers with **no prior database experience**: it explains the key terms, shows where every command runs, gives the expected result after each phase, and lists the real errors met during the build with their fixes.

## How the three labs compare

| | Oracle RAC | PostgreSQL + Patroni | MySQL InnoDB Cluster |
|---|---|---|---|
| Design | **Shared disk**: all nodes run the *same* database at once | **Shared nothing**: one leader, streaming copies | **Shared nothing**: one primary, group-replicated copies |
| Writes accepted on | Every node | Leader only | Primary only |
| Who decides failover | Oracle Clusterware (voting disk) | Patroni, using etcd for consensus | Group Replication (built-in consensus) |
| Storage | ASM on shared virtual disks | Local disk per node | Local disk per node |
| Admin tools | `crsctl`, `srvctl`, `asmcmd`, `sqlplus` | `patronictl`, `etcdctl`, `psql` | `mysqlsh` (AdminAPI), `mysql` |
| VMs | `rac-node1`, `rac-node2` (6 GB each) | `pg-node1..3` (2 GB each) | same `pg-node1..3` VMs |

## How honest is each step?

Every guide labels its content:

- ✅ **RECORDED**: taken from the lab's own records (build runbook, config files, package and shell history read from the VMs, live command output).
- 🔧 **RECONSTRUCTED**: the exact original command wasn't preserved. A standard command using the lab's recorded values; verify before running.
- 💡 **OPTIONAL / BEST PRACTICE**: an improvement that the lab did not use.

Each guide ends with **Limitations** and **Known gaps** sections.

## About the Oracle lab and paid patches

The Oracle RAC lab runs entirely on Oracle's **19.3 base-release** software and the free Oracle Linux distribution. Oracle's quarterly **Release Updates** (e.g. 19.15) can only be downloaded with a **paid My Oracle Support contract**, which was not available. They were therefore not applied. The cluster and database are fully functional on 19.3, but unpatched and unsupported. [The Oracle guide explains why it works and what the limits are](oracle-rac-19c/README.md#2-how-this-works-without-paid-oracle-support-files).

## Repository layout

```text
database-ha-labs/
├── README.md                       ← you are here
├── .gitignore                      ← blocks ISOs, Oracle ZIPs, keys, response files, dumps
├── oracle-rac-19c/README.md
├── postgresql-patroni/README.md
└── mysql-innodb-cluster/README.md
```

## What this repository does NOT contain

- No Oracle software, ISOs, RPMs or patch files (download them yourself under the vendor's terms).
- No passwords, private keys, response files with secrets, or database dumps. Every password in the guides is a `<PLACEHOLDER>`.

## Host used

Windows 11 Pro laptop · AMD Ryzen 7 7730U · 16 GB RAM · VirtualBox 7.2 · Vagrant 2.4.9
