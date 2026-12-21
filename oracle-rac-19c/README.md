# Oracle Database 19c Two-Node RAC on Oracle Linux 8.10

A working two-node **Oracle Real Application Clusters (RAC)** lab built on a single Windows laptop with VirtualBox, using only Oracle's **free 19.3 base-release software** (no paid My Oracle Support patches).

> **Status: fully operational as a learning lab.**
> Clusterware is online on both nodes, ASM has the `CRS`, `DATA` and `FRA` disk groups mounted, and the RAC database `PROD` runs two open instances (`PROD1` on node 1, `PROD2` on node 2) in `READ WRITE` mode with 15 valid components and zero invalid objects.
> It is **not patched, not Oracle-certified and not production-ready**. Read [Section 2](#2-how-this-works-without-paid-oracle-support-files) and [Section 16](#16-limitations).

---

## Contents

1. [What you will build](#1-what-you-will-build)
2. [How this works without paid Oracle Support files](#2-how-this-works-without-paid-oracle-support-files)
3. [Key terms for beginners](#3-key-terms-for-beginners)
4. [How to read this guide](#4-how-to-read-this-guide)
5. [Requirements](#5-requirements)
6. [Network plan](#6-network-plan)
7. [Storage plan](#7-storage-plan)
8. [Step 1 – Create the virtual machines](#8-step-1--create-the-virtual-machines)
9. [Step 2 – Prepare Oracle Linux on both nodes](#9-step-2--prepare-oracle-linux-on-both-nodes)
10. [Step 3 – Install Grid Infrastructure (the cluster)](#10-step-3--install-grid-infrastructure-the-cluster)
11. [Step 4 – Create the DATA and FRA disk groups](#11-step-4--create-the-data-and-fra-disk-groups)
12. [Step 5 – Install the Database software](#12-step-5--install-the-database-software)
13. [Step 6 – Create the RAC database](#13-step-6--create-the-rac-database)
14. [Step 7 – Verify everything](#14-step-7--verify-everything)
15. [Troubleshooting: real errors from this build](#15-troubleshooting-real-errors-from-this-build)
16. [Limitations](#16-limitations)
17. [Known gaps: verify before reproducing](#17-known-gaps-verify-before-reproducing)
18. [Safety and secrets](#18-safety-and-secrets)
19. [References](#19-references)

---

## 1. What you will build

```mermaid
flowchart TB
    subgraph HOST["Windows 11 laptop · VirtualBox 7.2"]
        subgraph N1["rac-node1 (Oracle Linux 8.10)"]
            A1["+ASM1"] --- D1["PROD1 instance"]
        end
        subgraph N2["rac-node2 (Oracle Linux 8.10)"]
            A2["+ASM2"] --- D2["PROD2 instance"]
        end
        SS[("Shared disks<br/>CRS 5 GB · DATA 20 GB · FRA 15 GB")]
        N1 <-- "private interconnect<br/>192.168.56.0/24 (enp0s8)" --> N2
        N1 --- SS
        N2 --- SS
    end
    C["Clients"] -- "public network 10.10.20.0/24 (enp0s3)<br/>SCAN rac-scan.racdomain.com:1521" --> N1
    C --> N2
```

**In plain words:** two Linux servers share the same disks. Oracle Clusterware joins them into one cluster, ASM manages the shared disks, and one database (`PROD`) runs on **both** servers at the same time. If one server stops, the database stays available on the other.

| Component | Value |
|---|---|
| Cluster name | `rac-cluster` |
| Nodes | `rac-node1`, `rac-node2` |
| ASM instances | `+ASM1`, `+ASM2` |
| Database | `prod` (non-CDB), instances `PROD1`, `PROD2` |
| Disk groups | `CRS` (~5 GB), `DATA` (~20 GB), `FRA` (~15 GB) |
| Oracle version | 19c base release **19.3.0.0** (Grid and Database) |

---

## 2. How this works without paid Oracle Support files

### What was used, and what it costs

| Item | Where it comes from | Paid support contract needed? |
|---|---|---|
| Oracle Linux 8.10 ISO (`OracleLinux-R8-U10-x86_64-dvd.iso`) | Oracle Linux public downloads | **No.** Oracle Linux is free to download and use. |
| Oracle Linux packages, including `oracle-database-preinstall-19c` | Public Oracle Linux yum repositories (`yum.oracle.com`) | **No.** |
| Grid Infrastructure 19.3 (`LINUX.X64_193000_grid_home.zip`) | Oracle Database 19c download page on oracle.com | **No.** This is the base release, offered for download under Oracle's license terms. |
| Database 19.3 (`LINUX.X64_193000_db_home.zip`) | Same page | **No.** |
| Release Update 19.15 (Grid + Database) and later patches | **My Oracle Support (MOS) only** | **Yes.** Downloading Release Updates requires an Oracle support contract. |

The lab owner did not have a paid Oracle support account, so **Release Update 19.15 and `datapatch` were never applied.** The whole lab runs on the base release only.

> Downloading software does not by itself give you a license to use it. Read and follow Oracle's license terms. Never use unofficial "patch mirror" sites or redistributed Oracle files.

### Why the cluster works fully without the patches

1. **19.3 is a complete product, not a partial one.** The base-release ZIPs contain the full Grid Infrastructure (Clusterware + ASM) and the full Database Enterprise Edition. Every feature this lab uses (Clusterware, ASM, VIPs, SCAN listeners, RAC database, DBCA, `srvctl`) is in 19.3.
2. **Release Updates fix problems; they do not add the cluster.** A Release Update (RU) is a quarterly bundle of **bug fixes and security fixes** applied on top of the base release. Skipping it means the lab carries every bug and security issue Oracle fixed after 19.3, but it does not remove any feature.
3. **`datapatch` only applies the SQL part of a patch.** It loads the SQL changes from an RU into the database dictionary. With no RU installed, there is nothing for `datapatch` to apply. This lab's database dictionary is a consistent 19.3 dictionary: 15 components `VALID`, 0 invalid objects.
4. **The gap was operating-system age, and it was bridged with documented workarounds.** 19.3 was released before Oracle Linux 8 existed in its current form, so its installer does not recognise Oracle Linux 8.10. Oracle's own guidance ties full Oracle Linux 8 support to later Release Updates. This lab got around the installer checks with two workarounds:
   - `CV_ASSUME_DISTID=OL7`: tells the installer's checks to treat the OS as Oracle Linux 7. **This does not downgrade the OS.** It only changes what the prerequisite checker expects.
   - `-ignorePrereqFailure` / `-ignorePreReqs`: lets the installer continue past prerequisite warnings. The Grid log records `CLSRSC-363: User ignored prerequisites during installation`.

**Result:** a cluster that runs correctly for learning and testing, but that Oracle would not support. See [Section 16](#16-limitations) for exactly what that means.

---

## 3. Key terms for beginners

| Term | Meaning |
|---|---|
| **RAC** (Real Application Clusters) | One Oracle database served by several servers at once. Each server runs an *instance* of the same database. |
| **Instance** | The running Oracle processes and memory on one server (`PROD1`, `PROD2`). The *database* is the files on disk. |
| **Grid Infrastructure (GI)** | Oracle's cluster software. It contains **Clusterware** and **ASM**. Installed before the database. |
| **Clusterware** | Keeps the nodes in a cluster, watches services and restarts or moves them on failure. Tools: `crsctl`, `srvctl`. |
| **ASM** (Automatic Storage Management) | Oracle's own volume manager and filesystem for database files. Disks are grouped into **disk groups** (`+DATA`, `+FRA`). |
| **OCR / voting disk** | Cluster configuration and membership files. Here they live in the `CRS` disk group. |
| **Public network** | The network clients use to reach the database. |
| **Private interconnect** | A separate network the nodes use to talk to each other: heartbeats and memory (cache fusion) traffic. |
| **VIP** (virtual IP) | An extra IP per node that moves to the other node if its node dies, so clients fail over quickly. |
| **SCAN** (Single Client Access Name) | One DNS name (`rac-scan.racdomain.com`) that resolves to three IPs and is used by all clients. |
| **FRA** (Fast Recovery Area) | Disk space for backups, archived logs and flashback logs. |
| **DBCA** | Database Configuration Assistant, the tool that creates the database. |
| **Response file (`.rsp`)** | A text file holding all installer answers, so the installer can run without a GUI (silent mode). |
| **`root.sh`** | A script the installer asks you to run as `root` on each node. Order matters. |

---

## 4. How to read this guide

Every step is labelled so you know how much to trust it:

| Label | Meaning |
|---|---|
| ✅ **RECORDED** | Taken from this lab's own build records: the exact command, value or output that was used. |
| 🔧 **RECONSTRUCTED** | The exact original command was not preserved. This is a standard way to perform the step, filled in with the lab's recorded values. **Check it before running.** |
| 💡 **OPTIONAL / BEST PRACTICE** | An improvement or safer alternative. Not what the lab did. |

**Where to run each command** is shown at the top of each code block:

- `# [Windows PowerShell]` runs on the laptop.
- `# [node1 as root]`, `# [both nodes as root]`, `# [node1 as grid]`, `# [node1 as oracle]` run inside the VMs.

`sudo -iu grid <command>` means "run this command as the `grid` user with its login environment".

---

## 5. Requirements

### Host (✅ RECORDED)

| Item | Lab value |
|---|---|
| Host OS | Windows 11 Pro |
| Hypervisor | VirtualBox 7.2.22 |
| CPU | AMD Ryzen 7 7730U |
| RAM | 16 GB installed (~13.8 GiB usable) |
| VM size | 2 vCPU and ~6 GB RAM per node (node 1 was raised to 8 GB temporarily during troubleshooting) |
| Lab folder | `D:\Oracle-RAC-Lab` (sub-folders `rac-node1`, `rac-node2`, `Shared-Storage`, `Installation-Files`, `Backups`) |

> ⚠️ **Memory is the biggest problem on a 16 GB laptop.** Oracle's reference guide uses 8 GB per node, which does not fit. The lab had stalls when the host ran low on memory. Close browsers and other heavy apps before starting both nodes, and watch Task Manager. Running 6 GB per node is a lab compromise, not an Oracle recommendation.

### Software (✅ RECORDED file names)

Put these in `Installation-Files`:

| File | Size |
|---|---|
| `OracleLinux-R8-U10-x86_64-dvd.iso` | ~13.5 GB |
| `LINUX.X64_193000_grid_home.zip` | ~2.7 GB |
| `LINUX.X64_193000_db_home.zip` | ~2.9 GB |

> The folder also contains `oracleasmlib` / `oracleasm-support` RPMs, but **this lab did not use ASMLib or ASM Filter Driver**. It used persistent `/dev/disk/by-id` paths (see [Section 7](#7-storage-plan)).

**Never commit these files to Git.** The `.gitignore` in this repository blocks `*.zip`, `*.iso` and `*.rpm`.

---

## 6. Network plan

### Addresses (✅ RECORDED)

| Purpose | rac-node1 | rac-node2 |
|---|---|---|
| Full name (FQDN) | `rac-node1.racdomain.com` | `rac-node2.racdomain.com` |
| Public interface / IP | `enp0s3` / `10.10.20.111/24` | `enp0s3` / `10.10.20.112/24` |
| Private interface / IP | `enp0s8` / `192.168.56.101/24` | `enp0s8` / `192.168.56.102/24` |
| Public VIP | `10.10.20.113` (`rac-node1-vip`) | `10.10.20.114` (`rac-node2-vip`) |

| Item | Value |
|---|---|
| VirtualBox NAT Network (public) | `RAC-PUBLIC`, `10.10.20.0/24`, gateway `10.10.20.1`, **DHCP off** |
| VirtualBox host-only network (private) | `192.168.56.0/24`, host `192.168.56.1`, **DHCP off** |
| SCAN name | `rac-scan.racdomain.com` |
| SCAN IPs | `10.10.20.115`, `10.10.20.116`, `10.10.20.117` |
| Listener port | TCP `1521` |
| DNS server | On rac-node1 (`10.10.20.111`) |

> ⚠️ **Lab compromise:** DNS runs on node 1, so the cluster depends on one of its own nodes for name resolution. A real design uses a separate DNS server.

### `/etc/hosts` on both nodes (✅ RECORDED entries)

```text
10.10.20.111   rac-node1.racdomain.com       rac-node1
10.10.20.112   rac-node2.racdomain.com       rac-node2
192.168.56.101 rac-node1-priv.racdomain.com  rac-node1-priv
192.168.56.102 rac-node2-priv.racdomain.com  rac-node2-priv
10.10.20.113   rac-node1-vip.racdomain.com   rac-node1-vip
10.10.20.114   rac-node2-vip.racdomain.com   rac-node2-vip
```

**Do not put the SCAN in `/etc/hosts`.** SCAN must be three DNS A records for one name. A single hosts-file line is not a substitute.

### DNS for SCAN (🔧 RECONSTRUCTED, template)

The lab ran DNS on node 1, but the exact DNS software and zone files were not preserved. The template below uses BIND (`named`), the usual choice in RAC guides. Compare it with your own setup.

```bash
# [node1 as root]
dnf install -y bind bind-utils
```

Add to `/etc/named.conf` (inside `options { }`, set `listen-on port 53 { 127.0.0.1; 10.10.20.111; };` and `allow-query { localhost; 10.10.20.0/24; };`), then add the zone:

```text
zone "racdomain.com" IN {
    type master;
    file "racdomain.com.zone";
};
```

`/var/named/racdomain.com.zone`:

```text
$TTL 86400
@   IN SOA rac-node1.racdomain.com. root.racdomain.com. ( 2026120101 3600 1800 604800 86400 )
@   IN NS  rac-node1.racdomain.com.
rac-node1       IN A 10.10.20.111
rac-node2       IN A 10.10.20.112
rac-node1-vip   IN A 10.10.20.113
rac-node2-vip   IN A 10.10.20.114
rac-scan        IN A 10.10.20.115
rac-scan        IN A 10.10.20.116
rac-scan        IN A 10.10.20.117
```

```bash
# [node1 as root]
chown root:named /var/named/racdomain.com.zone
named-checkconf && named-checkzone racdomain.com /var/named/racdomain.com.zone
systemctl enable --now named
```

Point **both** nodes' public connection at this DNS server and set the search domain:

```bash
# [both nodes as root]
nmcli connection modify enp0s3 ipv4.dns 10.10.20.111 ipv4.dns-search racdomain.com
nmcli connection up enp0s3
```

### Check the network (✅ RECORDED commands)

```bash
# [both nodes]
hostname -f
ip -br addr
getent hosts rac-node1
getent hosts rac-node2
getent hosts rac-node1-vip
getent hosts rac-node2-vip
getent ahostsv4 rac-scan.racdomain.com     # must list ALL THREE SCAN IPs
ping -c 3 -I enp0s8 rac-node1-priv          # from node2: replies from 192.168.56.101, 0% loss
```

> The lab saw a **SCAN resolution/reachability warning** in the installer's checks. Make sure all three SCAN IPs resolve from **both** nodes before installing.

---

## 7. Storage plan

Each VM has its own OS disk plus a 40 GB disk for `/u01`. Three more disks are **shared**: attached to both VMs at the same time.

### Shared ASM disks (✅ RECORDED)

| Use | Size | VirtualBox disk ID | Path used by ASM |
|---|---:|---|---|
| CRS (OCR / voting) | 5 GB | `VBa352a8fb-2000ab31` | `/dev/disk/by-id/ata-VBOX_HARDDISK_VBa352a8fb-2000ab31-part1` |
| DATA | 20 GB | `VBc7dde7aa-6db58bb6` | `/dev/disk/by-id/ata-VBOX_HARDDISK_VBc7dde7aa-6db58bb6-part1` |
| FRA | 15 GB | `VB94c6eacb-53430878` | `/dev/disk/by-id/ata-VBOX_HARDDISK_VB94c6eacb-53430878-part1` |

A fourth shared 20 GB disk (`VBc2681731-9f8dcca2`) already had an XFS filesystem on it and was **deliberately left untouched**. Guessing by device name (`/dev/sdb`, `/dev/sde`…) would have picked this wrong disk.

> ### ⚠️ Why `/dev/disk/by-id` and never `/dev/sdX`
> Linux names disks `sda`, `sdb`, `sdc`… in the order it finds them. That order **can differ between the two nodes and can change after a reboot**. `/dev/disk/by-id/...` contains the disk's serial number, so it always points at the same disk. **Your disk IDs will be different from the ones above.** Find yours with `lsblk -d -o NAME,SIZE,SERIAL` on both nodes.

### `/u01` software filesystem (✅ RECORDED)

| Item | Value |
|---|---|
| Physical volume | `/dev/sdd1` (as named on that node; **confirm by size and serial on yours**) |
| Volume group / logical volume | `db` / `u01` → `/dev/mapper/db-u01` |
| Filesystem / mount / size | XFS on `/u01`, 40 GB |

---

## 8. Step 1 – Create the virtual machines

The lab's VMs were built by hand in VirtualBox. The exact creation commands were not preserved, so this step is 🔧 **RECONSTRUCTED** using the ✅ recorded names, networks and sizes. Doing it in the VirtualBox GUI is equally fine.

### 8.1 Create the networks

```powershell
# [Windows PowerShell]
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $vbm natnetwork add --netname RAC-PUBLIC --network "10.10.20.0/24" --enable --dhcp off
& $vbm list hostonlyifs   # note the adapter that has 192.168.56.1, e.g. "VirtualBox Host-Only Ethernet Adapter"
```

If no host-only adapter has `192.168.56.1`, create one in **VirtualBox → File → Tools → Network Manager → Host-only Networks** with IP `192.168.56.1/24` and DHCP **off**.

### 8.2 Create rac-node1

In the VirtualBox GUI: **New** → Name `rac-node1`, Folder `D:\Oracle-RAC-Lab`, ISO `OracleLinux-R8-U10-x86_64-dvd.iso`, Type *Linux*, Version *Oracle Linux 8 (64-bit)*, **6144 MB RAM**, **2 CPUs**, a 50 GB OS disk.

Then **Settings**:
- **Network → Adapter 1:** *NAT Network*, name `RAC-PUBLIC` (this becomes `enp0s3`).
- **Network → Adapter 2:** *Host-only Adapter*, the `192.168.56.1` adapter (this becomes `enp0s8`).
- **Storage:** add a second, 40 GB disk for `/u01`.

### 8.3 Install Oracle Linux 8.10 on node 1

Boot from the ISO and choose:
- **Software selection:** *Server* (or *Server with GUI* if you want a desktop).
- **Network & Host name:** host name `rac-node1.racdomain.com`.
  - `enp0s3`: manual IPv4 `10.10.20.111/24`, gateway `10.10.20.1`.
  - `enp0s8`: manual IPv4 `192.168.56.101/24`, no gateway.
  - Turn both connections on.
- **Root password:** set a strong one.
- **Time & Date:** your time zone, network time on.

### 8.4 Create the shared disks (fixed size, shareable)

> ⚠️ **Shared disks must be fixed-size ("pre-allocated") to be shareable.** Create them while both VMs are **powered off**.

```powershell
# [Windows PowerShell]  -- creates new, empty disk files
$vbm = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
$dir = "D:\Oracle-RAC-Lab\Shared-Storage"
& $vbm createmedium disk --filename "$dir\asm_crs.vdi"  --size 5120  --format VDI --variant Fixed
& $vbm createmedium disk --filename "$dir\asm_data.vdi" --size 20480 --format VDI --variant Fixed
& $vbm createmedium disk --filename "$dir\asm_fra.vdi"  --size 15360 --format VDI --variant Fixed
foreach ($d in "asm_crs","asm_data","asm_fra") { & $vbm modifymedium disk "$dir\$d.vdi" --type shareable }
```

Attach them to **rac-node1** now. In the GUI, use **Settings → Storage → SATA → Add hard disk → choose existing**, or:

```powershell
# [Windows PowerShell]   check your controller name first: & $vbm showvminfo rac-node1 | Select-String "Storage Controller Name"
& $vbm storageattach rac-node1 --storagectl "SATA" --port 2 --device 0 --type hdd --medium "$dir\asm_crs.vdi"  --mtype shareable
& $vbm storageattach rac-node1 --storagectl "SATA" --port 3 --device 0 --type hdd --medium "$dir\asm_data.vdi" --mtype shareable
& $vbm storageattach rac-node1 --storagectl "SATA" --port 4 --device 0 --type hdd --medium "$dir\asm_fra.vdi"  --mtype shareable
```

### 8.5 Create rac-node2

Either repeat 8.2–8.3 with node 2's values (`rac-node2.racdomain.com`, `10.10.20.112`, `192.168.56.102`), or clone node 1 **after Step 2** and then change the host name and IPs. Then attach the **same three** shared `.vdi` files to rac-node2 with the same `storageattach` commands (`rac-node2` instead of `rac-node1`).

### 8.6 Take a snapshot

✅ The lab took a snapshot named `Before-Grid-19c-Experimental` before installing Grid, and later `Before-RAC-Restart-Test`. Take one on each VM now:

```powershell
# [Windows PowerShell]  (VMs powered off)
& $vbm snapshot rac-node1 take "Before-Grid-19c-Experimental"
& $vbm snapshot rac-node2 take "Before-Grid-19c-Experimental"
```

---

## 9. Step 2 – Prepare Oracle Linux on both nodes

✅ **RECORDED settings:** Oracle Linux 8.10, UEK kernel `5.15.0-327.226.5.el8uek.x86_64`, `oracle-database-preinstall-19c`, SELinux **permissive**, `firewalld` and `tuned` **stopped and disabled**, `chronyd` for time sync. The exact commands were not preserved, so the commands below are 🔧 **RECONSTRUCTED**.

### 9.1 Packages and preinstall RPM

```bash
# [both nodes as root]
dnf install -y oracle-database-preinstall-19c   # creates the oracle user, oinstall/dba groups, kernel params, limits
dnf install -y chrony unzip bind-utils net-tools
```

### 9.2 Security settings (lab compromise)

```bash
# [both nodes as root]
sed -i 's/^SELINUX=.*/SELINUX=permissive/' /etc/selinux/config
setenforce 0
systemctl disable --now firewalld
systemctl disable --now tuned
systemctl enable --now chronyd
chronyc sources        # at least one source should show ^* (in use)
```

> 💡 **BEST PRACTICE:** a real system keeps SELinux enforcing and the firewall on, with the right ports opened. Turning them off only removes variables while learning.

### 9.3 Users and groups

✅ RECORDED IDs: `oinstall` = GID 54321, `oracle` = UID 54321, `grid` = UID 54331. Groups used: `oinstall`, `dba`, `oper`, `backupdba`, `dgdba`, `kmdba`, `racdba`, `asmdba`, `asmoper`, `asmadmin`.

🔧 RECONSTRUCTED. The preinstall RPM already creates `oracle`, `oinstall`, `dba`, `oper`, `backupdba`, `dgdba`, `kmdba` and `racdba`. Check first, then add only what is missing. The GIDs for the `asm*` groups were not recorded; the values below are common defaults.

```bash
# [both nodes as root]
id oracle; getent group oinstall dba racdba
groupadd -g 54327 asmdba
groupadd -g 54328 asmoper
groupadd -g 54329 asmadmin
useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid
usermod -a -G asmdba,racdba oracle
passwd grid        # choose a strong password
passwd oracle
id grid; id oracle # IDs and groups MUST be identical on both nodes
```

### 9.4 The `/u01` filesystem

> ⚠️ **DESTRUCTIVE:** the commands below erase the target disk. First run `lsblk -o NAME,SIZE,SERIAL,FSTYPE,MOUNTPOINT` and make sure the disk you choose is the **empty 40 GB local disk**, not a shared ASM disk. The lab's PV was `/dev/sdd1`. Yours may be a different letter.

🔧 RECONSTRUCTED commands, ✅ RECORDED names:

```bash
# [each node as root]  -- replace /dev/sdX with YOUR empty 40 GB local disk
lsblk -o NAME,SIZE,SERIAL,FSTYPE,MOUNTPOINT
parted -s /dev/sdX mklabel gpt mkpart primary 1MiB 100%
pvcreate /dev/sdX1
vgcreate db /dev/sdX1
lvcreate -l 100%FREE -n u01 db
mkfs.xfs /dev/mapper/db-u01
mkdir -p /u01
echo '/dev/mapper/db-u01  /u01  xfs  defaults  0 0' >> /etc/fstab
mount /u01 && df -h /u01
```

### 9.5 Oracle directories (✅ RECORDED paths)

```bash
# [both nodes as root]
mkdir -p /u01/19c/grid/grid_home /u01/19c/grid/grid_base
mkdir -p /u01/19c/oracle/ora_base/db_home
mkdir -p /u01/app/oraInventory
chown -R grid:oinstall  /u01/19c/grid /u01/app/oraInventory
chown -R oracle:oinstall /u01/19c/oracle
chmod -R 775 /u01
```

| Variable | grid user | oracle user |
|---|---|---|
| `ORACLE_BASE` | `/u01/19c/grid/grid_base` | `/u01/19c/oracle/ora_base` |
| `ORACLE_HOME` | `/u01/19c/grid/grid_home` | `/u01/19c/oracle/ora_base/db_home` |
| `ORACLE_SID` node 1 / node 2 | `+ASM1` / `+ASM2` | `PROD1` / `PROD2` |

🔧 Add to `~grid/.bash_profile` (and the equivalent for `oracle`, which the lab kept in `~oracle/.db19_env`). Set the SID **for the node you are on**:

```bash
export ORACLE_BASE=/u01/19c/grid/grid_base
export ORACLE_HOME=/u01/19c/grid/grid_home
export ORACLE_SID=+ASM1            # +ASM2 on rac-node2
export PATH=$ORACLE_HOME/bin:$PATH
```

> A hard-coded SID from the wrong node causes confusing errors. If you copy a profile from another guide that tests for `rac1`/`rac2`, change it to `rac-node1`/`rac-node2`.

### 9.6 Partition the shared disks (node 1 only)

> ⚠️ **DESTRUCTIVE: run on node 1 only, once.** Confirm each target by **serial ID** on both nodes. Leave any disk that already has a filesystem (like the lab's `VBc2681731-9f8dcca2`) alone.

```bash
# [both nodes] -- compare: the same serials must appear on both nodes
lsblk -d -o NAME,SIZE,SERIAL
ls -l /dev/disk/by-id/ | grep VBOX_HARDDISK
```

🔧 RECONSTRUCTED. Use **your** IDs:

```bash
# [node1 as root]
for id in VBa352a8fb-2000ab31 VBc7dde7aa-6db58bb6 VB94c6eacb-53430878; do
  d=/dev/disk/by-id/ata-VBOX_HARDDISK_$id
  blkid "$d" && { echo "STOP: $d already has a signature"; continue; }
  parted -s "$d" mklabel gpt mkpart primary 1MiB 100%
done
```

```bash
# [node2 as root]
partprobe; ls -l /dev/disk/by-id/ | grep -- -part1
```

### 9.7 Give the ASM partitions to `grid:asmadmin`

✅ RECORDED end state: the three `-part1` devices were owned by `grid:asmadmin` on both nodes. 🔧 RECONSTRUCTED udev rule that keeps this across reboots (replace the serials with yours):

```bash
# [both nodes as root]
cat > /etc/udev/rules.d/99-oracle-asm.rules <<'EOF'
KERNEL=="sd*1", ENV{ID_SERIAL}=="VBOX_HARDDISK_VBa352a8fb-2000ab31", OWNER="grid", GROUP="asmadmin", MODE="0660"
KERNEL=="sd*1", ENV{ID_SERIAL}=="VBOX_HARDDISK_VBc7dde7aa-6db58bb6", OWNER="grid", GROUP="asmadmin", MODE="0660"
KERNEL=="sd*1", ENV{ID_SERIAL}=="VBOX_HARDDISK_VB94c6eacb-53430878", OWNER="grid", GROUP="asmadmin", MODE="0660"
EOF
udevadm control --reload-rules && udevadm trigger
ls -lL /dev/disk/by-id/ata-VBOX_HARDDISK_VBa352a8fb-2000ab31-part1   # ✅ RECORDED check
ls -lL /dev/disk/by-id/ata-VBOX_HARDDISK_VBc7dde7aa-6db58bb6-part1
ls -lL /dev/disk/by-id/ata-VBOX_HARDDISK_VB94c6eacb-53430878-part1
```

**Expected:** `brw-rw---- 1 grid asmadmin ...` on **both** nodes.

### 9.8 Passwordless SSH for `grid` and `oracle`

The installers copy software from node 1 to node 2 over SSH, so each user must be able to SSH between the nodes (including to itself) **without a password**. 🔧 RECONSTRUCTED:

```bash
# [each node, as grid, then repeat as oracle]
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
for h in rac-node1 rac-node2; do ssh-copy-id "$h"; done
```

✅ RECORDED check. All four names must work from both nodes, as the `oracle` user, with no prompt:

```bash
# [both nodes as root]
for h in rac-node1 rac-node2 rac-node1.racdomain.com rac-node2.racdomain.com; do
  sudo -iu oracle ssh -o BatchMode=yes "$h" hostname
done
```

Repeat with `sudo -iu grid`. Answer `yes` to any first-time host-key prompt before running the check.

> Never publish or copy someone else's private key.

---

## 10. Step 3 – Install Grid Infrastructure (the cluster)

### 10.1 Unzip the Grid software (node 1 only)

🔧 RECONSTRUCTED command, ✅ RECORDED target path. Copy the ZIP into the VM first (shared folder or `scp`).

```bash
# [node1 as grid]
cd /u01/19c/grid/grid_home
unzip -q /path/to/LINUX.X64_193000_grid_home.zip
```

Install the `cvuqdisk` helper RPM on **both** nodes (🔧 RECONSTRUCTED):

```bash
# [node1 as root]
CVUQDISK_GRP=oinstall rpm -ivh /u01/19c/grid/grid_home/cv/rpm/cvuqdisk-*.rpm
scp /u01/19c/grid/grid_home/cv/rpm/cvuqdisk-*.rpm rac-node2:/tmp/
# [node2 as root]
CVUQDISK_GRP=oinstall rpm -ivh /tmp/cvuqdisk-*.rpm
```

### 10.2 The response file

✅ RECORDED: the lab used `/home/grid/gridsetup_rac19c.rsp`. It contained passwords, so **it is not published**. Below is a sanitized, 🔧 RECONSTRUCTED example filled in with ✅ recorded values. Save it as `/home/grid/gridsetup_rac19c.rsp`, owned by `grid`, mode `600`.

```ini
oracle.install.responseFileVersion=/oracle/install/rspfmt_crsinstall_response_schema_v19.0.0
INVENTORY_LOCATION=/u01/app/oraInventory
oracle.install.option=CRS_CONFIG
ORACLE_BASE=/u01/19c/grid/grid_base
oracle.install.asm.OSDBA=asmdba
oracle.install.asm.OSOPER=asmoper
oracle.install.asm.OSASM=asmadmin
oracle.install.crs.config.scanType=LOCAL_SCAN
oracle.install.crs.config.gpnp.scanName=rac-scan.racdomain.com
oracle.install.crs.config.gpnp.scanPort=1521
oracle.install.crs.config.ClusterConfiguration=STANDALONE
oracle.install.crs.config.configureAsExtendedCluster=false
oracle.install.crs.config.clusterName=rac-cluster
oracle.install.crs.config.gpnp.configureGNS=false
oracle.install.crs.config.autoConfigureClusterNodeVIP=false
oracle.install.crs.config.clusterNodes=rac-node1.racdomain.com:rac-node1-vip.racdomain.com:HUB,rac-node2.racdomain.com:rac-node2-vip.racdomain.com:HUB
# 1 = public, 5 = ASM + private. ✅ RECORDED: enp0s8 was changed to type 5 after an ASM subnet validation error
oracle.install.crs.config.networkInterfaceList=enp0s3:10.10.20.0:1,enp0s8:192.168.56.0:5
oracle.install.crs.configureGIMR=false
oracle.install.asm.configureGIMRDataDG=false
oracle.install.crs.config.storageOption=FLEX_ASM_STORAGE
oracle.install.crs.config.useIPMI=false
oracle.install.asm.storageOption=ASM
oracle.install.asm.SYSASMPassword=<ENTER_SECURELY_DO_NOT_COMMIT>
oracle.install.asm.monitorPassword=<ENTER_SECURELY_DO_NOT_COMMIT>
oracle.install.asm.diskGroup.name=CRS
# Confirmed 2026-12-21 from the CRS disk's ASM header: EXTERNAL (one disk, no mirroring).
oracle.install.asm.diskGroup.redundancy=EXTERNAL
oracle.install.asm.diskGroup.AUSize=4
oracle.install.asm.diskGroup.disks=/dev/disk/by-id/ata-VBOX_HARDDISK_VBa352a8fb-2000ab31-part1
oracle.install.asm.diskGroup.diskDiscoveryString=/dev/disk/by-id/ata-VBOX_HARDDISK_VBa352a8fb-2000ab31-part1
oracle.install.asm.configureAFD=false
oracle.install.crs.configureRHPS=false
oracle.install.crs.config.ignoreDownNodes=false
oracle.install.config.managementOption=NONE
oracle.install.crs.rootconfig.executeRootScript=false
```

> 💡 After the install, remove the two password lines from the file or delete the file entirely.

### 10.3 Run the Grid installer (node 1)

✅ RECORDED that `CV_ASSUME_DISTID=OL7` was used and that prerequisite failures were ignored. 🔧 RECONSTRUCTED exact command:

```bash
# [node1]
sudo -iu grid env CV_ASSUME_DISTID=OL7 \
  /u01/19c/grid/grid_home/gridSetup.sh -silent -ignorePrereqFailure \
  -responseFile /home/grid/gridsetup_rac19c.rsp
```

The installer copies the Grid home to node 2, then prints the root scripts to run. **Read every warning it prints.** Ignoring prerequisites is a lab workaround, not a fix.

### 10.4 Run the root scripts: the order matters

✅ **RECORDED: the most important lesson of this build.**

1. Keep **both** nodes powered on and reachable.
2. Run the scripts on **node 1 first**:
   ```bash
   # [node1 as root]
   /u01/app/oraInventory/orainstRoot.sh
   /u01/19c/grid/grid_home/root.sh
   ```
3. **Wait** until node 1's `root.sh` is completely finished. A returned prompt is not proof. Check the log:
   ```bash
   # [node1 as root]   ✅ RECORDED
   tail -25 $(ls -t /u01/19c/grid/grid_home/install/root_*.log | head -1)
   tail -f  $(ls -t /u01/19c/grid/grid_home/install/root_*.log | head -1)   # follow live; Ctrl+C stops watching only
   ```
4. Confirm the first-node checkpoint is `SUCCESS`:
   ```bash
   # [node1]   ✅ RECORDED
   sudo -iu grid /u01/19c/grid/grid_home/bin/cluutil -ckpt -global -oraclebase /u01/19c/grid/grid_base -chkckpt -name ROOTCRS_FIRSTNODE -status
   ```
5. **Only then** run the same two scripts on node 2:
   ```bash
   # [node2 as root]
   /u01/app/oraInventory/orainstRoot.sh
   /u01/19c/grid/grid_home/root.sh
   ```

✅ **RECORDED result:** node 2's `root.sh` completed all 19 steps and ended with:

```text
CLSRSC-325: Configure Oracle Grid Infrastructure for a Cluster ... succeeded
```

If node 2 is started too early you get `CLSRSC-504: The root script cannot proceed on this node rac-node2 until the current first-node operations have finished on the first node rac-node1.` (✅ RECORDED). Wait for node 1 and retry.

> ⚠️ Never interrupt `root.sh`, reboot a node, or start the other node's `root.sh` while it is running.

Finish the configuration tools (🔧 RECONSTRUCTED):

```bash
# [node1]
sudo -iu grid /u01/19c/grid/grid_home/gridSetup.sh -silent -executeConfigTools \
  -responseFile /home/grid/gridsetup_rac19c.rsp
```

### 10.5 Check the cluster (✅ RECORDED)

```bash
# [either node as root]
/u01/19c/grid/grid_home/bin/crsctl check cluster -all
/u01/19c/grid/grid_home/bin/crsctl stat res -t
```

**Expected** (✅ RECORDED): CRS, CSS and EVM **online** on both `rac-node1` and `rac-node2`. The resource table shows both ASM instances, the `CRS` disk group, listeners, SCAN listeners, VIPs, CVU and QoS online. Flex ASM rows for an unused third ASM instance can show `OFFLINE` in a two-node lab. That is normal.

---

## 11. Step 4 – Create the DATA and FRA disk groups

### 11.1 Let ASM see the other two disks (✅ RECORDED)

At first ASM only "discovered" the CRS disk. Add all three paths to the discovery string:

```bash
# [node1]
sudo -iu grid /u01/19c/grid/grid_home/bin/asmcmd dsset '/dev/disk/by-id/ata-VBOX_HARDDISK_VBa352a8fb-2000ab31-part1,/dev/disk/by-id/ata-VBOX_HARDDISK_VB94c6eacb-53430878-part1,/dev/disk/by-id/ata-VBOX_HARDDISK_VBc7dde7aa-6db58bb6-part1'
sudo -iu grid /u01/19c/grid/grid_home/bin/asmcmd dsget
sudo -iu grid /u01/19c/grid/grid_home/bin/asmcmd lsdsk --candidate -k
```

**Expected:** the DATA and FRA partitions are listed as **candidates** (free to use).

> `asmcmd afd_lsdsk` returns `ASMCMD-9520: AFD is not 'Loaded'` (✅ RECORDED). That is **not an error here**: this lab does not use ASM Filter Driver.

### 11.2 Create the disk groups (✅ RECORDED commands)

> ⚠️ **DESTRUCTIVE:** creating a disk group overwrites the disk. Only continue if the previous step listed exactly these two partitions as candidates on the right serial IDs.

```bash
# [node1]
sudo -iu grid /u01/19c/grid/grid_home/bin/asmca -silent -createDiskGroup -diskGroupName DATA -diskList /dev/disk/by-id/ata-VBOX_HARDDISK_VBc7dde7aa-6db58bb6-part1 -redundancy EXTERNAL -au_size 4

sudo -iu grid /u01/19c/grid/grid_home/bin/asmca -silent -createDiskGroup -diskGroupName FRA -diskList /dev/disk/by-id/ata-VBOX_HARDDISK_VB94c6eacb-53430878-part1 -redundancy EXTERNAL -au_size 4
```

```bash
# [BOTH nodes]
sudo -iu grid /u01/19c/grid/grid_home/bin/asmcmd lsdg
```

**Expected** (✅ RECORDED): `CRS`, `DATA` and `FRA` all `MOUNTED` on both nodes, about 5,116 MB, 20,476 MB and 15,356 MB.

> **EXTERNAL redundancy = no mirroring.** ASM keeps one copy of each block. If a virtual disk file is lost, its data is lost. Fine for a lab, not for production.

---

## 12. Step 5 – Install the Database software

### 12.1 Before you start (✅ RECORDED checklist)

- `oracle` is in the groups `oinstall`, `dba`, `oper`, `backupdba`, `dgdba`, `kmdba`, `racdba`, `asmdba`.
- Passwordless SSH works for `oracle` in both directions ([9.8](#98-passwordless-ssh-for-grid-and-oracle)).
- **The Database home on node 2 is empty.** The installer copies it there. Leftover files cause `INS-35100`.
- The central inventory has no stale Database home from an earlier attempt. A stale `OraDB19Home1` caused `INS-35955`.

### 12.2 Unzip on node 1 only (🔧 RECONSTRUCTED)

```bash
# [node1 as oracle]
cd /u01/19c/oracle/ora_base/db_home
unzip -q /path/to/LINUX.X64_193000_db_home.zip
```

### 12.3 Silent software-only install (✅ RECORDED, the exact successful command)

```bash
# [node1]
sudo -iu oracle env CV_ASSUME_DISTID=OL7 \
/u01/19c/oracle/ora_base/db_home/runInstaller \
-silent -waitforcompletion -ignorePrereqFailure \
oracle.install.option=INSTALL_DB_SWONLY \
UNIX_GROUP_NAME=oinstall \
INVENTORY_LOCATION=/u01/app/oraInventory \
ORACLE_HOME=/u01/19c/oracle/ora_base/db_home \
ORACLE_BASE=/u01/19c/oracle/ora_base \
oracle.install.db.InstallEdition=EE \
oracle.install.db.OSDBA_GROUP=dba \
oracle.install.db.OSOPER_GROUP=oper \
oracle.install.db.OSBACKUPDBA_GROUP=backupdba \
oracle.install.db.OSDGDBA_GROUP=dgdba \
oracle.install.db.OSKMDBA_GROUP=kmdba \
oracle.install.db.OSRACDBA_GROUP=racdba \
oracle.install.db.CLUSTER_NODES=rac-node1,rac-node2 \
DECLINE_SECURITY_UPDATES=true
```

**Expected** (✅ RECORDED): `Successfully Setup Software with warning(s).` The warnings come from the ignored prerequisite checks.

### 12.4 Root script: node 1, then node 2 (✅ RECORDED)

```bash
# [node1 as root], then [node2 as root]
/u01/19c/oracle/ora_base/db_home/root.sh                 # accept /usr/local/bin if asked
tail -15 $(ls -t /u01/19c/oracle/ora_base/db_home/install/root_*.log | head -1)
```

**Expected** end of log: `Finished running generic part of root script.` then `Now product-specific root actions will be performed.`

### 12.5 Fix the `oracle` binary group on node 2 (✅ RECORDED)

After the copy, node 2's `oracle` binary had group `oinstall` instead of `asmadmin`, which stops the database from using ASM. Fix it with Grid's helper:

```bash
# [node2]
sudo -iu grid /u01/19c/grid/grid_home/bin/setasmgidwrap o=/u01/19c/oracle/ora_base/db_home/bin/oracle
# [BOTH nodes]
ls -l /u01/19c/oracle/ora_base/db_home/bin/oracle
```

**Expected** (✅ RECORDED): owner/group `oracle asmadmin`, size `441155752` bytes, **on both nodes**.

---

## 13. Step 6 – Create the RAC database

✅ RECORDED settings: global name `prod`, SID prefix `PROD`, RAC on `rac-node1,rac-node2`, **non-CDB**, `AL32UTF8`, data in `+DATA`, recovery area `+FRA` (10,000 MB), 2,048 MB memory, no Enterprise Manager.

✅ RECORDED, the exact successful command:

```bash
# [node1]
sudo -iu oracle env CV_ASSUME_DISTID=OL7 \
/u01/19c/oracle/ora_base/db_home/bin/dbca \
-silent -createDatabase -ignorePreReqs \
-templateName General_Purpose.dbc \
-gdbName prod \
-sid PROD \
-databaseConfigType RAC \
-nodelist rac-node1,rac-node2 \
-createAsContainerDatabase false \
-characterSet AL32UTF8 \
-storageType ASM \
-datafileDestination +DATA \
-recoveryAreaDestination +FRA \
-recoveryAreaSize 10000 \
-totalMemory 2048 \
-emConfiguration NONE
```

DBCA **asks** for the SYS and SYSTEM passwords. Type strong ones. **Never put passwords on the command line, in scripts, in screenshots or in Git.** (The lab's first, weak choices triggered `DBT-06208` warnings.)

**Expected** (✅ RECORDED):

```text
100% complete
Database creation complete.
Global Database Name:prod
System Identifier(SID) Prefix:PROD
```

### Enable Clusterware autostart (✅ RECORDED)

```bash
# [each node as root]
/u01/19c/grid/grid_home/bin/crsctl enable crs     # ✅ "CRS-4622: Oracle High Availability Services autostart is enabled."
/u01/19c/grid/grid_home/bin/crsctl config crs
```

---

## 14. Step 7 – Verify everything

### Clusterware, ASM and database (✅ RECORDED commands)

```bash
# [node1 as root]
/u01/19c/grid/grid_home/bin/crsctl check cluster -all
/u01/19c/grid/grid_home/bin/crsctl stat res -t
sudo -iu grid   /u01/19c/grid/grid_home/bin/srvctl status asm -detail
sudo -iu grid   /u01/19c/grid/grid_home/bin/asmcmd lsdg
sudo -iu oracle /u01/19c/oracle/ora_base/db_home/bin/srvctl status database -d prod -v
sudo -iu oracle /u01/19c/oracle/ora_base/db_home/bin/srvctl config database -d prod
```

✅ **RECORDED successful output:**

```text
Instance PROD1 is running on node rac-node1. Instance status: Open.
Instance PROD2 is running on node rac-node2. Instance status: Open.
```

### SQL checks (✅ RECORDED)

```bash
# [node1]
sudo -iu oracle
source ~/.db19_env        # sets ORACLE_HOME / ORACLE_SID=PROD1
sqlplus / as sysdba
```

```sql
SET LINES 200
COL INSTANCE_NAME FORMAT A15
COL HOST_NAME FORMAT A30

SELECT INST_ID, INSTANCE_NAME, HOST_NAME, STATUS FROM GV$INSTANCE ORDER BY INST_ID;
SELECT NAME, OPEN_MODE, DATABASE_ROLE FROM V$DATABASE;
SELECT COMP_NAME, VERSION, STATUS FROM DBA_REGISTRY ORDER BY COMP_NAME;
SELECT COUNT(*) AS INVALID_OBJECTS FROM DBA_OBJECTS WHERE STATUS = 'INVALID';
```

✅ **RECORDED results:**
- `PROD1` open on `rac-node1`, `PROD2` open on `rac-node2`.
- `PROD` in `READ WRITE`, role `PRIMARY`.
- 15 registry components `VALID` (version 19.0.0.0.0, the 19.3 base).
- `INVALID_OBJECTS = 0`.

### Restart test

✅ **RECORDED: node 2 restart test passed.**
1. Both instances were open.
2. Clusterware was stopped on node 2 (`crsctl stop cluster`) and node 2 was rebooted.
3. OHAS, CSSD, voting files and CRSD came back during boot.
4. CRS/CSS/EVM were online on both nodes, ASM ran on both, and `PROD1` and `PROD2` were both open again.

One `crsctl check crs` right after boot returned a temporary communication error while services were still starting. Wait a few minutes and check again before treating it as a fault.

**Node 1 independent restart test: not yet done** (see [Limitations](#16-limitations)).

### Clean shutdown and start-up (💡 BEST PRACTICE)

```bash
# Shut down: [node2 as root], then [node1 as root]
/u01/19c/grid/grid_home/bin/crsctl stop crs
shutdown -h now
# Start: power on node1 (it hosts DNS) first, then node2, then wait 5–10 minutes and verify
```

---

## 15. Troubleshooting: real errors from this build

All of these were met during this build (✅ RECORDED).

| Symptom | What it meant | Safe next step |
|---|---|---|
| `CLSRSC-504` on node 2 | Node 1's first-node `root.sh` was not finished | Wait; check `ROOTCRS_FIRSTNODE` is `SUCCESS`; then rerun node 2 |
| `ROOTCRS_FIRSTNODE` shows `FAIL` or `START` | First-node setup incomplete or still running | Read the newest `root_*.log`; don't rerun scripts blindly |
| Grid installer stalls copying to node 2 | Node 2 reachability, SSH or home contents | Check SSH as `grid`, the node 2 Grid home and the installer logs |
| `INS-35100` | Remote Database home already contains files | Check the exact node and path, then move the folder aside |
| `INS-35955` | A stale `OraDB19Home1` entry in the central inventory | Inspect `inventory.xml`; **don't** hand-edit it or detach the Grid home |
| `ASMCMD-9520: AFD is not 'Loaded'` | ASM Filter Driver not used | Expected here: the lab uses `/dev/disk/by-id` paths |
| Disk group missing on node 2 | Discovery string, permissions or disk IDs differ | Compare `ls -lL /dev/disk/by-id/...` and `asmcmd lsdg` on both nodes |
| DBCA `INS-06006` | `oracle` passwordless SSH incomplete | Test all 4 host-name variants from both nodes |
| `oracle` binary group differs on node 2 | Copied as `oinstall`, should be `asmadmin` | `setasmgidwrap`, then verify on both nodes |
| SCAN / CVU name-resolution warning | SCAN not resolvable or reachable everywhere | `getent ahostsv4 rac-scan.racdomain.com` on both nodes must show 3 IPs |
| `crsctl check crs` fails right after reboot | Clusterware still starting | Wait, check `ohasd`/`ocssd`/`crsd` logs, then recheck |
| Host freezes or stalls | Windows out of memory | Close apps; keep ~6 GB per VM; watch Task Manager |

An earlier attempt (2026-12-09) rolled back while copying the Grid home to node 2. It was investigated through `files.lst`, the `scp` wrapper and the installer logs. That attempt was abandoned. **The build described here is the later, successful one.**

**Log locations**

```text
/u01/19c/grid/grid_home/install/                       root.sh logs
/u01/19c/grid/grid_base/crsdata/<node>/crsconfig/      Clusterware configuration logs
/u01/app/oraInventory/logs/                            installer logs
/u01/19c/oracle/ora_base/cfgtoollogs/dbca/prod/        DBCA logs
```

---

## 16. Limitations

| Limitation | What it means in practice |
|---|---|
| **Unpatched 19.3 base release** | Grid RU 19.15 and Database RU 19.15 were **not** applied (they need a paid Oracle support contract). Every bug and security fix released after 19.3 is missing. |
| **`datapatch` not run** | No SQL-level patch content in the dictionary. Consistent with an unpatched install. |
| **Not certified / not supported** | Installed on Oracle Linux 8.10 with `CV_ASSUME_DISTID=OL7` and ignored prerequisite checks. Oracle Support would not accept this configuration. **Learning only.** |
| **No storage redundancy** | `CRS`, `DATA` and `FRA` all use `EXTERNAL` redundancy, one VirtualBox disk file each. Losing a file loses its data. Losing the `CRS` file loses the only voting file and OCR, and the cluster stops. |
| **DNS on a cluster node** | If node 1 is down, name resolution (including SCAN) is affected. |
| **Security relaxed** | SELinux permissive, `firewalld` off. |
| **Undersized** | 6 GB RAM / 2 vCPU per node, below Oracle's reference sizing; performance is not representative. |
| **Partly tested** | Node 2 restart passed. **Node 1 restart, client failover through SCAN, backup/restore (RMAN) and full SCAN behaviour were not fully tested.** |
| **No ASMLib / AFD** | Simpler, but not how many production systems label ASM disks. |

---

## 17. Known gaps: verify before reproducing

These facts were **not** preserved in the lab records. Check them on your own system:

- [ ] Exact Grid `gridSetup.sh` command line and the full original response file (only its path and key values were recorded).
- [x] **CRS disk-group redundancy: resolved.** Older notes said "OCR/voting redundancy 2 (NORMAL)". On 2026-12-21 the ASM disk headers were read directly from the powered-off shared disk files: `CRS`, `DATA` and `FRA` are all **EXTERNAL**, one `MEMBER` disk each, compatibility 19.0. So there is a single voting file. On a running cluster you can confirm with `crsctl query css votedisk` and `asmcmd lsdg`.
- [ ] How the ASM partition ownership was made persistent (the udev rule in [9.7](#97-give-the-asm-partitions-to-gridasmadmin) is a template).
- [ ] The DNS software and zone files used on node 1 (the BIND config in [Section 6](#6-network-plan) is a template).
- [ ] GIDs of `asmdba`, `asmoper` and `asmadmin`.
- [ ] VM creation details: controller names, OS disk size, cloning method.
- [ ] Whether all three SCAN IPs resolve and respond from both nodes **today**.
- [ ] Node 1 independent reboot test.

---

## 18. Safety and secrets

- **Never commit:** Oracle ZIPs, ISOs, RPMs, response files with passwords, private SSH keys, wallets, or screenshots showing passwords.
- Type passwords when prompted. Don't pass them as command arguments, which end up in shell history.
- Every command marked **DESTRUCTIVE** must only be run after matching disk **serial IDs** on both nodes.
- Before risky steps, take a VirtualBox snapshot with both VMs powered off.

---

## 19. References

- [Original Oracle 19c RAC on OEL 8.5 guide](https://github.com/icyb3r-code/DBAdmin/blob/main/Oracle/Contents/Oracle19c_RAC_on_OEL8.5/README.md), which this lab adapted. Differences: OL 8.10 instead of 8.5; `rac-node1`/`rac-node2`; private network `192.168.56.0/24`; no RU 19.15; `/dev/disk/by-id` instead of AFD.
- [Oracle Grid Infrastructure 19c Installation Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/)
- [Oracle Database 19c documentation](https://docs.oracle.com/en/database/oracle/oracle-database/19/)
- [Oracle Linux](https://www.oracle.com/linux/) and [public yum server](https://yum.oracle.com/)
