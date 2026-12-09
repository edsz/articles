# Oracle Data Guard 26ai — Two-Server Lab on KVM/QEMU

## Introduction

### What this guide is

This guide is an introduction to Oracle Data Guard, for DBAs who are new
to it and for experienced DBAs who want a refresher. It explains what
Data Guard does and why, then walks you through building a working Data
Guard 26ai environment from two Oracle Linux 9 virtual machines on
KVM/QEMU/libvirt. One server runs the live database, called the
**primary**. The other runs a **physical standby**, an exact copy that
Data Guard keeps continuously up to date.

You build the lab yourself, step by step. By the end you will have a
configuration you can switch over, fail over and reinstate (all three are
explained below), and you will know *why* each step is there. Most Data
Guard failures come from a skipped prerequisite rather than a wrong
command, so the *why* is what helps you find and fix the errors you meet
along the way.

**Who it's for.** You don't need to know Data Guard, database replication
or Oracle Real Application Clusters (RAC) already. You should be
comfortable with SQL and the Linux command line. You need the root password of the
two VMs, which you create, for the first login only, on each VM's serial
console. After that, the
`oracle` user runs administration commands with `sudo`. You also need
`sudo` on the KVM host for a few steps.
[Oracle Database basics](#oracle-database-basics) provides a brief
overview of Oracle concepts pertinent to this document. Every term the guide uses is defined in the
[Glossary](#glossary) at the end.

A companion guide, [**Common Issues**](Oracle-DataGuard-26ai-Common-Issues.md),
collects symptom → cause → fix tables organized by the stage where each
problem appears. If something breaks, check it first.

### Why a database needs a standby

A database server can fail in many ways: a disk dies, a power supply
fails, an operating system patch goes wrong, or a whole data center loses
power. Two goals describe how well you're protected:

| Term | Meaning |
| --- | --- |
| **High availability (HA)** | Keeping the database running through *local* failures, such as one server or one disk failing, with little or no interruption. |
| **Disaster recovery (DR)** | Getting the database running again after losing a *whole site* or all of its storage, usually from an offsite copy. |
| **Recovery point objective (RPO)** | How much recent data you can afford to lose, measured in time. An RPO of zero means no committed transaction may ever be lost. |
| **Recovery time objective (RTO)** | How long the database may be unavailable before it's running again. |

**Backups** alone give a long RTO: restoring a large database can take
hours, and you lose everything since the last backed-up change. A
**standby database** is a second copy of the database that is kept up to
date all the time, on separate hardware. Because it's already current, it
can take over in a minute or two (short RTO) and lose little or no data
(small RPO). Data Guard is Oracle's built-in way to run standby databases.

Keeping a copy up to date is called **replication**. There are two broad
kinds, and Data Guard uses the first:

| Kind | How it works | Result |
| --- | --- | --- |
| **Physical replication** | Copies the low-level change records the database already writes, and replays them against the copy's data blocks. | An identical, block-for-block copy of the whole database. |
| **Logical replication** | Reads the changes and turns them back into SQL statements (`INSERT`, `UPDATE`, `DELETE`) that run on a separate, fully open database. | Two different databases holding the same rows. They can differ in version, platform or vendor. |

### Oracle Database basics

Data Guard is built from standard Oracle Database components.

**Instance and database.** An Oracle *database* is a set of files on disk.
An *instance* is the memory and background processes that open and use
those files. The instance's shared memory is the **System Global Area
(SGA)**; memory private to each session is the **Program Global Area
(PGA)**. Each instance has a name, the **SID** (`ORACLE_SID`).

**The files that make up a database:**

| File | What it holds |
| --- | --- |
| **Datafiles** | The data itself: tables, indexes, and everything else. |
| **Control file** | The database's own map: its name and unique ID (**DBID**), where every datafile and log file is, and the history of the logs. |
| **Online redo logs** | The change journal described below. |
| **Server parameter file (spfile)** | The instance's settings (initialization parameters), such as memory sizes and file locations. The spfile is a binary file. A plain-text version is called a **pfile**. |
| **Password file** | The passwords of administrative users such as `SYS`. Used when an administrator, or another database, connects over the network. |

**Redo: how Oracle records every change.** Before a change is saved in a
datafile, Oracle writes a description of it, a **redo record**, to the
**online redo log**. When you `COMMIT`, the commit finishes only once its
redo is safely on disk. If the server crashes, Oracle replays the redo to
recover every committed change. The online redo log is a small set of
files, called **groups**, used in rotation: when one fills, the database
moves to the next (a **log switch**). In **ARCHIVELOG mode**, a background
process copies each filled log to an **archived redo log** before it's
reused, so the complete history of changes is kept.

**SCN.** Every change gets a **system change number (SCN)**, a counter
that only goes up. Comparing SCNs tells you which of two changes happened
first, and how far a copy of the database has caught up.

**Startup stages.** An instance starts in three steps, and Data Guard uses
all of them:

| Stage | What's available | Used in this guide for |
| --- | --- | --- |
| `NOMOUNT` | The instance is running, using the parameter file. No database files are open yet. | Starting an empty standby instance for RMAN to fill. |
| `MOUNT` | The control file is open, so the instance knows the database's files, but users can't connect to the data. | The normal state of the standby while it applies changes. |
| `OPEN` | The database is open for users. | The primary. |

**Container and pluggable databases.** In Oracle 26ai, a database is a
**container database (CDB)** that holds one or more **pluggable databases
(PDBs)**. Each PDB looks to applications like a separate database. This
lab's CDB is `proddb` and its PDB is `pdb1`. Data Guard protects the
whole CDB, with all its PDBs, together.

**Connecting over the network.** Oracle's networking layer is **Oracle
Net**. On each server, a **listener** process accepts connections on a
port (1521 here) and hands them to the right database **service** (a name
that clients ask for). A service is either registered automatically by
the running instance (**dynamic registration**) or written into the
listener's configuration file, `listener.ora`, so the listener knows it
even when the instance is down (**static registration**). Clients find a
database through a **connect identifier**, a short alias such as `PRODDB`
that `tnsnames.ora` maps to a host, port and service.

**Recovery and backup tools:**

| Term | Meaning |
| --- | --- |
| **Fast Recovery Area (FRA)** | A disk location (`/u03/fra` here) that the database manages for archived logs, Flashback logs and backups. It deletes files it no longer needs when space runs low. |
| **Flashback Database** | Rewinds the whole database to an earlier point in time, using its own **Flashback logs**. Data Guard uses it to turn a failed primary back into a standby. |
| **RMAN** (Recovery Manager) | Oracle's backup and restore tool. Its `DUPLICATE` command builds the standby by copying the primary over the network. |

### What Data Guard is

Oracle Data Guard keeps one or more standby databases synchronized with a
primary database. It doesn't copy files over and over. It sends the
primary's **redo** (the change journal described above) to the standby as
it's generated, and the standby replays it. Because the standby replays
exactly the same changes, it stays an identical copy of the primary. If
the primary is lost or needs maintenance, the standby takes over the
primary's job.

**How a change reaches the standby:**

1. An application commits a transaction on the primary. The primary writes
   the redo for it to its online redo log, as every Oracle database does.
2. **Redo transport** sends the same redo over Oracle Net to the standby.
   In `SYNC` mode, the commit waits until the standby confirms it has the
   redo. In `ASYNC` mode, the commit doesn't wait.
3. On the standby, a receiving process (**RFS**, remote file server)
   writes the incoming redo into **standby redo logs**, files set aside
   for redo arriving from another database.
4. **Redo Apply** reads that redo and applies it to the standby's
   datafiles, so the standby's data catches up with the primary's. The
   process doing this is the **managed recovery process (MRP)**. Applying
   redo straight from the standby redo logs as it arrives, rather than
   waiting for a whole log file, is called **real-time apply**.
5. When a standby redo log fills, the standby archives it, just as the
   primary archives its own logs.

**Data Guard terms:**

| Term | Meaning |
| --- | --- |
| **Primary database** | The open, read-write database that applications use. |
| **Standby database** | A copy kept up to date from the primary's redo, ready to take over. |
| **Physical standby** | A block-for-block copy kept current by Redo Apply. This guide builds one. It normally stays in `MOUNT`, not open to users. |
| **Logical standby** | A standby kept current by turning redo back into SQL (SQL Apply), and open read-write while it does. Not built in this guide. See [Types of standby database](#types-of-standby-database). |
| **Role** | Whether a database is currently the primary or a standby. The role can move between databases; the databases themselves stay where they are. |
| **`DB_NAME`, DBID and `DB_UNIQUE_NAME`** | The primary and a physical standby are the *same* database, so they share `DB_NAME` and DBID. Each has its own `DB_UNIQUE_NAME` (`proddb` and `proddb_stby` here), which is how Data Guard tells them apart. |
| **Redo transport** | Sending redo from the primary to the standby: `SYNC` (the commit waits for the standby to confirm) or `ASYNC` (the commit doesn't wait). |
| **Redo Apply** | Applying received redo to a physical standby. |
| **Standby redo logs (SRLs)** | Log files on the standby that receive incoming redo in real time. They're created on both servers, so either can be the standby. |
| **Transport lag / apply lag** | How far behind the standby is, in time: in *receiving* redo, and in *applying* it. Zero lag means the standby has caught up. |
| **Gap** | Archived logs the standby is missing, for example after a network outage. Data Guard fills gaps automatically: the primary resends them, or the standby asks for them (**FAL**, fetch archive log). |
| **Protection mode** | How strongly the configuration avoids data loss. **Maximum Performance** uses `ASYNC` and never slows commits. **Maximum Availability** uses `SYNC` and loses nothing while the standby keeps up. **Maximum Protection** uses `SYNC` and stops the primary rather than risk any loss. |
| **Switchover** | A planned swap of roles: the primary becomes a standby and the standby becomes the primary. No data is lost and both databases keep running. Used for maintenance. |
| **Failover** | An unplanned role change when the primary is gone: the standby becomes the primary. Data can be lost, depending on the protection mode. |
| **Reinstate** | Turning the old primary into a standby of the new primary after a failover, using Flashback Database, so it doesn't have to be rebuilt. |
| **Split brain** | Two databases both acting as primary and accepting different changes. Data Guard is designed to prevent it. |
| **Data Guard broker** | Oracle's management layer for Data Guard. A background process (**DMON**) on each database keeps the configuration and carries out commands. |
| **`DGMGRL`** | The broker's command-line tool. One command performs a switchover, failover or reinstate. |
| **Fast-Start Failover (FSFO)** | Automatic failover. A separate monitoring program, the **observer**, watches both databases and starts a failover if the primary disappears. |
| **Snapshot standby** | A physical standby temporarily opened read-write for testing, then rewound and turned back into a standby. |
| **Active Data Guard** | A separately licensed option that lets a physical standby be opened read-only *while* it applies redo, plus some other features. Not used in this lab. |

#### Types of standby database

Data Guard supports three kinds of standby. This guide builds a
**physical standby**, and shows a snapshot standby in section 8.4.
Creating and maintaining a logical standby is not covered in this guide.

| Type | How it's kept current | State while it's kept current | Main use |
| --- | --- | --- | --- |
| **Physical standby** | **Redo Apply**: applies the primary's redo block for block. | `MOUNT`, or open read-only with Active Data Guard. | Disaster recovery and high availability. An identical copy that can take over at any time. |
| **Logical standby** | **SQL Apply**: turns the primary's redo back into SQL statements and runs them. | Open read-write (the replicated tables are protected from changes). | Reporting with extra structures, and rolling upgrades. |
| **Snapshot standby** | Receives redo but doesn't apply it while it's open. | Open read-write for testing, then rewound with Flashback. | Testing on a copy of production data. |

**How a logical standby is created.** You don't build it from scratch.
You first create a physical standby, exactly as this guide does, and then
convert it with `ALTER DATABASE RECOVER TO LOGICAL STANDBY <new_db_name>`.
After the conversion it's a separate database with its own name and DBID.
It holds the same rows as the primary but isn't a block-for-block copy.

**Why you'd use a logical standby:**

- **Reporting with extra structures.** It's open read-write while SQL
  Apply runs, so you can add indexes, materialized views and tables for
  reporting that the primary doesn't have. (A physical standby with Active
  Data Guard can be queried too, but can't hold anything the primary
  doesn't have.)
- **Rolling upgrades.** This is its most common use today. The
  `DBMS_ROLLING` package briefly converts a physical standby into a
  **transient logical standby**, upgrades it while the primary keeps
  running, switches over, then upgrades the old primary. The outage is
  about as long as a switchover. In 26ai, `DBMS_ROLLING` still works this
  way; it needs Active Data Guard.
- **Leaving data out.** SQL Apply can skip chosen schemas or tables.

**Why a logical standby is rarely used for disaster recovery:**

- **Not everything is supported.** Some data types, storage options and
  PL/SQL calls can't be replicated. Data types added after Oracle Database
  12.1 aren't supported at all. Check `DBA_LOGSTDBY_UNSUPPORTED` on the
  primary before you choose one.
- **Rows must be identifiable.** Each replicated table needs a primary key
  or a non-null unique index. `DBA_LOGSTDBY_NOT_UNIQUE` lists the tables
  that don't have one. Supplemental logging is turned on during the
  conversion.
- **It can fall behind.** Turning redo into SQL takes more CPU than
  applying blocks, so under heavy load the lag grows.
- **It isn't an identical copy.** It can't be used to take backups for the
  primary or to repair corrupt blocks, and it needs more care to run
  (skipped objects, apply errors).

Logical standby is still fully documented in 26ai (*Data Guard Concepts
and Administration*) and isn't deprecated. For disaster recovery,
reporting on the same data and most other needs, Oracle steers you to a
physical standby, with Active Data Guard if you want to query it. Use a
logical standby, or more often a transient one, when you need what's
listed above.

Oracle AI Database 26ai is delivered as Release Updates (RUs) numbered
23.26.x. This guide follows the **Oracle AI Database 26ai documentation**
(Release 26); the books it relies on are listed under
[Oracle documentation (26ai)](#oracle-documentation-26ai).

### Advantages and disadvantages

#### Advantages

| Advantage | What it means in practice |
| --- | --- |
| **Disaster recovery with little or no data loss** | A complete, current copy of the database on separate hardware. In Maximum Availability mode with the standby in sync, a failover loses no committed transactions. In Maximum Performance mode, it loses at most a few seconds of redo. |
| **Fast recovery time** | A failover opens the standby as the primary in a minute or two, with optional automatic failover (Fast-Start Failover). The alternative of restoring from backup may take hours for a large database. |
| **Planned maintenance with minimal downtime** | Switch over to the standby, patch or rebuild the old primary, then switch back. Applications see one short outage per switchover instead of the whole maintenance window. |
| **Protection against physical corruption** | The standby is built from redo, not by copying disk blocks, and checks redo as it applies it. Corruption caused by the primary's storage or OS isn't copied across, as it can be with storage-level mirroring. |
| **Choice of protection level** | Maximum Performance, Maximum Availability or Maximum Protection, trading commit latency against potential data loss. You can change modes later without rebuilding anything. |
| **Simple, managed role changes** | The broker (`DGMGRL`) does switchover, failover and reinstate with one command each, and validates the configuration beforehand. |
| **Fast return after a failover** | With Flashback Database, the old primary is reinstated as a standby in minutes instead of being rebuilt. |
| **Offload work to the standby** | With an Active Data Guard license on both the primary and the standby, the standby can also serve read-only queries and reports.<br>RMAN backups can run on the mounted standby without buying any extra option. The standby server must have its own Enterprise Edition (EE) licenses (section 1.6). |
| **Safe testing on real data** | A snapshot standby can be opened read-write for tests and then rolled back to a physical standby (section 8.4). |
| **Included in Enterprise Edition** | Basic Data Guard (redo apply, the broker, switchover, failover, Fast-Start Failover) needs no extra option beyond Enterprise Edition. Both servers still need their own Enterprise Edition licenses (section 1.6). |
| **Built into the database** | No third-party software needed. |

#### Disadvantages

| Disadvantage | What it means in practice |
| --- | --- |
| **Not a backup** | A logical mistake (a dropped table, a bad `UPDATE`) reaches the standby within seconds. You still need RMAN backups and Flashback Database. |
| **Double the hardware, storage and licensing** | The standby requires the same amount of resources as the primary and an Enterprise Edition (EE) license. |
| **The standby is idle without Active Data Guard** | A plain physical standby stays mounted and can't be queried. Read-only access while applying redo, DML redirection, automatic block repair and far sync instances all need the separately licensed **Active Data Guard** option, on the primary as well as the standby. |
| **Like-for-like environments** | Primary and standby must run the same Oracle release and RU and a compatible OS platform. Both sides must be patched together. |
| **The network becomes part of the database** | `SYNC` transport adds a network round trip to every commit. A slow or unreliable link shows up as application slowness, growing lag, or a standby that falls behind. |
| **Whole-database protection only** | A physical standby protects the entire CDB with all its PDBs. You can't protect only some tables or schemas, or send data to a different database version or platform. (Oracle GoldenGate does that, at extra cost and complexity.) |
| **`NOLOGGING` operations break the copy** | Unless the primary is in `FORCE LOGGING` mode, operations that skip redo leave blocks on the standby that are unreadable after a failover. Force logging can slow some bulk loads. |
| **More to operate and monitor** | Two databases, two listeners, password files, standby redo logs, recovery areas on both sides, lag monitoring, and regular switchover tests. A standby that nobody checks can be days behind when you need it. |
| **Failover isn't free** | After a failover, the old primary must be reinstated (needs Flashback) or rebuilt, and applications must be able to find the new primary (section 9.3). |
| **A lab on one host doesn't show real resilience** | Two VMs on one KVM host protect against database failure, not host failure. That's fine for learning, but production standbys belong on separate hardware, ideally at a separate site. |

For how Data Guard compares with RAC, GoldenGate, SharePlex and other
options, see the next section.

### Alternatives to Oracle Data Guard

Data Guard isn't the only way to protect an Oracle database or keep it
available. The options below solve overlapping but different problems.
Some replace Data Guard; others are usually **combined** with it. Product
features and licensing change between releases, so check the vendor's
current documentation and your Oracle license agreement before choosing.

**Terms used in this section.** The alternatives below use some ideas
that don't come up elsewhere in the guide:

| Term | Meaning |
| --- | --- |
| **Cluster** | Several servers (**nodes**) working together so that one can carry on when another fails. |
| **Shared storage** | Disks that several servers can read and write at the same time, such as a SAN. In a cluster, it holds the one copy of the database. |
| **Oracle Grid Infrastructure / Clusterware** | Oracle's cluster software. It tracks which nodes are alive, starts and moves databases between them, and stops a failed node from damaging shared data. |
| **ASM** (Automatic Storage Management) | Oracle's volume manager for database files, usually used on shared storage in a cluster. |
| **Interconnect** | A private, fast network between cluster nodes, used to coordinate them. |
| **Voting disk** | A small shared disk area cluster nodes use to agree which of them are still part of the cluster. |
| **Synchronous / asynchronous replication** | Synchronous: a change isn't confirmed until the copy has it, so nothing is lost but every change waits for the network. Asynchronous: the change is confirmed first and copied a moment later, so recent changes can be lost. |
| **Active-active** | Two databases both accepting changes at the same time, each replicating to the other. |
| **Conflict resolution** | Rules for what happens when the same row is changed on both sides of an active-active setup. |
| **Change data capture (CDC)** | Reading a database's changes as they happen, usually to feed another system such as a data warehouse or Kafka. |
| **Heterogeneous replication** | Replicating between different database versions, operating systems or vendors. |
| **Endianness** | The byte order a hardware platform uses. A physical copy needs the same byte order on both sides; logical replication doesn't. |
| **Crash-consistent** | A copy that looks like the server lost power at that moment. The database can recover from it, like after a crash, but any work in progress is rolled back. |
| **Supplemental logging** | Extra detail the database adds to its redo so that logical replication tools can identify each changed row. |
| **Standard Edition 2 (SE2) / Enterprise Edition (EE)** | Oracle Database's two main paid editions. Data Guard needs Enterprise Edition. |

The alternatives fall into five groups:

| Group | How it works | Examples |
| --- | --- | --- |
| **Clustering** | Several servers run the *same* database on shared storage | Oracle RAC, RAC One Node, active/passive failover clusters |
| **Logical replication** | Reads changes from the redo logs and replays them as SQL on another database | Oracle GoldenGate, Quest SharePlex, other change-data-capture (CDC) tools |
| **Physical standby without Data Guard** | Ships archived logs and applies them to a standby copy | Dbvisit StandBy, a manual (scripted) standby |
| **Infrastructure replication** | Copies disk blocks or whole VMs below the database | Storage array replication, VM replication |
| **Backup and managed services** | Restore from backup, or let a cloud provider run the standby | RMAN, Zero Data Loss Recovery Appliance, cloud-managed databases |

#### Oracle Real Application Clusters (RAC)

Two or more servers each run an instance of the **same** database, all
reading and writing the same shared storage (usually ASM). If one server
fails, the others keep running and sessions reconnect to a surviving
instance. A separately licensed option for Enterprise Edition, built on
Oracle Grid Infrastructure.

The key difference from Data Guard: RAC has **one copy** of the data,
shared by several servers, so it protects against a *server* failing.
Data Guard has **two copies**, on separate servers and storage, so it
protects against losing the storage or the whole site.

| Advantages | Disadvantages |
| --- | --- |
| Survives a server or instance failure in seconds, with no data loss (there's only one copy of the data). | **One copy of the data:** doesn't protect against storage failure, corruption, site loss or human error. |
| All nodes are active, so it adds capacity (scale-out) as well as availability. | Needs shared storage, a private interconnect and Grid Infrastructure. Much more complex to build and run (see the companion GI/RAC lab guide). |
| Rolling patches: most RUs can be applied one node at a time with no full outage. | Separately licensed, on every node. |
| Transparent to most applications with services and Application Continuity. | Applications not designed for it can suffer from cross-node contention ("cluster waits"). |
| Extended (stretch) clusters can span two nearby sites. | Stretch clusters need very low latency between sites and a third site for the voting disk. |

**Best for:** surviving server failures and scaling a busy database
within one site. Oracle's Maximum Availability Architecture (MAA) pairs
**RAC at each site with Data Guard between sites**, so the two complement
each other more than they compete.

#### Oracle RAC One Node

A single instance that Clusterware can move ("relocate") to another node
in the cluster, online, for maintenance, or restart there after a
failure. Separately licensed, and cheaper than full RAC.

| Advantages | Disadvantages |
| --- | --- |
| Online relocation for planned maintenance, and automatic restart on another node after a failure. | Only one active instance: no scale-out, and an unplanned failure means a restart (minutes), not seconds. |
| Can be upgraded to full RAC later. | Still needs Grid Infrastructure and shared storage, so most of RAC's complexity. |
| Lower license cost than RAC. | Same single-copy limits as RAC: no protection for storage, corruption or site loss. |

#### Active/passive failover clusters

OS-level clustering such as **Pacemaker** (Linux HA), **Veritas
InfoScale (Cluster Server)**, or Oracle Clusterware protecting a
single-instance database. One server runs the database; when it fails,
the cluster mounts the shared storage on the other server and starts the
database there.

| Advantages | Disadvantages |
| --- | --- |
| Works with Standard Edition 2 (SE2) as well as Enterprise Edition. | Failover is a crash and restart: minutes of downtime plus instance recovery. |
| Simple idea, widely known by system administrators. | Shared storage is a single point of failure. No protection for corruption or site loss. |
| No second copy of the data to keep in sync. | The passive server sits idle. Under Oracle's "10-day rule", it can run the database unlicensed for up to 10 separate days a year; beyond that, it must be licensed (section 1.6). |
| | Cluster software and fencing must be configured carefully to avoid both servers mounting the storage at once. |

#### Oracle GoldenGate

**Logical replication**: GoldenGate reads committed changes from the
redo logs (Extract), writes them to trail files, sends them to the target
and applies them as SQL (Replicat). Source and target are separate,
fully open databases. Separately licensed (Oracle).

| Advantages | Disadvantages |
| --- | --- |
| Both databases are open read-write. **Active-active** replication with conflict detection and resolution is possible. | Asynchronous: some data loss is possible on failover. There's no "zero data loss" mode like Data Guard's Maximum Availability. |
| **Heterogeneous:** different Oracle versions, platforms and endianness, and non-Oracle targets (PostgreSQL, SQL Server, Kafka, cloud data stores). | Separately licensed per processor on source **and** target, and usually costs more than Active Data Guard. |
| Can replicate a subset: chosen schemas, tables, even rows and columns, with transformations. | Not every data type, DDL or operation is supported the same way. Needs supplemental logging and careful handling of keys, sequences and triggers. |
| The standard tool for **near-zero-downtime upgrades and migrations** between versions or platforms. | More moving parts (Extract, trails, Replicat, distribution paths) to monitor and tune. Lag must be watched. |
| | Failover is a manual or scripted application-level switch. There's no single-command role change like `SWITCHOVER`. |

**Best for:** migrations and upgrades, active-active designs, feeding
other systems, and replication across versions or platforms. Often runs
**alongside** Data Guard, which still protects each site's database.

#### Quest SharePlex

A third-party **logical replication** product from Quest Software,
similar in approach to GoldenGate. It captures changes from the Oracle
redo logs and posts them to one or more targets. Licensed from Quest.

| Advantages | Disadvantages |
| --- | --- |
| Both source and target are open. The target can be used for reporting, and active-active setups with conflict resolution are supported. | Asynchronous: some data loss is possible on failover. Not a zero-data-loss DR solution. |
| Replicates between Oracle versions and platforms, and to non-Oracle targets (for example PostgreSQL, SQL Server, Kafka and cloud data platforms). | A third-party product: separate license, vendor support, and its own compatibility matrix for each new Oracle release, so check that 26ai is supported before upgrading. |
| Selective replication of schemas or tables, with filtering. | Some data types, DDL and operations have limitations. Needs supplemental logging and primary or unique keys on replicated tables. |
| Commonly used for migrations and upgrades with very short cutovers. | Failover is application-level and must be scripted and tested. There's no broker-style switchover or reinstate. |
| Often chosen by sites that want logical replication without GoldenGate. | Queues, posting lag and out-of-sync detection need regular monitoring. |

**Best for:** the same jobs as GoldenGate (migrations, reporting copies,
active-active, heterogeneous targets), for teams that prefer Quest's
tooling or licensing.

#### Other change-data-capture (CDC) tools

Tools such as **Qlik Replicate**, **Fivetran HVR**, **Striim** and the
open-source **Debezium** Oracle connector read changes from the redo
logs (or LogMiner) and stream them to other systems.

| Advantages | Disadvantages |
| --- | --- |
| Good for feeding data warehouses, data lakes, Kafka and analytics platforms in near real time. | **Not DR tools.** They're built to move data out, not to provide a standby that can take over. |
| Many targets, often with simple setup and managed-service options. | Asynchronous, often with limits on data types and DDL. Debezium needs Kafka and its own operations skills. |
| Debezium is free and open source. | Commercial tools are separately licensed. |

#### Dbvisit StandBy

A third-party product that builds and maintains a **physical standby
without Data Guard**. It ships archived redo logs to the standby server
and applies them, with automated switchover, failover and monitoring.
Licensed from Dbvisit.

| Advantages | Disadvantages |
| --- | --- |
| Works with **Standard Edition 2**, where Data Guard isn't available. That's its main reason to exist. | Ships whole archived logs, so the standby is behind by up to one log switch. Data loss on failover is typically minutes, controlled by `ARCHIVE_LAG_TARGET`. |
| Automated graceful switchover, failover, gap resolution and monitoring, without writing your own scripts. | No real-time apply and no synchronous zero-data-loss mode. |
| Much lower cost than moving to Enterprise Edition just for Data Guard. | A third-party product with its own release and support cycle. Check support for each new Oracle release. |
| Same idea as a physical standby: a block-for-block copy of the whole database. | The standby can't be queried while it's applying logs (it can be opened read-only temporarily). |

**Best for:** DR for Standard Edition 2 databases.

#### Manual (scripted) standby

A do-it-yourself physical standby: copy archived logs to the standby
server with scripts (`rsync`, `scp`, RMAN), and apply them with
`RECOVER STANDBY DATABASE` on a schedule. This is how standbys worked
before Data Guard, and it's still allowed with Standard Edition 2.

| Advantages | Disadvantages |
| --- | --- |
| No extra software to buy. Works with SE2. (The standby server still needs its own database licenses, as with Data Guard.) | Everything is your scripts: shipping, applying, gap detection, alerting, switchover and failover. |
| Simple to understand. | Data loss is up to one log switch plus the copy interval. Recovery is slow and manual. |
| | Easy to break silently (a failed copy job, a full disk) and to discover only during a disaster. |
| | No broker, no reinstate. After a failover, the old primary must be rebuilt. |

#### Storage array replication

The storage array copies disk blocks to a second array: for example
**Dell SRDF**, **NetApp SnapMirror**, **HPE Remote Copy**, or **Pure
Storage ActiveDR/ActiveCluster**. Synchronous or asynchronous, depending
on distance and product.

| Advantages | Disadvantages |
| --- | --- |
| Protects everything on the array: databases, application files, configuration. One tool for the whole site. | **Not database-aware:** copies corrupt blocks too, and can't check what it copies. |
| Synchronous modes give zero data loss over short distances. | The target copy can't be opened while replication runs. Failover means promoting the storage, then crash recovery. |
| Familiar to storage teams. Often already licensed with the array. | Ties you to one storage vendor at both sites. Higher network bandwidth needed (copies all block changes, not just redo). |
| | Oracle licensing for the DR server and recovery time testing still need planning. |

#### VM-level replication

Hypervisor tools replicate whole VMs to another site: for example
**VMware vSphere Replication / Site Recovery Manager**, **Zerto**, or
cloud disaster-recovery services.

| Advantages | Disadvantages |
| --- | --- |
| Protects the whole server (OS, Oracle home, database) with one tool and a tested runbook. | Usually crash-consistent only: the database recovers as if the power had failed. |
| Easy failover testing in an isolated network. | RPO is typically seconds to minutes, and not database-aware (no corruption checks). |
| Familiar to virtualization teams. | Oracle licensing on some hypervisors (for example VMware) can count far more hosts than the VM uses. Check your agreement. |

#### RMAN backups (and the Zero Data Loss Recovery Appliance)

Regular RMAN backups to disk, tape or object storage, restored when
needed. Oracle's **Zero Data Loss Recovery Appliance** (ZDLRA) adds
real-time redo transport to the backup appliance, so backups lose almost
no data.

| Advantages | Disadvantages |
| --- | --- |
| **Needed anyway:** the only option here that protects against logical errors, by restoring to a point in time. | Recovery takes hours for a large database: restore, then roll forward. |
| Included with every edition. Cheap storage. | Data loss up to the last backed-up archived log (except with ZDLRA). |
| ZDLRA gives near-zero data loss and validated backups. | ZDLRA is a costly engineered system. |

**Best for:** every database, as the base layer. Data Guard and the other
options reduce recovery time; backups protect against mistakes.

#### Cloud-managed options

Cloud databases with built-in standby or replication: for example
**Oracle Autonomous Database with Autonomous Data Guard**, **Oracle Base
Database Service with managed Data Guard**, and **Amazon RDS for Oracle
Multi-AZ** (synchronous replication with automatic failover).

| Advantages | Disadvantages |
| --- | --- |
| The provider builds, patches and monitors the standby. Failover is often one click or automatic. | Less control over versions, parameters and maintenance windows. |
| No standby hardware to buy or manage. | Running cost, plus licensing rules (included or bring-your-own-license) that differ by provider. |
| Several use Data Guard underneath, so the concepts in this guide still apply. | Moving large databases into or out of the cloud takes planning. |

<div class="keybox" markdown="1">

### Alternatives at a glance: summary comparison

| Option | Separate copy of the data | Zero data loss possible | Typical recovery time | Second copy usable | Cross-version / non-Oracle | Licensing |
| --- | --- | --- | --- | --- | --- | --- |
| **Data Guard** (this guide) | Yes | Yes (MaxAvailability) | Minutes | Mounted; read-only with Active Data Guard | No | EE on both servers (ADG extra) |
| **Oracle RAC** | No (shared storage) | Yes (single copy) | Seconds | All nodes active | No | EE option, every node |
| **RAC One Node** | No | Yes (single copy) | Minutes | — | No | EE option |
| **Active/passive cluster** | No | Yes (single copy) | Minutes | No (idle) | No | Cluster software; passive node covered by the 10-day rule |
| **Oracle GoldenGate** | Yes | No (async) | Minutes (app switch) | Yes, read-write | Yes | Separate, source and target |
| **Quest SharePlex** | Yes | No (async) | Minutes (app switch) | Yes, read-write | Yes | Separate (Quest) |
| **Other CDC tools** | Partial (selected data) | No | Not a DR tool | Yes | Yes | Varies; Debezium free |
| **Dbvisit StandBy** | Yes | No (log-switch based) | Minutes | Read-only when paused | No | Dbvisit, plus SE2 or EE on both servers |
| **Manual standby** | Yes | No | Tens of minutes or more | No | No | SE2 or EE on both servers |
| **Storage replication** | Yes (block copy) | Yes (sync mode, short distance) | Minutes to hours | No | n/a | Storage vendor |
| **VM replication** | Yes (VM copy) | Usually no | Minutes | No | n/a | Hypervisor / DR vendor |
| **RMAN backups** | Yes (backup) | No (except ZDLRA) | Hours | No | n/a | Included |
| **Cloud-managed** | Yes | Depends on service | Minutes | Depends on service | No | Provider pricing |

### Choosing between Data Guard and the alternatives

- **Need DR for Oracle Enterprise Edition with little or no data loss
  and fast, simple role changes?** Data Guard (this guide).
- **Need to survive server failures within a site, or scale out?** RAC,
  usually **plus** Data Guard for site and storage protection.
- **Running Standard Edition 2?** Dbvisit StandBy, a manual standby, or
  an active/passive cluster. Data Guard isn't available.
- **Need active-active, a subset of the data, different versions or
  platforms, or a near-zero-downtime migration?** GoldenGate or SharePlex,
  often running **alongside** Data Guard.
- **Need to feed analytics or streaming platforms?** A CDC tool, not a DR
  solution.
- **Already protect everything at the storage or VM layer?** That covers
  site loss, but not corruption. Many sites still add Data Guard for the
  database.
- **Whatever you choose:** keep RMAN backups. None of these options
  protects against a mistake that is faithfully copied to every replica.

</div>

### Oracle documentation (26ai)

Commands, parameters and licensing in this guide were checked against the
Oracle AI Database 26ai books on the [Administration](https://docs.oracle.com/en/database/oracle/oracle-database/26/administration.html)
and [Install](https://docs.oracle.com/en/database/oracle/oracle-database/26/install.html) pages. When something here and the
documentation disagree, the documentation wins.

| Book | Used for |
| --- | --- |
| [Data Guard Concepts and Administration](https://docs.oracle.com/en/database/oracle/oracle-database/26/sbydb/index.html) | Physical standby concepts, redo transport, standby redo logs, role transitions |
| [Data Guard Broker](https://docs.oracle.com/en/database/oracle/oracle-database/26/dgbkr/index.html) | `DGMGRL` commands, broker properties, Fast-Start Failover, the observer |
| [Oracle AI Database Installation Guide for Linux](https://docs.oracle.com/en/database/oracle/oracle-database/26/ladbi/index.html) | Supported Oracle Linux versions, the preinstall RPM, software-only install |
| [Database Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/admin/index.html) | Instances, parameter files, password files, Oracle Managed Files |
| [Multitenant Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/multi/index.html) | CDB and PDB administration, PDB saved state |
| [Backup and Recovery User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/bradv/index.html) and [Reference](https://docs.oracle.com/en/database/oracle/oracle-database/26/rcmrf/index.html) | RMAN `DUPLICATE`, deletion policy, Flashback Database |
| [Database Net Services Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/netag/index.html) and [Reference](https://docs.oracle.com/en/database/oracle/oracle-database/26/netrf/index.html) | `listener.ora`, `tnsnames.ora`, static service registration |
| [Database Reference](https://docs.oracle.com/en/database/oracle/oracle-database/26/refrn/index.html) | Initialization parameters and `V$` views |
| [High Availability Best Practices and Overview](https://docs.oracle.com/en/database/oracle/oracle-database/26/haovw/index.html) | Oracle's Maximum Availability Architecture (MAA) recommendations |
| [Database Licensing Information User Manual](https://docs.oracle.com/en/database/oracle/oracle-database/26/dblic/index.html) | Which Data Guard features are in Enterprise Edition and which need Active Data Guard |
| [Database Release Notes](https://docs.oracle.com/en/database/oracle/oracle-database/26/rnrdm/index.html) | Known issues for each 23.26.x RU |

### Reference lab layout

Every command in this guide assumes these values. If your environment
differs, substitute your names and addresses for these first, then adapt
the commands.

| Item | Value |
| --- | --- |
| Primary server | `prod.dg.lab` — 192.168.200.11 |
| Standby server | `prod2.dg.lab` — 192.168.200.12 |
| KVM host | Ubuntu (LTS release) with KVM/QEMU/libvirt |
| OS (all VMs) | Oracle Linux 9 |
| Observer (optional, section 9.7) | `obs.dg.lab` — 192.168.200.13: 2 vCPU, 4 GB RAM, no database |
| VM size (each) | 32 GB RAM, 8 vCPU, 16 GB swap |
| VM storage | `/VM` on the KVM host (libvirt storage pool `VM`), for the ISO and all VM disks |
| Database | `proddb` — CDB with one PDB, `pdb1` |
| Memory | SGA 16 GB; PGA target 4 GB, limit 8 GB |
| Oracle release | Oracle AI Database 26ai (RU 23.26.x), Enterprise Edition. The lab was built from the Database Release Update Gold Image 23.26.4.0.0 (patch 40014644), used as the database home image (section 3.1). |

### Conventions

Each command block is labelled with where it runs and as whom:

| Prompt | Runs on | As |
| --- | --- | --- |
| `host$` | The Ubuntu KVM host (your workstation or hypervisor) | your user |
| `root#` | The named VM, only in the first OS step (2.5 step 1, and the matching obs step in 9.7), before the `oracle` user exists | `root` |
| `oracle$` | The named VM (`prod`, `prod2` or `obs`) | `oracle`; commands that need root privileges start with `sudo` |
| `sqlplus ... <<'EOF'` | The named database, from the `oracle` shell (see below) | `SYS` |
| `dgmgrl ... <<EOF` | Either server, connected to the broker | `SYS` |
| `rman ... <<'EOF'` | The named server, connected to its database | `SYS` |

Running a correct command on the wrong server is one of the most common
lab mistakes — check the label before you paste.

Each box holds commands for **one user** only: `host$`, `root#` or
`oracle$`, so a Copy never pastes a command into the wrong user's shell.
On the VMs, `root#` appears only in the first OS step (2.5 step 1, and
the matching obs step in 9.7), because the `oracle` user doesn't exist
before that step. That step adds `oracle` to the `wheel` group. From then
on, every VM command runs as `oracle`, and commands that need root
privileges start with `sudo`.

*Why `sudo` instead of a `root` login:* each privileged command is marked
by `sudo` in the box, so you can see which commands change the system.
You need only one login on each VM, and `sudo` writes every command to
the system journal (`journalctl _COMM=sudo`), with the time and the user
who ran the command.

**SQL\*Plus runs as a here-document.** Every SQL box is a single
`oracle$` command that feeds the statements to SQL\*Plus and exits when
they're done, so the whole box can be copied and pasted at once:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select name, open_mode from v$database;
-- PRODDB  READ WRITE
EOF
```

- `-s` (silent) leaves out the banner and the `SQL>` prompts, so you see
  only the results.
- The quotes in `<<'EOF'` stop the shell from changing anything inside
  the box, so `v$database` reaches SQL\*Plus as written.
- Lines starting with `--` are SQL comments. In this guide they show the
  **expected result** of the statement above them.
- Each box is a new session. Settings such as `alter session set
  container = pdb1` don't carry over to the next box, which is why boxes
  that work in `pdb1` repeat it.
- The few boxes that log in over the network ask for the password first
  with `read -rsp`, so it isn't shown on screen or on the command line.
  They use `<<EOF` without quotes so the shell can insert the password,
  and write `v\$` instead of `v$` for the same reason.

**`DGMGRL` and RMAN run the same way.** The broker boxes log in with the
`SYS` password, because role changes connect to both databases. Set it
once in each `oracle` shell before the first `DGMGRL` box (you're asked
again in each section that needs it):

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo
```

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
EOF
```

- `DGMGRL` has no comment syntax, so the expected results are listed
  under each box (**What to look for**), not inside it.
- RMAN boxes that only use the local database connect with
  `rman target /` and a quoted `<<'EOF'`.
- The `read -rsp` command (the **password box**) is always in a box of
  its own. Paste it, press Enter, then type the password. If it were
  pasted together with other lines, `read` would take the *next pasted
  line* as the password.
- `SYSPW` exists only in the shell where you set it. A new terminal, a
  new `ssh` login, a new `tmux` session or a VM restart needs the
  password box again. If it isn't set, a box stops at once with
  `SYSPW: is not set, run the password box first` instead of connecting.
  If a box fails with `ORA-01017`, check the value: `echo ${#SYSPW}`
  prints the password's length.
- For `DGMGRL` and RMAN, choose a `SYS` password made of letters, digits
  and `_` only, because it's placed after `sys/` without quotes.

Each step also carries a short **Why** note. Read them: they explain the
failure the step prevents, which is what you will need when your
environment doesn't match the lab exactly.

### Working in `tmux`

Sections 4.2 (DBCA), 6.6 (RMAN duplicate), 9.7 and 9.8 (the observer)
run long jobs inside `tmux`, a terminal multiplexer installed in section
2.5, step 1 (and on obs in 9.7). `tmux` keeps a session running on the
VM when your SSH connection drops, so a laptop going to sleep doesn't
kill a 20-minute RMAN duplicate halfway through. You can detach from the
session, log out, and attach again later from a new login.

Every `tmux` key starts with the **prefix**, `Ctrl+B`: press `Ctrl+B`,
let go, then press the next key. The keys are case-sensitive.

| Do this | Keys or command |
| --- | --- |
| Start a named session | `tmux new -s dbca` |
| Detach, leaving the job running | `Ctrl+B`, then `d` |
| List the sessions on this VM | `tmux ls` |
| Attach to a session again | `tmux attach -t dbca` |
| Scroll back through the output | `Ctrl+B`, then `[`; then the arrow keys or PgUp/PgDn; `q` to stop scrolling |
| Open a new window, go to the next or previous window | `Ctrl+B`, then `c`, `n` or `p` |
| Split the screen side by side, or top and bottom | `Ctrl+B`, then `%` or `"` |
| Move between split panes | `Ctrl+B`, then an arrow key |
| List all key bindings | `Ctrl+B`, then `?` (`q` to close the list) |
| End a session | `exit` in the session's last shell |

Three things that catch people out in this lab:

- **A new session doesn't keep variables set outside the session**, such
  as `SYSPW`. That's why the guide asks for the SYS password again inside
  `tmux`. If a `DGMGRL` box stops with `SYSPW: is not set`, run the
  password box in that session.
- **Sessions don't survive a VM reboot or a snapshot revert.** Afterwards,
  `tmux ls` says `no server running`, and any job that was running in
  `tmux`, such as the observer, must be started again.
- **The mouse wheel doesn't scroll by default.** Use `Ctrl+B`, `[`
  instead, or turn on mouse support for the `oracle` user (the setting
  applies to sessions started afterwards):

On **prod**, **prod2** and **obs**:

```bash
oracle$ grep -qx 'set -g mouse on' ~/.tmux.conf 2>/dev/null || echo 'set -g mouse on' >> ~/.tmux.conf
```

### How the guide is organized

1. **Requirements** — host, VM, OS, network and database prerequisites.
2. **Build the VMs** — create and configure `prod` and `prod2` on KVM.
3. **Install Oracle software** — on both servers.
4. **Create the primary database** — `proddb` on `prod`.
5. **Prepare the primary for Data Guard** — archivelog, force logging,
   standby redo logs, Flashback, Oracle Net.
6. **Create the physical standby** — duplicate `proddb` onto `prod2`.
7. **Configure the Data Guard Broker** — create and enable the
   configuration.
8. **Verify** — transport, apply lag, `VALIDATE DATABASE`.
9. **Role changes** — switchover, failover, reinstate, and optional
   Fast-Start Failover.

The [Glossary](#glossary) at the end defines every term used in the guide.

---

## 1. Requirements

Check every item in this section before building anything. Most Data Guard
build failures (RMAN duplicate hangs, `ORA-01017` between servers, a broker
that won't enable, apply lag that never clears) are caused by a missed
requirement, not a wrong command later on.

### 1.1 KVM host

| Item | Minimum | Recommended | Why |
| --- | --- | --- | --- |
| RAM | 72 GB | 96 GB+ | Two 32 GB guests (64 GB) plus the host OS, and 4 GB more for the optional observer VM (section 9.7). Overcommitting memory makes the guests swap, and Oracle with a swapping SGA looks like a hang. |
| CPU | 8 cores / 16 threads, VT-x or AMD-V | 12+ cores | 16 vCPUs in total across the guests. Overcommit is OK for a lab, but redo apply on the standby is CPU-bound during catch-up. |
| Free disk (in `/VM`) | 500 GB | 600 GB+ on SSD/NVMe | Two VMs × (OS + software + datafiles + recovery area). Redo write latency on slow disks shows up directly as commit time and apply lag. |
| Virtualization | Ubuntu packages `qemu-system-x86`, `libvirt-daemon-system`, `libvirt-clients`, `virtinst`, `libosinfo-bin` | — | QEMU/KVM, the libvirt daemon, `virsh`, `virt-install` and `osinfo-query`: used to create and manage the two guests. |
| Host user | A member of the `libvirt` group, with `LIBVIRT_DEFAULT_URI=qemu:///system` | — | Lets you run `virsh` and `virt-install` as yourself, without `sudo`, against the host's system-wide libvirt (section 2). |
| Network | One libvirt network for 192.168.200.0/24 | NAT or routed, with DHCP turned off or with static reservations | Both VMs must keep the same address forever. Listener entries, `tnsnames.ora` and the broker all depend on it. |

If they aren't installed yet, install them once. This, and adding your
user to the `libvirt` group, are the only host steps that need `sudo`;
log out and back in afterwards so the group membership takes effect:

On the **KVM host**:

```bash
host$ sudo apt update
host$ sudo apt install qemu-system-x86 libvirt-daemon-system libvirt-clients virtinst libosinfo-bin
host$ sudo usermod -aG libvirt $USER
```

Verify on the **KVM host**:

```bash
host$ grep -cE 'vmx|svm' /proc/cpuinfo        # > 0 = hardware virtualization present
host$ free -g                                  # total RAM
host$ grep -owE 'constant_tsc|nonstop_tsc' /proc/cpuinfo | sort -u   # both listed = stable TSC (needed for requirement 1.3)
host$ virt-host-validate qemu                  # all checks PASS (IOMMU WARN is fine)
host$ id -nG | grep -w libvirt                 # your user is in the libvirt group
host$ virsh uri                                # qemu:///system (see section 2)
host$ virsh net-list --all                     # the lab network exists and is active
host$ df -h /VM                                # free space for the VM disks (df -h / if /VM doesn't exist yet)
```

### 1.2 Virtual machines (each server)

| Item | `prod.dg.lab` | `prod2.dg.lab` |
| --- | --- | --- |
| Role | Primary | Physical standby |
| IP address | 192.168.200.11 | 192.168.200.12 |
| vCPU / RAM / swap | 8 / 32 GB / 16 GB | 8 / 32 GB / 16 GB |
| OS | Oracle Linux 9.2 or later with UEK 7 (9.6 or later with UEK 8 from RU 23.26.2); use the latest update | same |
| Disk 1: OS (`/`) | 50 GB | 50 GB |
| Disk 2: software (`/u01`) | 50 GB | 50 GB |
| Disk 3: datafiles (`/u02/oradata`) | 100 GB | 100 GB |
| Disk 4: recovery area (`/u03/fra`) | 100 GB | 100 GB |

**Why identical VMs:** the standby has to be able to take over the primary's
workload after a role change. A smaller standby works fine until the day you
actually fail over to it.

**Why separate disks:** putting archived redo logs and Flashback logs in
their own recovery area means a full recovery area can't fill the datafile
filesystem, and the reverse. A full recovery area is the most common reason
a lab primary stops (`ORA-00257` / `ORA-19809`).

Verify (both servers):

On **prod** and **prod2**:

```bash
oracle$ cat /etc/oracle-release                  # Oracle Linux Server release 9.x
oracle$ uname -r                                 # ...el9uek... = UEK kernel
oracle$ nproc; free -g; swapon --show            # 8 CPUs, ~32 GB RAM, 16 GB swap
oracle$ df -h /u01 /u02/oradata /u03/fra         # all three mounted with the sizes above
```

### 1.3 Operating system configuration (both servers)

| Requirement | How | Why |
| --- | --- | --- |
| Oracle preinstall package | `dnf install oracle-ai-database-preinstall-26ai` (the 26ai name in the Installation Guide for Linux, for Oracle Linux 8, 9 and 10) | Creates the `oracle` user and its groups and sets kernel parameters and shell limits. Doing this by hand is where subtle differences between the two servers creep in. |
| `oracle` in the `wheel` group | `usermod -aG wheel oracle` (section 2.5, step 1) | On Oracle Linux, `/etc/sudoers` lets members of `wheel` run any command with `sudo`. The `oracle` user then does all the administration, and `sudo` logs each privileged command. |
| `bash-completion` package | `dnf install bash-completion` when the package is missing | Tab completes commands, options and file names, for example for `systemctl`, `dnf` and `firewall-cmd`. A minimal install doesn't always include the package. |
| Same `oracle` UID/GID on both | Check `id oracle` on both servers | Keeps file ownership the same if you ever copy files or share storage between them. |
| Name resolution | `/etc/hosts` on both servers lists both servers' FQDN and short name | Redo transport and the broker connect by hostname. If DNS is missing or wrong, you get `ORA-12154`/`ORA-12545`, and the error appears on only one side. |
| Fixed hostname | `hostnamectl set-hostname prod.dg.lab` (and `prod2.dg.lab` on the standby) | The listener and the database record the hostname. If it changes, static registration breaks. |
| Time sync | `chronyd` enabled and synchronized | Apply lag and transport lag are computed from timestamps. Clock drift shows up as phantom lag and confuses Fast-Start Failover. |
| Firewall | `firewall-cmd --permanent --add-port=1521/tcp && firewall-cmd --reload` | Redo transport, RMAN duplicate, the broker and the observer all go through the listener on port 1521. |
| HugePages | `vm.nr_hugepages = 8250` in `/etc/sysctl.d/99-oracle-hugepages.conf` | A 16 GB SGA needs 8192 × 2 MB pages, plus a little extra. Without HugePages, the page tables for a 16 GB SGA waste memory on a 32 GB VM and add CPU overhead. |
| Transparent HugePages off | `transparent_hugepage=never` on the kernel command line | Oracle recommends it. THP causes latency spikes and memory fragmentation for the SGA. |
| Clock source `tsc` | `clocksource=tsc tsc=reliable` on the kernel command line | Oracle reads the time constantly (for timing statistics, waits and timeouts). The CPU's time stamp counter (TSC) is the cheapest clock to read, and the installer's prerequisite check expects it (`PRVE-10350`). KVM guests use `kvm-clock` by default. `tsc=reliable` stops the guest kernel from switching away from the TSC because a VM's TSC looks unsteady to it. Use it only on a host whose CPU has a stable TSC (section 1.1). |
| SELinux | Either `enforcing` (default) or `permissive`, but the same on both servers | The database runs under enforcing on OL9. Keeping both servers the same avoids failures that happen on one side only. |

**Memory budget warning:** SGA 16 GB (in HugePages, never swapped) +
`PGA_AGGREGATE_LIMIT` 8 GB = 24 GB of a 32 GB VM (75%). That leaves about
8 GB for the OS page cache, the listener, server processes and RMAN —
enough for the lab. Don't push the SGA higher without adding RAM: if the
SGA plus the PGA limit approaches total memory, the VM starts swapping
under load. If you change the SGA, set `vm.nr_hugepages` to
(SGA in MB / 2) + about 50.

Verify (both servers):

On **prod** and **prod2**:

```bash
oracle$ id                                                # same uid/gid on both; groups include wheel
oracle$ rpm -q bash-completion                           # bash-completion-<version>
oracle$ getent hosts prod.dg.lab prod2.dg.lab             # both resolve to .11 / .12
oracle$ ping -c2 prod2.dg.lab                             # run on prod; reverse on prod2
oracle$ chronyc tracking | grep -E 'Leap|System time'     # Leap status: Normal
oracle$ sudo firewall-cmd --list-ports                    # contains 1521/tcp
oracle$ grep -i huge /proc/meminfo                        # HugePages_Total: 8250
oracle$ cat /sys/kernel/mm/transparent_hugepage/enabled   # [never]
oracle$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource   # tsc
oracle$ getenforce
```

### 1.4 Oracle software (both servers)

| Requirement | Value | Why |
| --- | --- | --- |
| Edition | Enterprise Edition | Data Guard isn't available in Standard Edition 2. |
| Release | Oracle AI Database 26ai, **the same RU (23.26.x) on both servers** | Redo apply requires matching binaries. A standby on a different RU can fail to apply redo or behave unpredictably after a switchover. |
| `ORACLE_BASE` | `/u01/app/oracle` | Same path on both servers |
| `ORACLE_HOME` | `/u01/app/oracle/product/26ai/dbhome_1` | **Same path on both servers.** Init parameters, the password file location and the broker all assume it. |
| Installation | Software only on `prod2`. No database is created there. | RMAN `DUPLICATE` builds the standby database. Running DBCA on the standby just creates something you have to delete. |

Verify (both servers):

On **prod** and **prod2**:

```bash
oracle$ $ORACLE_HOME/OPatch/opatch lspatches   # identical output on prod and prod2
oracle$ sqlplus -v                             # identical version string
```

### 1.5 Database requirements

These are configured in sections 4–6. They are listed here so you know up
front what the primary must have before a standby can exist.

| Requirement | Lab value | Why |
| --- | --- | --- |
| `DB_NAME` | `proddb` on both | A physical standby is the same database. `DB_NAME` and DBID must match. |
| `DB_UNIQUE_NAME` | `proddb` (prod), `proddb_stby` (prod2) | The broker, `LOG_ARCHIVE_CONFIG` and redo transport tell the two databases apart by this name. If they're the same, nothing can route redo. |
| `ARCHIVELOG` mode | On | Redo is only kept and shipped if it's archived. |
| `FORCE LOGGING` | On | Stops `NOLOGGING` operations from creating changes that never reach the standby (they show up later as `ORA-01578`/`ORA-26040` on the standby). |
| Flashback Database | On, on both | Lets you reinstate the old primary after a failover without rebuilding it. Also lets you undo logical mistakes on either side. |
| Standby redo logs | Same size as the online redo logs; at least as many groups as the online redo log per thread (this lab adds one more); on **both** servers | Needed for real-time apply and `SYNC` transport. Creating them on the primary too means it's ready to become a standby after a switchover. |
| Password file | Copied from primary to standby (same file; don't re-create it) | Redo transport authenticates as `SYS` with the password file. A mismatch gives `ORA-01017` / `ORA-16191`. |
| Recovery area | `DB_RECOVERY_FILE_DEST=/u03/fra`, size about 90 GB | Holds archived logs, Flashback logs and backups, and Data Guard deletes archived logs from it automatically once they're applied. |
| Static listener registration | `proddb_DGMGRL` on prod, `proddb_stby_DGMGRL` on prod2 | RMAN duplicate has to connect to a standby instance that's only in `NOMOUNT`, and the broker has to restart instances during a switchover. Dynamic registration can't do either. |
| `STANDBY_FILE_MANAGEMENT` | `AUTO` | Datafiles added on the primary are created on the standby automatically, so apply doesn't stop. |
| `COMPATIBLE` | Same on both, and never higher on the standby | A mismatch can stop redo apply. |
| CDB / PDB | `proddb` CDB with `pdb1` | Data Guard works at the CDB level. All PDBs are protected together. |

### 1.6 Licensing

This is the usual reading of Oracle's published policies (*Licensing Data
Recovery Environments* and the *Partitioning Policy*), not legal advice.
Your Oracle agreement is what applies, and the rules change, so check the
current documents with Oracle or a licensing specialist before you protect
production data.

- **There's no separate Data Guard license.** Data Guard is a feature of
  Enterprise Edition (EE), and the standby is licensed as Enterprise Edition,
  the same product as the primary. Each server needs its own set of
  Enterprise Edition licenses, counted on that server. The only Data Guard
  item priced separately is the **Active Data Guard** option (below), and
  only if you use it.
- **The standby server needs its own full license.** A standby that receives and applies redo is an installed, running
  database, even if it's never opened. It needs the same edition, license
  metric and options as the primary. There's no "license it only after a
  failover" arrangement for Data Guard.
- **The "10-day rule" doesn't cover Data Guard.** That rule lets an
  unlicensed server run the database for up to 10 separate days a year, but
  only in a **failover cluster with shared storage**, where the second node
  runs the database only after the first one fails. Data Guard standbys,
  scripted (manual) standbys and storage mirroring don't qualify.
- **License the standby at its own size.** Processor licenses are counted
  on the standby server's cores, so a smaller standby needs fewer licenses,
  at the cost of running slower after a role change. On virtual machines,
  Oracle counts every core of the physical host unless the setup is on its
  approved hard-partitioning list (for example, Oracle Linux KVM with pinned
  CPUs). A plain libvirt/KVM host like this lab's usually counts in full.
- **What's included once both servers are licensed for Enterprise
  Edition:** Data Guard (Redo Apply, the broker, switchover, failover,
  Fast-Start Failover), snapshot standby, and RMAN backups taken on the
  standby. None of these needs an extra option. The 26ai *Database
  Licensing Information User Manual* lists "Oracle Data Guard-Redo Apply"
  and "Oracle Data Guard-Snapshot Standby" as included in Enterprise
  Edition and not available in Standard Edition 2.
- **Active Data Guard** is a separately licensed option, needed on the
  primary **and** every standby. It's needed to open the standby read-only
  *while* redo is being applied, and for DML redirection, far sync
  instances, real-time cascading standbys and automatic block repair. The
  licensing manual lists it as an extra-cost option whose license is
  included with Oracle GoldenGate. This guide keeps the standby in
  `MOUNT` during apply, so Active Data Guard isn't needed. Places where an
  Active Data Guard feature would apply are marked.
- **Flashback Database** and **Diagnostics/Tuning Packs** follow your
  normal Enterprise Edition entitlements. In a lab, set
  `CONTROL_MANAGEMENT_PACK_ACCESS` to match what you're licensed for.
- **Ways to lower the cost of DR:** a smaller, fully licensed standby; a
  failover cluster that can use the 10-day rule (one site only, shared
  storage); backups with a tested restore plan (no standby licenses, but
  hours to recover); or a cloud service whose price includes the database
  license and standby.
- **This lab:** building it on your own machines to learn is covered by
  Oracle's developer (OTN) license, which allows non-production
  development, testing and prototyping. The rules above apply once a
  standby protects production data.

### 1.7 Tools used in this guide

| Tool | Runs on | What it's for |
| --- | --- | --- |
| `virt-install`, `virsh` | host | Create, start, stop, snapshot and inspect the VMs and the libvirt network. |
| `dnf` | VMs (`oracle` with `sudo`) | Install the preinstall package and OS updates. |
| `hostnamectl`, `chronyc`, `firewall-cmd`, `sysctl` | VMs (`oracle` with `sudo`) | Set the hostname, time sync, firewall ports and kernel/HugePages settings. |
| `runInstaller` | VMs (`oracle`) | Install the 26ai database software (software-only). |
| `opatch` | VMs (`oracle`) | Confirm both homes have the same RU and patches. |
| `dbca` | prod (`oracle`) | Create the primary database `proddb`. |
| `netca` / hand-edited `listener.ora`, `tnsnames.ora` | both | Configure the listener (including static entries) and connect identifiers. |
| `lsnrctl` | both | Start the listener and confirm that services are registered. |
| `tnsping` | both | Check that each server can reach the other's listener. |
| `orapwd` | prod | Create and manage the password file (which is then copied to prod2). |
| `sqlplus` | both | Set parameters, enable archivelog and force logging, create standby redo logs, query `V$` views. |
| `rman` | prod2 → both | `DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE` to build the standby over the network. |
| `dgmgrl` | either | Create and manage the broker configuration, validate it, switch over, fail over, reinstate, and run the observer. |
| `adrci` / alert log | both | Find the **first** error in time order when something goes wrong. |

---

## 2. Build the VMs

This section creates the lab network and both VMs, then applies all of the
OS requirements from section 1.3. Both VMs are installed from the **same
kickstart file**, with only the hostname and IP address changed.

**Why kickstart and not cloning or clicking through the installer:** a
cloned VM keeps the original's `machine-id`, SSH host keys and (unless you
change it) MAC address, and an install done by hand differs in small ways
you won't notice until something fails on one server only. Installing both
VMs from one kickstart file gives two identical servers and can be repeated
in about ten minutes when you want to rebuild.

The `host$` commands assume an **Ubuntu** KVM host with libvirt (the
packages in section 1.1) and a user in the `libvirt` group. The VMs
themselves run Oracle Linux 9, so the commands inside them (`root#`,
`oracle$`) use Oracle Linux tools such as `dnf`. Members of that group can manage the host's VMs and
networks with `virsh` and `virt-install` as themselves, so the `host$`
commands don't use `sudo`. Only the two optional steps that change files
owned by root (installing a package and editing the host's `/etc/hosts`)
need it.

Point `virsh` and `virt-install` at the system libvirt instance for your
login, once:

On the **KVM host**:

```bash
host$ echo 'export LIBVIRT_DEFAULT_URI=qemu:///system' >> ~/.bashrc
host$ source ~/.bashrc
host$ virsh uri                                # qemu:///system
```

**Why `qemu:///system`:** when a user other than root runs `virsh` or
`virt-install`, they connect by default to `qemu:///session`, a private,
per-user libvirt with its own, separate list of VMs. It can't create a
NAT network such as `dglab`, and VMs created there are invisible to
`root` and don't start with the host. `qemu:///system` is the host's
libvirt, the same one `root` uses; membership of the `libvirt` group is
what allows you to use it without `sudo`.

### 2.1 Create the lab network

The network `dglab` gives the lab its own 192.168.200.0/24 subnet with NAT
to the outside (needed for `dnf`), and has libvirt's DNS answer for both
hostnames. There is **no DHCP**: the kickstart sets static addresses.

On the **KVM host**:

```bash
host$ cat > dglab.xml <<'XML'
<network>
  <name>dglab</name>
  <forward mode='nat'/>
  <bridge name='virbr-dg' stp='on' delay='0'/>
  <domain name='dg.lab' localOnly='yes'/>
  <dns>
    <host ip='192.168.200.11'><hostname>prod.dg.lab</hostname><hostname>prod</hostname></host>
    <host ip='192.168.200.12'><hostname>prod2.dg.lab</hostname><hostname>prod2</hostname></host>
  </dns>
  <ip address='192.168.200.1' netmask='255.255.255.0'/>
</network>
XML
host$ virsh net-define dglab.xml
host$ virsh net-autostart dglab
host$ virsh net-start dglab
```

**Why static addresses and no DHCP:** listener entries, `tnsnames.ora`,
`LOG_ARCHIVE_DEST_n` and the broker all point at these addresses. A DHCP
lease that changes after a host reboot breaks redo transport.

**Why `localOnly='yes'`:** queries for `*.dg.lab` are answered locally and
never forwarded upstream, so a lookup can't leak out or come back with a
wrong answer.

Optionally, add the two servers to the **host's** `/etc/hosts` so you can
`ssh oracle@prod` from the host:

On the **KVM host**:

```bash
host$ grep -qw 'prod\.dg\.lab' /etc/hosts || \
      echo '192.168.200.11 prod.dg.lab prod' | sudo tee -a /etc/hosts
host$ grep -qw 'prod2\.dg\.lab' /etc/hosts || \
      echo '192.168.200.12 prod2.dg.lab prod2' | sudo tee -a /etc/hosts
host$ getent hosts prod.dg.lab prod2.dg.lab   # one line each, .11 and .12
```

Each `grep -qw ... ||` adds its line only if that name isn't in
`/etc/hosts` yet, so running the box twice doesn't create duplicate
entries.

Verify on the **KVM host**:

```bash
host$ virsh net-list --all                # dglab  active  yes (autostart)
host$ ip -4 addr show virbr-dg                 # inet 192.168.200.1/24
```

### 2.2 Get the Oracle Linux 9 installation ISO

Download the latest **Oracle Linux 9 x86_64 full DVD ISO** (for example
`OracleLinux-R9-U<n>-x86_64-dvd.iso`) from Oracle's Oracle Linux ISO
download page.

> **Note: VM files go in `/VM`.** This guide keeps the ISO and every VM
> disk in `/VM` on the host, not in libvirt's default directory,
> `/var/lib/libvirt/images`. `/VM` can be its own file system (for
> example a large SSD), which keeps up to 600 GB of VM disks off
> the host's root file system. If you'd rather use the default location,
> replace `/VM` with `/var/lib/libvirt/images` and the pool name `VM` with
> `default` throughout.

Create a libvirt storage pool named `VM` for the directory `/VM`. Libvirt
creates the directory itself, so this needs no `sudo`:

On the **KVM host**:

```bash
host$ virsh pool-define-as VM dir --target /VM
host$ virsh pool-build VM                     # creates /VM if it doesn't exist
host$ virsh pool-start VM
host$ virsh pool-autostart VM
host$ virsh pool-info VM                      # State: running, Autostart: yes
```

Check the ISO, then copy it into the pool through libvirt:

On the **KVM host**:

```bash
host$ ISO=$(ls ~/Downloads/OracleLinux-R9-U*-x86_64-dvd.iso)
host$ sha256sum "$ISO"                        # compare with the checksum on the download page
host$ cat > ~/OL9-vol.xml <<EOF
<volume>
  <name>OL9.iso</name>
  <capacity unit='bytes'>$(stat -c %s "$ISO")</capacity>
  <target>
    <format type='raw'/>
    <permissions><mode>0644</mode></permissions>
  </target>
</volume>
EOF
host$ virsh vol-create VM ~/OL9-vol.xml
host$ virsh vol-upload --pool VM OL9.iso "$ISO"
host$ virsh vol-list VM                       # OL9.iso  /VM/OL9.iso
host$ ls -l /VM/OL9.iso                       # -rw-r--r--
host$ head -c1 /VM/OL9.iso >/dev/null && echo readable   # readable
```

**Why mode 0644:** `virt-install --location` opens the ISO **as your
Linux user** to copy the installer's kernel and initrd out of it, before
libvirt is involved. A volume made with `virsh vol-create-as` gets mode
0600, and once a VM has used the ISO libvirt may leave it owned by
`libvirt-qemu`. Either way you can no longer read it, and the next
`virt-install` fails with "Could not find an installable distribution".
Libvirt changes the owner when a VM uses the file, but never the mode,
so 0644 keeps the ISO readable for every later install (such as the
observer VM in section 9.7).

**Why a storage pool:** the `qemu` process must be able to read the ISO
and disks. Files in your home directory are often blocked by permissions
or by AppArmor, which gives a confusing "cannot access storage file"
error. `/VM` is owned by root, so you can't copy into it as yourself, but
a pool lets libvirt (which runs as root) create and write the files for
you. When a VM starts, libvirt also hands its files to the
`libvirt-qemu` user that `qemu` runs as on Ubuntu, and adds them to that
VM's own AppArmor profile, so `qemu` is allowed to open them. The VM disks in section 2.4 are created in
the same pool: `virt-install` sees that their paths are inside `/VM` and
asks libvirt to create them.

### 2.3 Write the kickstart file

Generate a hash for the root password. **Don't put a plain-text password
in the file.**

On the **KVM host**:

```bash
host$ openssl passwd -6                       # type the root password twice; copy the $6$... output
```

Create `ks-prod.cfg`, replacing `REPLACE_WITH_HASH` with that output:

On the **KVM host**:

```bash
host$ cat > ks-prod.cfg <<'KS'
# Oracle Data Guard 26ai lab - Oracle Linux 9 kickstart (prod.dg.lab)
text
skipx
firstboot --disable
reboot

lang en_US.UTF-8
keyboard us
timezone Etc/UTC --utc

rootpw --iscrypted REPLACE_WITH_HASH

network --device=link --bootproto=static --ip=192.168.200.11 --netmask=255.255.255.0 --gateway=192.168.200.1 --nameserver=192.168.200.1 --hostname=prod.dg.lab --activate

selinux --enforcing
firewall --enabled --service=ssh --port=1521:tcp
services --enabled=chronyd

# Disks: vda = OS + swap, vdb = /u01, vdc = /u02/oradata, vdd = /u03/fra
ignoredisk --only-use=vda,vdb,vdc,vdd
clearpart --all --initlabel --drives=vda,vdb,vdc,vdd
bootloader --boot-drive=vda --append="transparent_hugepage=never clocksource=tsc tsc=reliable"
reqpart --add-boot
part pv.01 --size=1 --grow --ondisk=vda
volgroup ol pv.01
logvol swap --vgname=ol --name=swap --size=16384
logvol /    --vgname=ol --name=root --size=1 --grow --fstype=xfs
part /u01         --fstype=xfs --size=1 --grow --ondisk=vdb
part /u02/oradata --fstype=xfs --size=1 --grow --ondisk=vdc
part /u03/fra     --fstype=xfs --size=1 --grow --ondisk=vdd

%packages
@^minimal-environment
chrony
bind-utils
net-tools
tar
unzip
wget
vim-enhanced
sysstat
%end
KS
```

Make the `prod2` version by changing only the hostname and the IP address:

On the **KVM host**:

```bash
host$ sed -e 's/prod\.dg\.lab/prod2.dg.lab/g' \
          -e 's/192\.168\.200\.11/192.168.200.12/' ks-prod.cfg > ks-prod2.cfg
host$ diff ks-prod.cfg ks-prod2.cfg           # exactly 2 lines differ: the comment and the network line
```

**Why these choices:**

| Kickstart line | Why |
| --- | --- |
| `rootpw --iscrypted` | Sets the root password for the console login in section 2.5. Oracle Linux 9 doesn't allow `root` to log in over SSH with a password (the `sshd` default is `PermitRootLogin prohibit-password`), so `ssh root@prod.dg.lab` fails with "Permission denied". The guide keeps that default: `root` logs in once on the serial console, and every later login is `oracle` over SSH. |
| `timezone Etc/UTC --utc` | Both servers use the same zone. Mixed time zones make alert-log timestamps hard to line up when you're looking for the *first* error. |
| `firewall ... --port=1521:tcp` | Opens the listener port at install time (requirement 1.3). |
| `services --enabled=chronyd` | Time sync starts at first boot (requirement 1.3). |
| `bootloader --append="transparent_hugepage=never clocksource=tsc tsc=reliable"` | Turns THP off and makes the TSC the clock source from the first boot (requirement 1.3). |
| `logvol swap ... --size=16384` | 16 GB swap, as in the reference layout. |
| One filesystem per data disk | Keeps the recovery area apart from the datafiles (section 1.2). |
| `reqpart --add-boot` | Adds the boot partitions the firmware needs (BIOS or UEFI) plus `/boot`, so the same file works either way. |

Optionally, validate the syntax with `ksvalidator`, from the `pykickstart`
Python package. Install it into a Python virtual environment in your
home directory, which needs no `sudo`:

On the **KVM host**:

```bash
host$ python3 -m venv ~/.venvs/pykickstart
host$ ~/.venvs/pykickstart/bin/pip install pykickstart
host$ ~/.venvs/pykickstart/bin/ksvalidator -v RHEL9 ks-prod.cfg && ~/.venvs/pykickstart/bin/ksvalidator -v RHEL9 ks-prod2.cfg && echo valid   # valid
```

*Why a virtual environment:* Ubuntu (26.04 and later) no longer has a
`pykickstart` package, so `apt install pykickstart` fails with "Unable to
locate package". Ubuntu also blocks `pip install` into the system Python
("externally-managed-environment"), so the package goes into its own
environment instead. `-v RHEL9` checks against the Oracle Linux 9 (RHEL 9)
installer's syntax rather than the newest Fedora's. `ksvalidator` prints
nothing but the "Checking kickstart file" line when a file is valid.

### 2.4 Create and install the VMs

Find the OS variant name your `virt-install` knows:

On the **KVM host**:

```bash
host$ osinfo-query os | grep -iE 'ol9|oraclelinux9'   # use ol9.0 if listed; otherwise rhel9.0
```

Install **prod**:

On the **KVM host**:

```bash
host$ virt-install \
  --name prod \
  --memory 32768 --vcpus 8 --cpu host-passthrough \
  --os-variant ol9.0 \
  --disk path=/VM/prod-os.qcow2,size=50,format=qcow2,bus=virtio,cache=none,io=native \
  --disk path=/VM/prod-u01.qcow2,size=50,format=qcow2,bus=virtio,cache=none,io=native \
  --disk path=/VM/prod-u02.qcow2,size=100,format=qcow2,bus=virtio,cache=none,io=native \
  --disk path=/VM/prod-u03.qcow2,size=100,format=qcow2,bus=virtio,cache=none,io=native \
  --network network=dglab,mac=52:54:00:c8:00:11,model=virtio \
  --location /VM/OL9.iso \
  --initrd-inject ks-prod.cfg \
  --extra-args "inst.ks=file:/ks-prod.cfg console=ttyS0,115200n8" \
  --graphics none --console pty,target_type=serial
```

The installer runs in your terminal and reboots the VM when it finishes.
The console then shows `prod login:`, and **your terminal is still
attached to the VM**: press `Ctrl+]` to detach and get the `host$` prompt
back. You can also detach at any time during the install. Then install
**prod2** the same way, using `prod2` in the name and disk paths,
`mac=...:12` and `ks-prod2.cfg`:

On the **KVM host**:

```bash
host$ virt-install \
  --name prod2 \
  --memory 32768 --vcpus 8 --cpu host-passthrough \
  --os-variant ol9.0 \
  --disk path=/VM/prod2-os.qcow2,size=50,format=qcow2,bus=virtio,cache=none,io=native \
  --disk path=/VM/prod2-u01.qcow2,size=50,format=qcow2,bus=virtio,cache=none,io=native \
  --disk path=/VM/prod2-u02.qcow2,size=100,format=qcow2,bus=virtio,cache=none,io=native \
  --disk path=/VM/prod2-u03.qcow2,size=100,format=qcow2,bus=virtio,cache=none,io=native \
  --network network=dglab,mac=52:54:00:c8:00:12,model=virtio \
  --location /VM/OL9.iso \
  --initrd-inject ks-prod2.cfg \
  --extra-args "inst.ks=file:/ks-prod2.cfg console=ttyS0,115200n8" \
  --graphics none --console pty,target_type=serial
```

When `prod2 login:` appears, press `Ctrl+]` to get back to the host
prompt.

**Why these options:**

| Option | Why |
| --- | --- |
| `--cpu host-passthrough` | The guests see the host's real CPU features. That's faster than a generic model, and the Oracle installer's CPU checks see a real CPU. |
| `bus=virtio,cache=none,io=native` | Paravirtual disks with no host page cache and native async I/O. Redo writes reach the disk without being double-buffered, so commit and apply times are realistic and a host crash can't lose redo the guest thinks was written. |
| Fixed `mac=` | Keeps the interface identity stable across rebuilds and makes it easy to tell which VM is which in `virsh domiflist`. |
| `console=ttyS0` + `--graphics none` | You can watch and drive the install from a plain terminal, and `virsh console` works afterwards. |

Start both VMs if the install left them shut off:

On the **KVM host**:

```bash
host$ for vm in prod prod2; do [ "$(virsh domstate $vm)" = "shut off" ] && virsh start $vm; done
                    # only needed if you pressed Ctrl+] before an install finished; otherwise does nothing
host$ virsh list                              # prod and prod2: running
host$ virsh dominfo prod | grep Autostart     # Autostart: disable
```

**The VMs don't start when the host boots.** Each one takes 32 GB of
RAM, so the lab starts only when you choose to run it, and the host's
memory stays free the rest of the time. After a host reboot, start them
yourself with `virsh start prod; virsh start prod2`, then start the
listeners and databases (section 8.9). The `dglab` network and the `VM`
storage pool are still set to autostart: they use almost no resources,
and the VMs can't start without them. If you set a VM to autostart
earlier, turn it off with `virsh autostart --disable <vm>`.

**Why the start loop:** while `virt-install` is installing, the VM is
set to power off rather than reboot. `virt-install` restarts it only if
you're still attached to the console when the install finishes. If you
detached with `Ctrl+]`, the VM is left shut off.

Verify on the **KVM host**:

```bash
host$ virsh list --all                    # prod and prod2: running
host$ virsh domblklist prod               # vda vdb vdc vdd -> the four prod-*.qcow2 files
host$ ping -c2 prod.dg.lab && ping -c2 prod2.dg.lab
host$ ssh-keyscan -t ed25519 prod.dg.lab 2>/dev/null    # one line "prod.dg.lab ssh-ed25519 AAAA...": sshd answers
host$ ssh-keyscan -t ed25519 prod2.dg.lab 2>/dev/null   # one line "prod2.dg.lab ssh-ed25519 AAAA...": sshd answers
```

*Why `ssh-keyscan` and not `ssh root@...`:* Oracle Linux 9 refuses
password logins over SSH for `root`, and the `oracle` user doesn't exist
yet. `ssh-keyscan` only asks the SSH server for the server's host key, so
a printed key line proves the VM is up and `sshd` is listening, without
logging in.

### 2.5 Configure the OS on both servers

Run **every** step in this section on **prod and on prod2**. Steps that
differ between the two servers say so.

**Step 1: update the OS, install the Oracle preinstall package and
`bash-completion`, and give `oracle` `sudo` rights.** This is the only
step on prod and prod2 that runs as `root`: the `oracle` user doesn't
exist until the preinstall package creates the user. Log in as `root` on the
VM's serial console, using the root password from the kickstart
(section 2.3). SSH as `root` is refused: Oracle Linux 9 doesn't allow
root password logins over SSH.

On the **KVM host**:

```bash
host$ virsh console prod                       # press Enter for "prod login:", log in as root
```

On **prod**:

```bash
root# dnf -y update
root# dnf -y install oracle-ai-database-preinstall-26ai tmux
root# rpm -q bash-completion || dnf -y install bash-completion   # installs the package only if missing
root# usermod -aG wheel oracle
root# id -nG oracle                            # includes wheel
root# passwd oracle                            # set the oracle OS password; sudo asks for this password
root# reboot
```

The console stays attached while prod reboots. Press `Ctrl+]` to get the
`host$` prompt back.

On the **KVM host**:

```bash
host$ virsh console prod2                      # press Enter for "prod2 login:", log in as root
```

On **prod2**:

```bash
root# dnf -y update
root# dnf -y install oracle-ai-database-preinstall-26ai tmux
root# rpm -q bash-completion || dnf -y install bash-completion   # installs the package only if missing
root# usermod -aG wheel oracle
root# id -nG oracle                            # includes wheel
root# passwd oracle                            # set the oracle OS password; sudo asks for this password
root# reboot
```

Press `Ctrl+]` while prod2 reboots to get the `host$` prompt back.

If `virsh console` says "Active console session exists for this
domain", another terminal is still attached to that VM's console (often
the `virt-install` terminal, or a `virt-manager` window open on the VM). Press `Ctrl+]` in that terminal, or take
the console over with `virsh console prod --force`.

*Why the serial console:* the kickstart passes `console=ttyS0` to the
kernel, so the VM's console works in a plain terminal with no graphics.
The console is a local login, so the SSH rule against `root` doesn't
apply.

*Why:* the preinstall package creates `oracle`, `oinstall`, `dba`,
`oper`, `backupdba`, `dgdba`, `kmdba` and `racdba`, and sets the kernel
parameters and the `nofile`/`nproc`/`memlock` limits. Updating first means
both servers run the same UEK kernel and package versions. The reboot
loads the new kernel. `tmux` keeps long jobs (DBCA in section 4, the
RMAN duplicate in section 6) running if your SSH session drops. Both
servers need `tmux`, because the duplicate runs on prod2.

*Why `bash-completion`:* Tab then completes commands, options and file
names, for example for `systemctl`, `dnf` and `firewall-cmd`. A minimal
install may already include the package. `rpm -q` checks first, so `dnf`
runs only when the package is missing. Completion works in each new login
shell.

*Why `wheel`:* on Oracle Linux, `/etc/sudoers` lets members of the
`wheel` group run any command with `sudo`, after typing their own
password. From here on, log in to the VMs as `oracle` only, and start
each command that needs root privileges with `sudo`. The reboot ends the
`root` session; the next `oracle` login picks up the new group.

After the reboot, log in as `oracle`:

On the **KVM host**:

```bash
host$ ssh oracle@prod.dg.lab
```

Check that `sudo` works:

On **prod**:

```bash
oracle$ sudo whoami                            # asks for the oracle password, then prints root
```

Open a second terminal for prod2.

On the **KVM host** (second terminal):

```bash
host$ ssh oracle@prod2.dg.lab
```

On **prod2**:

```bash
oracle$ sudo whoami                            # asks for the oracle password, then prints root
```

**Optional: install extra tools.** None of these is needed for Data Guard.
Install them if you want a more comfortable working environment:

On **prod** and **prod2**:

```bash
oracle$ sudo dnf -y groupinstall base-x
oracle$ sudo dnf -y install mlocate oracle-epel-release-el9
oracle$ sudo updatedb                            # build the locate database once
```

*Why:*

- **`base-x`** installs the X Window System libraries and `xauth`. With
  them you can run graphical Oracle tools (the installer, DBCA, NetCA)
  on the VM and display them on your desktop over `ssh -X oracle@prod`.
  This guide uses silent installs, so you don't need X, but it's useful
  for exploring. It's a large group and adds a few hundred MB.
- **`mlocate`** gives you `locate`, a fast way to find files such as
  `alert_proddb.log` or `tnsnames.ora`. `updatedb` builds its index; after
  that a daily timer keeps it up to date.
- **`oracle-epel-release-el9`** adds the repository configuration for
  Oracle's build of EPEL (Extra Packages for Enterprise Linux), which has
  tools such as `htop` that aren't in the base repositories. It installs
  nothing else by itself. EPEL packages are community packages without
  Oracle Linux support, so install only what you need from it.

**Step 2: add both servers to `/etc/hosts`.**

On **prod** and **prod2**:

```bash
oracle$ sudo tee -a /etc/hosts >/dev/null <<'EOF2'
192.168.200.11  prod.dg.lab   prod
192.168.200.12  prod2.dg.lab  prod2
EOF2
```

*Why `sudo tee` and not `sudo cat >>`:* the shell opens the file named
after `>>` before `sudo` runs, as `oracle`, so `sudo cat >> /etc/hosts`
fails with "Permission denied". `tee` runs under `sudo` and opens the
file as root. `-a` appends instead of overwriting, and `>/dev/null`
hides the copy of the lines that `tee` also prints.

*Why:* libvirt's DNS already resolves these names, but `/etc/hosts` keeps
resolution working even if the `dglab` network or its `dnsmasq` is
restarted. You don't want a name lookup failure to stop redo transport.

**Step 3: configure HugePages for the 16 GB SGA.**

On **prod** and **prod2**:

```bash
oracle$ sudo tee /etc/sysctl.d/99-oracle-hugepages.conf >/dev/null <<'EOF2'
# 16 GB SGA / 2 MB pages = 8192, plus headroom
vm.nr_hugepages = 8250
EOF2
oracle$ sudo sysctl --system
oracle$ grep HugePages_Total /proc/meminfo       # 8250; if lower, reboot so the pages are allocated at boot
```

*Why:* a 16 GB SGA in 4 KB pages needs millions of page-table entries for
each Oracle process. HugePages cut that overhead and can never be swapped
out. If `HugePages_Total` is below 8250 after `sysctl`, memory is already
too fragmented to find enough free 2 MB blocks, and a reboot fixes it.

**Step 4: create the Oracle directories.**

On **prod** and **prod2**:

```bash
oracle$ sudo mkdir -p /u01/app/oracle /u01/app/oraInventory /u02/oradata /u03/fra
oracle$ sudo chown -R oracle:oinstall /u01 /u02 /u03
oracle$ sudo chmod -R 775 /u01 /u02 /u03
```

*Why:* the installer, DBCA and RMAN duplicate all expect these paths to
exist and to be writable by `oracle`, **on both servers**. A missing
`/u02/oradata` on prod2 is a common reason RMAN duplicate fails partway
through.

**Step 5: set up the `oracle` user's environment.** The same box runs
on both servers. It picks `ORACLE_SID` from the server's hostname, so it
matches that server's database `DB_UNIQUE_NAME`: `proddb` on prod,
`proddb_stby` on prod2.

On **prod** and **prod2**:

```bash
oracle$ case "$(hostname -s)" in
  prod)  SID=proddb ;;
  prod2) SID=proddb_stby ;;
  *)     SID= ; echo "Unknown host $(hostname -s): expected prod or prod2" ;;
esac
oracle$ [ -n "$SID" ] && cat >> ~/.bash_profile <<EOF2
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=\$ORACLE_BASE/product/26ai/dbhome_1
export ORACLE_SID=$SID
export PATH=\$ORACLE_HOME/bin:\$ORACLE_HOME/OPatch:\$PATH
export NLS_DATE_FORMAT='YYYY-MM-DD HH24:MI:SS'
umask 022
[ -t 0 ] && stty erase ^H                      # Backspace works in sqlplus, dgmgrl and rman
shopt -s direxpand                             # Tab on \$ORACLE_HOME/... expands it instead of escaping the \$
EOF2
oracle$ grep -E 'ORACLE_(HOME|SID)=' ~/.bash_profile   # prod: ORACLE_SID=proddb; prod2: ORACLE_SID=proddb_stby
```

**Why the here-document isn't quoted this time:** with `<<EOF2`
(no quotes), the shell fills in `$SID` as it writes the file, so each
server gets its own SID. The backslash in `\$ORACLE_BASE`,
`\$ORACLE_HOME` and `\$PATH` keeps those as variables in the file, to be
expanded at each login. Check the `grep` output: `ORACLE_HOME` must show
`$ORACLE_BASE/product/...`, not an empty or already-expanded path. If
the hostname is neither `prod` nor `prod2`, nothing is written.

*Why:* `NLS_DATE_FORMAT` with seconds makes `V$ARCHIVED_LOG`,
`V$DATAGUARD_STATS` and alert-log comparisons readable. A SID that
matches `DB_UNIQUE_NAME` makes it obvious which side you're logged in
to, which helps avoid running a command on the wrong server.

`stty erase ^H` makes Backspace delete a character in `sqlplus`,
`dgmgrl` and `rman`. Without it, if your terminal sends Ctrl+H for
Backspace, those tools print `^H` instead of deleting, because, unlike the
shell, they don't do their own line editing. The `[ -t 0 ]` test runs
`stty` only in an interactive terminal. Without it, `scp` and
`ssh <host> <command>` print "stty: 'standard input': Inappropriate
ioctl for device". If Backspace then prints `^?` instead, your terminal
sends Delete for Backspace: remove the line.

`shopt -s direxpand` fixes Tab completion of paths that start with a
variable. Without it, typing `cd $ORACLE_HOME/net` and pressing Tab
turns the line into `cd \$ORACLE_HOME/network/`: bash escapes the `$`,
so the command then looks for a directory literally named
`$ORACLE_HOME` and fails. With `direxpand`, Tab replaces the variable
with its value (`cd /u01/app/oracle/product/26ai/dbhome_1/network/`),
which works and shows you the real path.

**Step 6 (optional): SSH keys for `oracle` between the servers.**

On **prod** and **prod2**:

```bash
oracle$ ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519
```

On **prod**:

```bash
oracle$ ssh-copy-id oracle@prod2.dg.lab
```

On **prod2**:

```bash
oracle$ ssh-copy-id oracle@prod.dg.lab
```

*Why:* Data Guard doesn't need SSH (it uses Oracle Net), but section 6
copies the password file from prod to prod2. Passwordless `scp` makes that
step, and copying it again later, quick.

### 2.6 Verify both servers

Run this on **prod and on prod2**. Every line must give the expected
result before you continue to section 3.

On **prod** and **prod2**:

```bash
oracle$ hostname -f                                         # prod.dg.lab / prod2.dg.lab
oracle$ ip -4 -br addr                                      # 192.168.200.11 / .12
oracle$ getent hosts prod.dg.lab prod2.dg.lab               # both resolve
oracle$ ping -c2 prod2.dg.lab                               # on prod (use prod.dg.lab on prod2)
oracle$ df -h /u01 /u02/oradata /u03/fra                    # ~50 / ~100 / ~100 GB
oracle$ swapon --show                                       # 16G
oracle$ id                                                  # same uid/gid on both servers; groups include wheel
oracle$ sudo whoami                                         # root
oracle$ rpm -q bash-completion                              # bash-completion-<version>
oracle$ ulimit -l                                           # memlock >= 16896000 KB (large enough for the 16 GB SGA)
oracle$ grep -E 'HugePages_(Total|Free)' /proc/meminfo      # Total 8250, Free 8250 (no database yet)
oracle$ cat /sys/kernel/mm/transparent_hugepage/enabled     # [never]
oracle$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource   # tsc
oracle$ chronyc tracking | grep -E 'Leap status'            # Normal
oracle$ sudo firewall-cmd --list-ports                      # 1521/tcp
oracle$ getenforce                                          # Enforcing (same on both)
oracle$ ls -ld /u01/app/oracle /u02/oradata /u03/fra        # owned by oracle:oinstall
oracle$ echo $ORACLE_SID                                    # proddb / proddb_stby
```

**Why check `memlock`:** if the `oracle` user can't lock at least the size
of the SGA, the database ignores HugePages without any error and allocates
the SGA in 4 KB pages. Everything still works, but it's slower and uses
more memory, and you won't know why.

### 2.7 Take a snapshot of the clean OS

Shut down both VMs, snapshot them, and start them again:

On the **KVM host**:

```bash
host$ virsh shutdown prod; virsh shutdown prod2
host$ for vm in prod prod2; do until [ "$(virsh domstate $vm)" = "shut off" ]; do sleep 5; done; done   # returns when both are shut off
host$ virsh snapshot-create-as prod  os-ready "OL9 configured, no Oracle software"
host$ virsh snapshot-create-as prod2 os-ready "OL9 configured, no Oracle software"
host$ virsh start prod; virsh start prod2
```

**Why the wait loop:** `virsh shutdown` only *asks* the guest to shut
down and returns at once. The loop holds the box until each VM reports
`shut off`, so the snapshot is taken of a stopped VM. If you paste the
commands without waiting, `snapshot-create-as` snapshots the VM while it's
still running (in the middle of shutting down), and `virsh start` then
fails with `error: Domain is already active`.

*Why:* if the software install or database creation goes wrong, you can
go back to a clean, verified OS in seconds instead of reinstalling:

On the **KVM host**:

```bash
host$ virsh snapshot-revert prod os-ready     # (VM must be shut off)
```

Verify on the **KVM host**:

```bash
host$ virsh snapshot-list prod                # os-ready
host$ virsh snapshot-list prod2               # os-ready
```

Expected output, for each VM (your creation time will differ):

```text
 Name       Creation Time               State
-------------------------------------------------
 os-ready   2026-12-06 11:15:44 -0700   shutoff
```

What to look for:

- `os-ready` is listed for **both** VMs.
- `State` is `shutoff`. This is the state the VM was in when the snapshot
  was taken, not its state now. `shutoff` means the wait loop did its job
  and the snapshot is of a cleanly stopped VM. If it says `running`, the
  snapshot was taken mid-shutdown: delete it with
  `virsh snapshot-delete <vm> os-ready` and take it again with the box
  above.
- Later sections add more snapshots (`sw-ready`, `db-created`,
  `standby-built` and `dg-working`), so the list grows as you go.

Both servers are now ready for the Oracle software install in section 3.

---

## 3. Install the Oracle software

Install the Oracle AI Database 26ai Enterprise Edition software,
**software only**, on **both** servers. No database is created in this
section. The primary is created in section 4 and the standby is built by
RMAN in section 6.

The install is identical on both servers and the two can run at the same
time. Every step below says where it runs.

**Why software-only on both servers:** the standby must run the *same
binaries* as the primary (requirement 1.4). Installing both homes the same
way, from the same image, with the same RU and the same response file, is
the simplest way to guarantee that. A database created on prod2 by DBCA
would only have to be deleted before RMAN could build the standby.

**Why no Grid Infrastructure:** this lab runs single-instance databases on
filesystems. The broker can restart instances itself during role changes
(using the static listener entries from section 5), so Oracle Restart isn't
needed. Add it later if you want automatic startup through Clusterware.

### 3.1 Download the software (host)

From Oracle Software Delivery Cloud or Oracle's database download page
(you'll need an Oracle account and must accept the license yourself),
download to the KVM host:

| File | What it is |
| --- | --- |
| Oracle AI Database 26ai for Linux x86-64, **Enterprise Edition** image zip (`LINUX.X64_23xxxxx_db_home.zip` or similar) | The database home. It's an "image" install: you unzip it straight into `ORACLE_HOME`. |
| Latest **OPatch** for 26ai, RU 23.26.x (patch 6880880) | The patching tool. The copy inside the image is often older than what new RUs need. |
| *(Optional)* The latest **Database RU** for 23.26.x | Only if it's newer than the RU built into the image. Applied during install with `-applyRU`. |

**The lab in this guide was built from the Database Release Update Gold
Image 23.26.4.0.0, patch 40014644** (`p40014644_*.zip` from My Oracle
Support), used as `<DB_ZIP>`, the database home image. A gold image is a
database home image with the RU already applied, so the lab needed no
separate RU download and no `-applyRU`. If you use a newer gold image or
RU, the steps are the same, but version numbers in command output will
differ.

Note the exact file names. The commands below use `<DB_ZIP>`,
`<OPATCH_ZIP>` and `<RU_ZIP>` for them.

Verify on the **KVM host**:

```bash
host$ ls -lh <DB_ZIP> <OPATCH_ZIP>            # sizes match the download page
host$ sha256sum <DB_ZIP> <OPATCH_ZIP>         # match the checksums on the download page
```

**Why check checksums:** a truncated zip unpacks without complaint and then
fails halfway through `runInstaller` or `root.sh` with errors that point at
everything except the download.

### 3.2 Copy the software to both servers

On **prod** and **prod2**:

```bash
oracle$ mkdir -p /u01/stage                    # on prod and on prod2
```

On the **KVM host**:

```bash
host$ scp <DB_ZIP> <OPATCH_ZIP> oracle@prod.dg.lab:/u01/stage/
host$ scp <DB_ZIP> <OPATCH_ZIP> oracle@prod2.dg.lab:/u01/stage/
```

If you downloaded an RU, copy `<RU_ZIP>` to both servers as well.

Verify (on prod and on prod2):

On **prod** and **prod2**:

```bash
oracle$ sha256sum /u01/stage/*.zip              # same values as on the host
```

### 3.3 Unzip the image into ORACLE_HOME (both servers)

On **prod** and **prod2**:

```bash
oracle$ echo $ORACLE_HOME                       # /u01/app/oracle/product/26ai/dbhome_1
oracle$ mkdir -p $ORACLE_HOME
oracle$ cd $ORACLE_HOME
oracle$ unzip -q /u01/stage/<DB_ZIP>
```

Replace the bundled OPatch with the latest one:

On **prod** and **prod2**:

```bash
oracle$ mv $ORACLE_HOME/OPatch $ORACLE_HOME/OPatch.orig
oracle$ unzip -q /u01/stage/<OPATCH_ZIP> -d $ORACLE_HOME
oracle$ $ORACLE_HOME/OPatch/opatch version     # the new version, the same on both servers
```

*(Optional)* If you're applying a newer RU, unzip it to a staging
directory now:

On **prod** and **prod2**:

```bash
oracle$ mkdir -p /u01/stage/ru && unzip -q /u01/stage/<RU_ZIP> -d /u01/stage/ru
oracle$ ls /u01/stage/ru                         # note the patch number directory, e.g. /u01/stage/ru/3xxxxxxx
```

*Why unzip as `oracle` into the final path:* an image install can't be
relocated. The home is registered at the path where `runInstaller` runs.
Unzipping as `root`, or to a temporary path and moving it afterwards,
leaves files with the wrong owner or a home the installer refuses.

### 3.4 Write the response file (both servers)

Start from the template that ships with the image, so the parameter names
match your exact release:

On **prod** and **prod2**:

```bash
oracle$ cp $ORACLE_HOME/install/response/db_install.rsp ~/db_swonly.rsp
oracle$ grep -vE '^\s*(#|$)' ~/db_swonly.rsp    # list the parameter names your template uses
```

Set these values. The names below are the 26ai names. If the `grep`
above shows different names, set the matching ones instead.

On **prod** and **prod2**:

```bash
oracle$ cd ~ && sed -i \
  -e "s|^installOption=.*|installOption=INSTALL_DB_SWONLY|" \
  -e "s|^UNIX_GROUP_NAME=.*|UNIX_GROUP_NAME=oinstall|" \
  -e "s|^INVENTORY_LOCATION=.*|INVENTORY_LOCATION=/u01/app/oraInventory|" \
  -e "s|^ORACLE_HOME=.*|ORACLE_HOME=$ORACLE_HOME|" \
  -e "s|^ORACLE_BASE=.*|ORACLE_BASE=$ORACLE_BASE|" \
  -e "s|^installEdition=.*|installEdition=EE|" \
  -e "s|^OSDBA=.*|OSDBA=dba|" \
  -e "s|^OSOPER=.*|OSOPER=oper|" \
  -e "s|^OSBACKUPDBA=.*|OSBACKUPDBA=backupdba|" \
  -e "s|^OSDGDBA=.*|OSDGDBA=dgdba|" \
  -e "s|^OSKMDBA=.*|OSKMDBA=kmdba|" \
  -e "s|^OSRACDBA=.*|OSRACDBA=racdba|" \
  db_swonly.rsp
```

Verify (the output must be the same on both servers):

On **prod** and **prod2**:

```bash
oracle$ grep -E '^(installOption|UNIX_GROUP_NAME|INVENTORY_LOCATION|ORACLE_HOME|ORACLE_BASE|installEdition|OS[A-Z]*DBA|OSOPER)=' ~/db_swonly.rsp
```

You should see **12 lines**, each with the value set above. If a line is
missing, that parameter has a different name in your template. Fix it
before installing, because the installer quietly uses a default for
anything you don't set.

**Why the `dgdba` group:** it's mapped to the `SYSDG` administrative
privilege, which can run Data Guard and broker operations without full
`SYSDBA`. Every group must be set the same way on both servers, because
`SYSDG` and `SYSBACKUP` connections between the servers depend on it.

### 3.5 Run the prerequisite checks (both servers)

**First, check the clock source.** The prerequisite checks fail with
`PRVE-10350` (Current clock source: Expected `tsc`, Found `kvm-clock`)
if the VM isn't using the `tsc` clock source. The kickstart in section
2.3 sets it, but check it before running the checks, and fix it if
needed.

On **prod** and **prod2**:

```bash
oracle$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource     # tsc
```

If it shows `tsc`, go straight to the prerequisite checks below. If it
shows `kvm-clock`, the VM was installed without `clocksource=tsc` on the
kernel command line. Fix it on **each server that shows `kvm-clock`**:

On **prod** and **prod2**:

```bash
oracle$ cat /sys/devices/system/clocksource/clocksource0/available_clocksource   # must include tsc
oracle$ sudo grubby --update-kernel=ALL --args="clocksource=tsc tsc=reliable"
oracle$ sudo reboot
```

After the reboot, verify on the same server:

On **prod** and **prod2**:

```bash
oracle$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource     # tsc
oracle$ sudo grubby --info=DEFAULT | grep args                              # includes clocksource=tsc tsc=reliable
oracle$ sudo dmesg | grep -i 'clocksource\|tsc'                             # "Switched to clocksource tsc"; no "Marking TSC unstable"
```

**Why:** KVM guests use the `kvm-clock` clock source by default. The
check looks for `tsc` because reading the TSC is faster, and Oracle reads
the time very often. The kernel argument makes the change last across
reboots; `tsc=reliable` keeps the guest on the TSC instead of falling
back to `kvm-clock`. Run `grubby` on the VM, not on the KVM host (the
Ubuntu host doesn't have it).

If `tsc` isn't in `available_clocksource`, or the host's CPU doesn't list
both `constant_tsc` and `nonstop_tsc` (section 1.1), stay on `kvm-clock`.
`PRVE-10350` has severity **IGNORABLE**, and this is the one check the
lab may leave failing: the database runs correctly on `kvm-clock`, only
slightly slower at reading the time. The install in 3.6 then reports it
as a warning (`[INS-13014]` ... optional requirements) and continues.

**Then run the prerequisite checks:**

On **prod** and **prod2**:

```bash
oracle$ cd $ORACLE_HOME
oracle$ ./runInstaller -executePrereqs -silent -responseFile ~/db_swonly.rsp
```

The result must be that all checks pass. **Fix every failed check before
continuing. Don't use `-ignorePrereqFailure` to get past it.** Typical
failures and where they're fixed:

| Failed check | Fix |
| --- | --- |
| Kernel parameter / resource limit | The preinstall package isn't installed, or you haven't rebooted since installing it (section 2.5, step 1). |
| Swap size | `swapon --show` must show 16 GB (section 2.3, kickstart `logvol swap`). |
| Missing package | `sudo dnf -y install <package>`, then run the check again. |
| Hostname / `/etc/hosts` | The hostname must resolve to the server's own 192.168.200.x address (section 2.5, step 2). |
| Directory not writable | `/u01` ownership (section 2.5, step 4). |
| `PRVE-10350` Current clock source: Expected `tsc`, Found `kvm-clock` | The clock-source check at the start of this section was skipped or the fix didn't take. Go back to it. |

### 3.6 Install the software (both servers)

Without an RU:

On **prod** and **prod2**:

```bash
oracle$ cd $ORACLE_HOME
oracle$ ./runInstaller -silent -responseFile ~/db_swonly.rsp
```

*(Optional)* With a newer RU, applied before the home is installed:

On **prod** and **prod2**:

```bash
oracle$ cd $ORACLE_HOME
oracle$ ./runInstaller -silent -responseFile ~/db_swonly.rsp -applyRU /u01/stage/ru/<patch_number>
```

The installer prints a few lines and then appears to do nothing for
several minutes while it copies and links the home. Wait for it to print
`Successfully Setup Software` and the list of root scripts.

**Expected warning:** `[WARNING] [INS-32047] The location
(/u01/app/oraInventory) specified for the central inventory is not
empty.` The prerequisite check in 3.5 already wrote its logs into
`/u01/app/oraInventory/logs`, so the directory isn't empty any more. It's
only a warning: the install carries on. Don't delete the directory's
contents to silence it.

When the installer finishes, it lists the root scripts to run. Run them
**with `sudo`, on the same server, in this order** (the scripts must
run as root):

On **prod** and **prod2**:

```bash
oracle$ sudo /u01/app/oraInventory/orainstRoot.sh     # only on the first Oracle install on this server
oracle$ sudo /u01/app/oracle/product/26ai/dbhome_1/root.sh
```

**Why apply the RU during install:** `-applyRU` patches the home before
it's registered and linked, so there's no separate `opatch apply` step to
forget on one of the two servers. Both homes come out at exactly the same
patch level, which is the thing Data Guard needs.

**Why the root scripts matter:** `orainstRoot.sh` sets permissions on the
central inventory and writes `/etc/oraInst.loc`. `root.sh` sets the
setuid bits on the `oracle` binary and creates `/etc/oratab`. If you skip
them, the database starts but some connections fail with `ORA-27140`
/ permission errors, often only for OS users other than `oracle`.

### 3.7 Verify both homes are identical

On **each** server:

On **prod** and **prod2**:

```bash
oracle$ cat /etc/oraInst.loc                    # inventory_loc=/u01/app/oraInventory, inst_group=oinstall
oracle$ ls -l $ORACLE_HOME/bin/oracle            # -rwsr-s--x ... oracle oinstall  (setuid + setgid bits set)
oracle$ sqlplus -v                               # SQL*Plus: Release 23.26.x ... (23.26.4.0.0 in this lab)
oracle$ $ORACLE_HOME/OPatch/opatch lspatches     # list of applied patches
oracle$ $ORACLE_HOME/bin/orabase                 # /u01/app/oracle
```

Then compare the two homes directly, **on prod**:

On **prod**:

```bash
oracle$ diff <($ORACLE_HOME/OPatch/opatch lspatches) \
             <(ssh oracle@prod2.dg.lab 'bash -lc "\$ORACLE_HOME/OPatch/opatch lspatches"') \
        && echo "PATCH LEVELS MATCH"
oracle$ diff <(sqlplus -v) \
             <(ssh oracle@prod2.dg.lab 'bash -lc "sqlplus -v"') \
        && echo "VERSIONS MATCH"
```

(This uses the SSH keys from section 2.5, step 6. Without them, run the
commands on each server and compare the output by eye.)

**Both must print `MATCH`.** If they don't, fix it now, while there's no
database: it's much harder to fix a patch mismatch once redo is shipping
between the servers.

### 3.8 Clean up and snapshot

Keep the zips on the host for rebuilds. Free the space on the VMs:

On **prod** and **prod2**:

```bash
oracle$ rm -rf /u01/stage                        # on prod and on prod2
oracle$ rm -rf $ORACLE_HOME/OPatch.orig
```

Snapshot both VMs so you can go back to "software installed, no database":

On the **KVM host**:

```bash
host$ virsh shutdown prod; virsh shutdown prod2
host$ for vm in prod prod2; do until [ "$(virsh domstate $vm)" = "shut off" ]; do sleep 5; done; done   # returns when both are shut off
host$ virsh snapshot-create-as prod  sw-ready "26ai software installed, no database"
host$ virsh snapshot-create-as prod2 sw-ready "26ai software installed, no database"
host$ virsh start prod; virsh start prod2
```

Verify on the **KVM host**:

```bash
host$ virsh snapshot-list prod              # os-ready, sw-ready
host$ virsh snapshot-list prod2             # os-ready, sw-ready
```

Expected output, for each VM (your creation times will differ):

```text
 Name       Creation Time               State
-------------------------------------------------
 os-ready   2026-12-06 11:15:44 -0700   shutoff
 sw-ready   2026-12-06 12:16:18 -0700   shutoff
```

What to look for: both `os-ready` and `sw-ready` on **both** VMs, each
with `State` `shutoff` (the VM was stopped when the snapshot was taken;
see section 2.7). `sw-ready` is newer than `os-ready`.

Both servers now have identical 26ai homes. Section 4 creates the primary
database `proddb` on prod.

---

## 4. Create the primary database

This section creates the container database `proddb` with one pluggable
database, `pdb1`, on **prod only**. Nothing in this section runs on prod2.

| Setting | Value | Why |
| --- | --- | --- |
| `DB_NAME` / SID / `DB_UNIQUE_NAME` | `proddb` | The standby will share `DB_NAME` and get its own `DB_UNIQUE_NAME` (`proddb_stby`). |
| Container | CDB with one PDB, `pdb1` | Data Guard protects the whole CDB. |
| Storage | Filesystem, Oracle Managed Files in `/u02/oradata` | With OMF on both servers, RMAN duplicate and `STANDBY_FILE_MANAGEMENT=AUTO` create standby datafiles automatically. You never need `DB_FILE_NAME_CONVERT`. |
| Recovery area | `/u03/fra`, 90 GB | Archived logs, Flashback logs and backups, kept apart from the datafiles (section 1.2). |
| Archivelog mode | On, from creation | Redo transport needs it. Turning it on at creation saves a restart later. |
| Memory | SGA 16 GB, PGA target 4 GB, PGA limit 8 GB, `USE_LARGE_PAGES=ONLY` | Fits in the HugePages configured in section 2.5 (see below for why `ONLY`). |
| Online redo logs | 3 groups × 1 GB | Large enough to avoid a log switch every few seconds under load. Standby redo logs (section 5) must be the same size. |
| Character set | `AL32UTF8` / `AL16UTF16` | Oracle's recommended default. The standby inherits it, and it can't be changed easily later. |

### 4.1 Before you start (prod)

On **prod**:

```bash
oracle$ hostname -f                              # prod.dg.lab  <- wrong server? stop here
oracle$ echo $ORACLE_SID $ORACLE_HOME            # proddb /u01/app/oracle/product/26ai/dbhome_1
oracle$ df -h /u02/oradata /u03/fra              # both empty, ~100 GB free
oracle$ grep -E 'HugePages_(Total|Free)' /proc/meminfo   # Total 8250, Free 8250
```

DBCA takes 15–30 minutes. Run DBCA inside `tmux` (installed in section
2.5, step 1) so a dropped SSH session doesn't kill DBCA. The keys you need
are in [Working in `tmux`](#working-in-tmux):

On **prod**:

```bash
oracle$ tmux new -s dbca                         # reattach later with: tmux attach -t dbca
```

### 4.2 Create the database with DBCA (prod)

On **prod**:

```bash
oracle$ dbca -silent -createDatabase \
  -templateName General_Purpose.dbc \
  -gdbName proddb -sid proddb \
  -createAsContainerDatabase true -numberOfPDBs 1 -pdbName pdb1 \
  -databaseConfigType SINGLE \
  -storageType FS -useOMF true \
  -datafileDestination /u02/oradata \
  -recoveryAreaDestination /u03/fra -recoveryAreaSize 92160 \
  -enableArchive true \
  -redoLogFileSize 1024 \
  -characterSet AL32UTF8 -nationalCharacterSet AL16UTF16 \
  -memoryMgmtType AUTO_SGA \
  -initParams "db_unique_name=proddb,sga_target=16G,sga_max_size=16G,pga_aggregate_target=4G,pga_aggregate_limit=8G,use_large_pages=ONLY" \
  -sampleSchema false -emConfiguration NONE
```

DBCA prompts for the `SYS`, `SYSTEM` and PDB admin passwords. Use a
strong `SYS` password and write it down: section 6 needs it to connect
from prod2.

**Why the passwords aren't on the command line:** anything on the command
line is visible in `ps` output to every user on the server and is saved
in your shell history.

**Why `USE_LARGE_PAGES=ONLY`:** with the default (`TRUE`), an instance
that can't get enough HugePages falls back to 4 KB pages without any error
and runs slower. With `ONLY`, it refuses to start (`ORA-27137` in the alert
log), so a HugePages problem shows up immediately instead of as a
mysterious slowdown weeks later. The standby gets the same setting, so the
same check protects it after a role change.

If DBCA fails, look at the **first** error in
`$ORACLE_BASE/cfgtoollogs/dbca/proddb/` (and in the alert log, if the
instance started). Fix that error, delete the partial database with
`dbca -silent -deleteDatabase -sourceDB proddb`, and run DBCA again, or
revert to the `sw-ready` snapshot.

### 4.3 Open the PDB automatically (prod)

DBCA leaves `pdb1` open, so only the open state needs saving.

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
select name, open_mode from v$pdbs;
-- PDB1  READ WRITE
alter pluggable database pdb1 save state;
select con_name, instance_name, state from dba_pdb_saved_states;
-- PDB1  proddb  OPEN
EOF
```

If the query shows `pdb1` as `MOUNTED`, open `pdb1` first, then save the
state:

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter pluggable database pdb1 open;
alter pluggable database pdb1 save state;
EOF
```

`ORA-65019: pluggable database PDB1 already open` from `alter pluggable
database pdb1 open` is harmless: `pdb1` is already open, and the
`save state` line still runs.

**Why:** without a saved state, `pdb1` stays in `MOUNTED` after every
restart of the CDB, and applications connecting to the `pdb1` service get
`ORA-01109` or `ORA-12514`.

### 4.4 Verify the database (prod)

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
col name for a10
col db_unique_name for a15
select name, db_unique_name, cdb, log_mode, open_mode, database_role,
       force_logging, flashback_on
from v$database;
EOF
```

Expected: `PRODDB  proddb  YES  ARCHIVELOG  READ WRITE  PRIMARY  NO  NO`.
(`FORCE_LOGGING` and `FLASHBACK_ON` are turned on in section 5.)

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select con_id, name, open_mode, restricted from v$pdbs;
-- PDB$SEED READ ONLY, PDB1 READ WRITE, RESTRICTED NO

show parameter db_create_file_dest
-- /u02/oradata
show parameter db_recovery_file_dest
-- /u03/fra, size 90G
show parameter sga_target
-- 16G
show parameter pga_aggregate
-- target 4G, limit 8G
show parameter use_large_pages
-- ONLY

select group#, thread#, bytes/1024/1024 mb, members, status from v$log;
-- 3 groups, 1024 MB each

select value from v$nls_parameters where parameter = 'NLS_CHARACTERSET';
-- AL32UTF8
EOF
```

Check the files and memory from the OS:

On **prod**:

```bash
oracle$ ls -l $ORACLE_HOME/dbs/                    # spfileproddb.ora and orapwproddb exist
oracle$ grep -E 'HugePages_(Total|Free|Rsvd)' /proc/meminfo
                                                   # Total 8250; Free about 50-60: the SGA is in HugePages
oracle$ grep -A6 'Large Pages Information' $ORACLE_BASE/diag/rdbms/proddb/proddb/trace/alert_proddb.log | tail -8
                                                   # "Total Shared Global Region in Large Pages = 16 GB (100%)"
oracle$ cat /etc/oratab | grep proddb              # proddb:/u01/app/oracle/product/26ai/dbhome_1:N
```

**Why check the password file now:** `$ORACLE_HOME/dbs/orapwproddb` is the
file section 6 copies to prod2. Redo transport authenticates with it, so
it must exist before you go any further.

### 4.5 Create a test table to watch replication (prod)

A small table that you change on purpose makes it easy to prove, in
section 8, that changes really reach the standby. Its owner, `dgtest`,
is also the ordinary user that section 9.3 connects as to test the
role-based service, so note its password.

On **prod**:

```bash
oracle$ read -rsp 'dgtest password (choose one): ' DGPW; echo
```

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<EOF
set lines 200 pages 100
alter session set container = pdb1;
create user dgtest identified by "${DGPW:?is not set, run the password box first}"
  default tablespace users quota unlimited on users;
grant create session, create table to dgtest;
create table dgtest.heartbeat (id number generated always as identity,
                               ts timestamp default systimestamp,
                               note varchar2(100));
insert into dgtest.heartbeat (note) values ('created on primary');
commit;
select * from dgtest.heartbeat;
EOF
```

### 4.6 Snapshot the primary

Shut the database down cleanly before taking the snapshot:

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter session set container = cdb$root;
shutdown immediate
EOF
```

On the **KVM host**:

```bash
host$ virsh shutdown prod
host$ for vm in prod; do until [ "$(virsh domstate $vm)" = "shut off" ]; do sleep 5; done; done   # returns when prod is shut off
host$ virsh snapshot-create-as prod db-created "proddb created, before Data Guard prep"
host$ virsh start prod
```

Start the database again (this lab doesn't start it at boot):

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
startup
select open_mode from v$database;
-- READ WRITE
select name, open_mode from v$pdbs;
-- PDB1 READ WRITE (saved state)
EOF
```

**Why shut down first:** a snapshot of a running database is only
crash-consistent. Reverting to it forces instance recovery and, in a
multi-disk VM, can capture the disks at slightly different moments. A
clean shutdown gives a snapshot you can trust.

The primary database `proddb` now exists on prod. Section 5 prepares it
for Data Guard: force logging, Flashback Database, standby redo logs,
Data Guard parameters, and the Oracle Net configuration on both servers.

---

## 5. Prepare the primary for Data Guard

This section turns on the database features a primary needs (sections
5.1–5.4, **prod only**) and sets up Oracle Net on **both servers** (5.5–5.7)
so that each server can reach the other's listener, even when the standby
instance is only started in `NOMOUNT`.

| Step | Runs on |
| --- | --- |
| 5.1 Force logging | prod |
| 5.2 Flashback Database | prod |
| 5.3 Standby redo logs | prod |
| 5.4 Data Guard parameters | prod |
| 5.5 Listener with static entries | prod **and** prod2 |
| 5.6 `tnsnames.ora` | prod **and** prod2 |
| 5.7 Start and test the network | prod **and** prod2 |

Start on prod with the database open:

On **prod**:

```bash
oracle$ hostname -f                               # prod.dg.lab
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select db_unique_name, database_role, open_mode from v$database;
-- proddb  PRIMARY  READ WRITE
EOF
```

### 5.1 Turn on force logging (prod)

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter database force logging;
EOF
```

**Why:** some operations (`CREATE TABLE ... NOLOGGING`, direct-path loads,
`ALTER INDEX ... REBUILD NOLOGGING`) can skip writing redo. The standby
only sees redo, so those blocks never reach it. Nothing complains until
someone reads them on the standby, or after a failover, and gets
`ORA-01578` / `ORA-26040`. Force logging overrides `NOLOGGING` for the
whole CDB, including every PDB.

### 5.2 Turn on Flashback Database (prod)

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter system set db_flashback_retention_target = 1440 scope=both;
-- minutes = 24 hours
alter database flashback on;
EOF
```

**Why:** after a failover, the old primary is usually *ahead* of the new
one (it has redo that was never shipped). Flashback lets the broker rewind
it and `REINSTATE` it as a standby in minutes. Without Flashback, you
rebuild it from scratch with RMAN. Flashback logs go in the recovery area
(`/u03/fra`), which is sized for 24 hours of them in this lab.

### 5.3 Add standby redo logs (prod)

Check the online redo log size and number of groups first:

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select thread#, count(*) groups, max(bytes)/1024/1024 mb from v$log group by thread#;
-- thread 1, 3 groups, 1024 MB
EOF
```

Add **one more standby group than online groups**, all **the same size**
(4 × 1 GB):

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter database add standby logfile thread 1 size 1G;
alter database add standby logfile thread 1 size 1G;
alter database add standby logfile thread 1 size 1G;
alter database add standby logfile thread 1 size 1G;
EOF
```

(With OMF, Oracle names and places the files itself, in `/u02/oradata`.)

**Why on the primary:** standby redo logs are only *used* on a standby,
where they receive incoming redo in real time. Creating them here means
(1) RMAN duplicate creates matching ones on prod2 automatically, and
(2) prod is ready to receive redo the moment it becomes a standby after a
switchover.

**Why the same size and one extra group:** redo is written into a
standby log that is at least as large as the online log it came from. If
none is the right size, the standby falls back to archiving whole files
and real-time apply stops. *Data Guard Concepts and Administration*
requires at least as many standby groups as online groups for each
thread. The extra group in this lab is headroom: it gives the standby a
free log while the previous one is still being archived. Redo transport errors
such as `ORA-16086` and "no standby redo logfiles of size ..." messages
come from getting this wrong.

### 5.4 Set the Data Guard parameters (prod)

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
alter system set standby_file_management = AUTO scope=both;
alter system set log_archive_dest_1 =
  'LOCATION=USE_DB_RECOVERY_FILE_DEST VALID_FOR=(ALL_LOGFILES,ALL_ROLES) DB_UNIQUE_NAME=proddb'
  scope=both;
show parameter remote_login_passwordfile
-- must be EXCLUSIVE
EOF
```

| Parameter | Why |
| --- | --- |
| `STANDBY_FILE_MANAGEMENT=AUTO` | When you add a datafile or tablespace on the primary, the standby creates the matching file itself (in its own OMF location). With `MANUAL`, redo apply stops with `ORA-01111`/`ORA-01274` until you fix it by hand. |
| `LOG_ARCHIVE_DEST_1` | Local archiving to the recovery area, valid in **both** roles, so it still works after prod becomes the standby. |
| `REMOTE_LOGIN_PASSWORDFILE=EXCLUSIVE` | Redo transport and remote `SYSDBA`/`SYSDG` connections authenticate with the password file. |

**What you don't set here:** `LOG_ARCHIVE_CONFIG`, `LOG_ARCHIVE_DEST_2`
(the remote destination), `FAL_SERVER` and `DG_BROKER_START`. The Data
Guard broker sets the first three when the configuration is created in
section 7, and expects to own them. Setting them by hand as well is a
common reason `ADD DATABASE` / `ENABLE CONFIGURATION` fails (for example
`ORA-16698`). The broker itself is started in section 7.

Force a log switch to check that archiving to the recovery area works:

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
alter system archive log current;
select name, completion_time from v$archived_log
where dest_id = 1 order by sequence# desc fetch first 2 rows only;
-- newest file is under /u03/fra/PRODDB/archivelog/...
EOF
```

### 5.5 Configure the listener with static entries (prod and prod2)

Each server gets one listener on port 1521 with **static** service
entries. The file differs between the servers.

On **prod**, `$ORACLE_HOME/network/admin/listener.ora`:

```bash
oracle$ cat > $ORACLE_HOME/network/admin/listener.ora <<'EOF2'
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = prod.dg.lab)(PORT = 1521))
    )
  )

SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (GLOBAL_DBNAME = proddb_DGMGRL)
      (ORACLE_HOME = /u01/app/oracle/product/26ai/dbhome_1)
      (SID_NAME = proddb)
    )
    (SID_DESC =
      (GLOBAL_DBNAME = proddb)
      (ORACLE_HOME = /u01/app/oracle/product/26ai/dbhome_1)
      (SID_NAME = proddb)
    )
  )
EOF2
```

On **prod2**, `$ORACLE_HOME/network/admin/listener.ora`:

```bash
oracle$ cat > $ORACLE_HOME/network/admin/listener.ora <<'EOF2'
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = prod2.dg.lab)(PORT = 1521))
    )
  )

SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (GLOBAL_DBNAME = proddb_stby_DGMGRL)
      (ORACLE_HOME = /u01/app/oracle/product/26ai/dbhome_1)
      (SID_NAME = proddb_stby)
    )
    (SID_DESC =
      (GLOBAL_DBNAME = proddb_stby)
      (ORACLE_HOME = /u01/app/oracle/product/26ai/dbhome_1)
      (SID_NAME = proddb_stby)
    )
  )
EOF2
```

**Why static entries:** a database registers its services with the
listener *dynamically*, but only once the instance is running. Twice in
this guide you need to connect to an instance that is **down or only in
`NOMOUNT`**:

- **RMAN duplicate (section 6)** connects to the auxiliary instance on
  prod2 while it's in `NOMOUNT`. A `NOMOUNT` instance's dynamic service
  shows as `BLOCKED`, so the connection is refused with `ORA-12528`.
  The static `proddb_stby` entry lets it in.
- **The broker (sections 7 and 9)** shuts an instance down and starts it
  again during switchover and reinstate. While it's down, nothing is
  registered dynamically. The broker connects through the
  `<db_unique_name>_DGMGRL` static service. Without it, a switchover stops
  partway with `ORA-12514` and you have to start the instance by hand.

**Why the `SID_NAME` and `GLOBAL_DBNAME` must be exact:** `SID_NAME`
must match `ORACLE_SID` on that server (`proddb` / `proddb_stby`),
and `GLOBAL_DBNAME` must be `<DB_UNIQUE_NAME>_DGMGRL`, because that's
the name the broker builds by default. A typo here only shows up during
the first switchover.

### 5.6 Create `tnsnames.ora` (prod and prod2)

This file is **identical on both servers**:

On **prod** and **prod2**:

```bash
oracle$ cat > $ORACLE_HOME/network/admin/tnsnames.ora <<'EOF2'
PRODDB =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = prod.dg.lab)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = proddb)
    )
  )

PRODDB_STBY =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = prod2.dg.lab)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = proddb_stby)
    )
  )

PDB1 =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = prod.dg.lab)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = pdb1)
    )
  )
EOF2
```

**Why identical on both:** after a switchover, each server plays the
other's role, and redo flows the other way. Each server must be able to
reach the other by the same alias. The broker uses `PRODDB` and
`PRODDB_STBY` as each database's `DGConnectIdentifier` in section 7.

**Why `SERVER = DEDICATED`:** RMAN and the broker need dedicated
server connections for administrative work on an instance that isn't open.

Copy it from prod to prod2 so the two files can't drift apart:

On **prod**:

```bash
oracle$ scp $ORACLE_HOME/network/admin/tnsnames.ora prod2.dg.lab:$ORACLE_HOME/network/admin/   # on prod
```

### 5.7 Start the listeners and test the network (prod and prod2)

On **both servers**:

```bash
oracle$ lsnrctl start
oracle$ lsnrctl status
```

Then, on **prod only**, make the running database register with the
listener immediately:

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter system register;
EOF
```

Expected `lsnrctl status` output:

| Server | Service | Status | Meaning |
| --- | --- | --- | --- |
| prod | `proddb_DGMGRL` | `UNKNOWN` | Static entry (`UNKNOWN` is normal for static entries). |
| prod | `proddb` | `UNKNOWN` **and** `READY` | Static entry, plus the running instance's dynamic registration. |
| prod | `pdb1` | `READY` | The PDB's service, registered dynamically. |
| prod2 | `proddb_stby_DGMGRL` | `UNKNOWN` | Static entry. There's no instance yet. |
| prod2 | `proddb_stby` | `UNKNOWN` | Static entry. This is the one RMAN uses in section 6. |

If `pdb1` or the `READY` line for `proddb` is missing on prod, wait a
minute and look again, or run `alter system register` again. If it's still
missing, `LOCAL_LISTENER` doesn't point at this listener (check it with
`show parameter local_listener`).

Test name resolution and reachability **from both servers**:

On **prod** and **prod2**:

```bash
oracle$ tnsping PRODDB          # OK (n msec)
oracle$ tnsping PRODDB_STBY     # OK (n msec)
```

On **prod2**, test a real remote `SYSDBA` connection to the primary. This
checks the listener, the firewall and password-file authentication all
at once:

On **prod2**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo
```

On **prod2**:

```bash
oracle$ sqlplus -s /nolog <<EOF
connect sys/"${SYSPW:?is not set, run the password box first}"@PRODDB as sysdba
set lines 200 pages 100
select db_unique_name, database_role from v\$database;
-- proddb  PRIMARY
EOF
```

**Why test from prod2:** redo transport, RMAN duplicate and the broker
all make exactly this kind of connection *across* the servers. A
connection that only works locally on prod proves nothing about them.

| If you see | It usually means |
| --- | --- |
| `TNS-12541: no listener` | The listener isn't started on the target server, or port 1521 is closed in its firewall (section 2.5). |
| `TNS-12545` / `ORA-12154` | The hostname doesn't resolve on the server you're connecting from (`/etc/hosts`), or there's a typo in `tnsnames.ora`. |
| `ORA-12514` | The listener is up but doesn't know the service. Run `alter system register` on prod, or check the static entries. |
| `ORA-01017` | Wrong `SYS` password, or `REMOTE_LOGIN_PASSWORDFILE` isn't `EXCLUSIVE`. |

### 5.8 Verify the primary is ready for Data Guard (prod)

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select force_logging, flashback_on, log_mode from v$database;
-- YES  YES  ARCHIVELOG

select group#, thread#, bytes/1024/1024 mb, status from v$standby_log;
-- 4 rows, thread 1, 1024 MB each, UNASSIGNED

show parameter standby_file_management
-- AUTO
show parameter log_archive_dest_1
-- LOCATION=USE_DB_RECOVERY_FILE_DEST ... ALL_ROLES ...
show parameter db_flashback_retention_target
-- 1440
show parameter log_archive_config
-- empty (the broker sets it in section 7)
show parameter fal_server
-- empty (the broker sets it in section 7)
EOF
```

On **prod**:

```bash
oracle$ ls -l $ORACLE_HOME/dbs/orapwproddb          # the password file section 6 copies to prod2
```

All of these must match before you start section 6. The most common cause
of a failed RMAN duplicate is a step in this section that was skipped
on one of the two servers, usually the prod2 listener or its static entry.

Section 6 creates the physical standby `proddb_stby` on prod2 with RMAN
`DUPLICATE ... FROM ACTIVE DATABASE`.

---

## 6. Create the physical standby

This section builds the standby database `proddb_stby` on prod2 by copying
the running primary over the network with RMAN
`DUPLICATE TARGET DATABASE FOR STANDBY FROM ACTIVE DATABASE`. There's no
backup to take and no files to copy by hand. The primary stays open and in
use the whole time.

| Step | Runs on |
| --- | --- |
| 6.1 Copy the password file | prod → prod2 |
| 6.2 Create directories | prod2 |
| 6.3 Minimal parameter file | prod2 |
| 6.4 Start the standby instance in `NOMOUNT` | prod2 |
| 6.5 Test both connections | prod2 |
| 6.6 Run the RMAN duplicate | prod2 |
| 6.7 Finish the standby | prod2 |
| 6.8 Verify | prod2 and prod |

**Why run RMAN on prod2:** the auxiliary (new standby) instance is local,
and RMAN's output and log file stay on the server you're building.
Either server would work as long as both connect strings resolve
everywhere (section 5.6).

### 6.1 Copy the password file (prod → prod2)

On **prod**:

```bash
oracle$ scp $ORACLE_HOME/dbs/orapwproddb prod2.dg.lab:$ORACLE_HOME/dbs/orapwproddb_stby
```

On **prod2**:

```bash
oracle$ ls -l $ORACLE_HOME/dbs/orapwproddb_stby     # exists, owned by oracle
oracle$ md5sum $ORACLE_HOME/dbs/orapwproddb_stby    # same checksum as orapwproddb on prod
```

**Why copy it and not create a new one with `orapwd`:** redo transport
authenticates the primary to the standby with the password file, which
holds more than the `SYS` password. A new file with "the same password" is
a *different* file, and transport fails with `ORA-16191` /
`ORA-01017` even though every interactive login works. The file name
must be `orapw<ORACLE_SID>`, so on prod2 it's `orapwproddb_stby`.

### 6.2 Create the directories (prod2)

On **prod2**:

```bash
oracle$ mkdir -p /u01/app/oracle/admin/proddb_stby/adump
oracle$ mkdir -p /u02/oradata/PRODDB_STBY/controlfile
oracle$ mkdir -p /u03/fra/PRODDB_STBY/controlfile
```

**Why:** OMF creates the datafile directories itself, but the control
file paths you set explicitly in 6.6 must already exist, or the duplicate
fails partway through with `ORA-00205`/`ORA-27040`. The `adump` directory
is where the instance writes its few audit files (for example of `SYS`
logins). `$ORACLE_BASE/admin/<db_unique_name>/adump` is the default
location, so creating it is enough: `AUDIT_FILE_DEST` isn't set, because
it's deprecated in 26ai (with unified auditing) and setting it gives
`ORA-32004` at every startup. Without the directory, the instance falls
back to `$ORACLE_HOME/rdbms/audit`.

### 6.3 Create a minimal parameter file (prod2)

On **prod2**:

```bash
oracle$ echo $ORACLE_SID                            # proddb_stby
oracle$ cat > $ORACLE_HOME/dbs/initproddb_stby.ora <<'EOF2'
*.db_name='proddb'
EOF2
```

**Why only `db_name`:** this file is only used to start an empty instance
for RMAN to connect to. RMAN then builds the real `spfile` for the standby
from the primary's spfile (with the changes listed in 6.6) and restarts
the instance with it.

### 6.4 Start the standby instance in NOMOUNT (prod2)

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
startup nomount
-- no spfile yet, so it reads $ORACLE_HOME/dbs/initproddb_stby.ora
EOF
```

On **prod2**:

```bash
oracle$ lsnrctl status | grep -A1 proddb_stby
        # Service "proddb_stby" ... status UNKNOWN (static) and status BLOCKED (dynamic, NOMOUNT)
```

`BLOCKED` is expected. It's the reason the static entry from section 5.5
exists: the listener sends RMAN through the static `UNKNOWN` handler
instead of refusing the connection.

### 6.5 Test both connections (prod2)

On **prod2**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo
```

On **prod2**:

```bash
oracle$ sqlplus -s /nolog <<EOF
connect sys/"${SYSPW:?is not set, run the password box first}"@PRODDB as sysdba
set lines 200 pages 100
select db_unique_name, open_mode from v\$database;
-- proddb  READ WRITE
EOF
oracle$ sqlplus -s /nolog <<EOF
connect sys/"${SYSPW:?is not set, run the password box first}"@PRODDB_STBY as sysdba
set lines 200 pages 100
select instance_name, status from v\$instance;
-- proddb_stby  STARTED
EOF
```

**Both must connect with the same `SYS` password.** If the second one
fails:

| Error | Cause |
| --- | --- |
| `ORA-12528` (instance blocked) | No static `proddb_stby` entry in prod2's `listener.ora`, or the listener wasn't reloaded (`lsnrctl reload`). |
| `ORA-01017` | The password file on prod2 is missing or misnamed (`orapwproddb_stby`), or isn't a copy of the primary's (6.1). |
| `ORA-12514` | A typo in `SERVICE_NAME`/`GLOBAL_DBNAME` between `tnsnames.ora` and `listener.ora`. |

### 6.6 Run the RMAN duplicate (prod2)

Run the duplicate inside `tmux`, as for DBCA ([Working in `tmux`](#working-in-tmux)), and keep a log:

On **prod2**:

```bash
oracle$ tmux new -s dup                          # reattach later with: tmux attach -t dup
```

If the shell says `tmux: command not found`, install `tmux` first on
prod2: `sudo dnf -y install tmux`.

On **prod2**, inside `tmux`:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo
```

On **prod2**, inside `tmux`:

```bash
oracle$ rman <<EOF | tee /home/oracle/dup_proddb_stby.log
connect target sys/${SYSPW}@PRODDB
connect auxiliary sys/${SYSPW}@PRODDB_STBY
run {
  allocate channel p1 type disk;
  allocate channel p2 type disk;
  allocate channel p3 type disk;
  allocate channel p4 type disk;
  allocate auxiliary channel s1 type disk;
  allocate auxiliary channel s2 type disk;
  allocate auxiliary channel s3 type disk;
  allocate auxiliary channel s4 type disk;
  duplicate target database for standby from active database
    using compressed backupset
    spfile
      set db_unique_name='proddb_stby'
      set control_files='/u02/oradata/PRODDB_STBY/controlfile/control01.ctl',
                        '/u03/fra/PRODDB_STBY/controlfile/control02.ctl'
      set db_create_file_dest='/u02/oradata'
      set db_recovery_file_dest='/u03/fra'
      set db_recovery_file_dest_size='90G'
      set log_archive_dest_1='LOCATION=USE_DB_RECOVERY_FILE_DEST VALID_FOR=(ALL_LOGFILES,ALL_ROLES) DB_UNIQUE_NAME=proddb_stby'
      set dispatchers='(PROTOCOL=TCP) (SERVICE=proddb_stbyXDB)'
    nofilenamecheck;
}
EOF
```

RMAN connects to the primary (`target`) and to the `NOMOUNT` instance on
prod2 (`auxiliary`) with the same `SYS` password, then runs the whole
`run { ... }` block. `tee` shows the output and keeps a copy in the log. With this lab's small database, it takes a
few minutes. It ends with `Finished Duplicate Db`.

**`ORA-00313` in prod2's alert log is expected.** Near the end of the
duplicate, RMAN runs `alter database clear logfile group N` for each redo
log group. The standby control file lists log files that don't exist on
prod2 yet, so the alert log shows `ORA-00313: open failed for members of
log group N of thread 1` (sometimes with `ORA-00312` and `ORA-27037`)
before RMAN creates the file. The error is harmless when
`Completed: alter database clear logfile group N` follows for the same
group, and the duplicate ends with `Finished Duplicate Db`.

On **prod2**:

```bash
oracle$ grep -c 'Finished Duplicate Db' /home/oracle/dup_proddb_stby.log    # 1
oracle$ grep -E 'ORA-00313|Completed: alter database clear logfile' \
          $ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/alert_proddb_stby.log | tail -20
                    # every group with ORA-00313 has a "Completed: alter database clear logfile group N" line
```

**Why each line:**

| Clause | Why |
| --- | --- |
| `for standby from active database` | Builds a *standby* (standby control file, same DBID) straight from the running primary's files, sent over Oracle Net. |
| `using compressed backupset` | The auxiliary *pulls* the files as compressed backup sets: less network traffic, and the files can be split across channels. The default (`BASIC`) algorithm is part of Enterprise Edition: the 26ai *Licensing Information User Manual* says RMAN `DEFAULT COMPRESS` doesn't need the Advanced Compression option. The `LOW`, `MEDIUM` and `HIGH` algorithms do. |
| 4 + 4 channels | Parallel streams on both sides. The VMs have 8 vCPUs each. |
| `spfile` | RMAN copies the primary's spfile to prod2 and applies the `set` changes. Everything else (SGA 16 GB, `USE_LARGE_PAGES=ONLY`, `STANDBY_FILE_MANAGEMENT=AUTO`, force logging) is inherited, so the two databases stay configured the same way. |
| `set db_unique_name` | The one parameter that **must** differ (section 1.5). |
| `set control_files` | The primary's control-file names contain its OMF directory `PRODDB`. The standby gets its own, in the directories made in 6.2. |
| `set log_archive_dest_1` | Same as the primary's, but with `DB_UNIQUE_NAME=proddb_stby`. |
| `set dispatchers` | The XDB dispatcher service is named after the database, and the standby needs its own. |
| `nofilenamecheck` | OMF puts datafiles under `/u02/oradata/PRODDB_STBY/...`, so the names differ anyway. This tells RMAN not to stop when a file name *could* collide, which is safe here because the databases are on different servers. |

**HugePages on prod2:** the inherited `USE_LARGE_PAGES=ONLY` means RMAN's
restart of the auxiliary with the real spfile needs 8250 free HugePages
on **prod2**. If it fails with `ORA-27137`, section 2.5 step 3 wasn't done
on prod2.

If the duplicate fails, find the **first** `RMAN-`/`ORA-` error in
`/home/oracle/dup_proddb_stby.log` (later errors are knock-on effects),
then check prod2's alert log at the same time:

On **prod2**:

```bash
oracle$ grep -nE 'RMAN-|ORA-' /home/oracle/dup_proddb_stby.log | head -5
oracle$ tail -50 $ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/alert_proddb_stby.log
```

| First error | Cause and fix |
| --- | --- |
| `ORA-17627` / `ORA-17629` (cannot connect to the remote database server) | The auxiliary on prod2 pulls from the primary by its connect string. `PRODDB` must resolve **on prod2** (5.6), and the reverse is needed on prod. |
| `ORA-27137` | HugePages not configured on prod2 (see above). |
| `ORA-00205` / `ORA-27040` | A control-file directory from 6.2 is missing. |
| `ORA-09925` | The audit directory from 6.2 is missing. |
| `ORA-01017` / `ORA-16191` | Password file not copied from the primary (6.1). |
| `RMAN-05001` (file name conflict) | `nofilenamecheck` is missing from the command. |

To retry after a failure on prod2: `shutdown abort`, delete everything
under `/u02/oradata/PRODDB_STBY/` and `/u03/fra/PRODDB_STBY/` (prod2
only!), re-create the control-file directories, remove
`$ORACLE_HOME/dbs/spfileproddb_stby.ora` if it was created, and start
again from 6.4.

### 6.7 Finish the standby (prod2)

RMAN leaves the standby **mounted** with its new spfile. Redo apply isn't
running yet, and the broker starts it in section 7.

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select db_unique_name, database_role, open_mode, protection_mode from v$database;
-- proddb_stby  PHYSICAL STANDBY  MOUNTED  MAXIMUM PERFORMANCE
EOF
```

Don't turn on Flashback on the standby yet. It's done in section 7.4,
once Redo Apply is running.

**Why not now:** the duplicate copies the primary's datafiles while the
primary keeps changing them, so the new standby's datafiles are still
*inconsistent*: they need redo applied before they match one point in
time. Until then, `alter database flashback on` fails with `ORA-38706` /
`ORA-38788: More standby database recovery is needed`. Redo can't be
applied yet either: the primary doesn't send redo, and the standby can't
fetch it, until the broker configures transport and `FAL_SERVER` in
section 7.

Check the standby redo logs that RMAN created from the primary's:

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select group#, thread#, bytes/1024/1024 mb, status from v$standby_log;
-- 4 rows, thread 1, 1024 MB each
EOF
```

If the query returns no rows, add the standby redo logs the same way as
on the primary (4 × 1 GB, section 5.3). Redo Apply must be stopped while
standby redo logs are added.

**Only if the `v$standby_log` query returned no rows: stop Redo Apply.** At this point Redo Apply isn't running yet, so the
`cancel` statement returns `ORA-16136: Managed Standby Recovery not
active`, which is harmless. The query confirms that no `MRP0` process is
running.

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter database recover managed standby database cancel;
-- Database altered, or ORA-16136 if Redo Apply wasn't running
select name, role, action from v$dataguard_process
where role like 'recovery%' or name like 'MRP%';
-- no rows selected
EOF
```

**Add the standby redo logs** (one more group than the primary's 3 online
groups, all 1 GB):

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter database add standby logfile thread 1 size 1G;
alter database add standby logfile thread 1 size 1G;
alter database add standby logfile thread 1 size 1G;
alter database add standby logfile thread 1 size 1G;
set lines 200 pages 100
select group#, thread#, bytes/1024/1024 mb, status from v$standby_log;
-- 4 rows, thread 1, 1024 MB each, UNASSIGNED
EOF
```

**After section 7 the broker manages Redo Apply.** To add standby redo
logs then, stop and restart Redo Apply in `DGMGRL` instead of with SQL:
`edit database proddb_stby set state='APPLY-OFF';` before adding the
logs, and `edit database proddb_stby set state='APPLY-ON';` afterwards.
A SQL `cancel` behind the broker's back makes the broker report the
standby as inconsistent.

Tidy up the startup files and register the database in `/etc/oratab`:

On **prod2**:

```bash
oracle$ ls -l $ORACLE_HOME/dbs/spfileproddb_stby.ora          # the standby's own spfile from RMAN
oracle$ mv $ORACLE_HOME/dbs/initproddb_stby.ora $ORACLE_HOME/dbs/initproddb_stby.ora.dup
oracle$ grep -q '^proddb_stby:' /etc/oratab || \
        echo 'proddb_stby:/u01/app/oracle/product/26ai/dbhome_1:N' >> /etc/oratab
```

**Why rename the pfile:** `STARTUP` uses the spfile when it exists, but a
leftover one-line `initproddb_stby.ora` is easy to start with by
accident, which gives an instance with default memory and no Data Guard
settings.

### 6.8 Verify the standby (prod2 and prod)

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
show parameter db_name
-- proddb
show parameter db_unique_name
-- proddb_stby
show parameter control_files
-- the two PRODDB_STBY paths from 6.6
show parameter db_create_file_dest
-- /u02/oradata
show parameter standby_file_management
-- AUTO
show parameter use_large_pages
-- ONLY
show parameter sga_target
-- 16G

select dbid, name from v$database;
-- same DBID as the primary (check on prod)
select count(*) from v$datafile;
-- same count as the primary
select name from v$datafile where rownum <= 3;
-- /u02/oradata/PRODDB_STBY/...
select force_logging, flashback_on from v$database;
-- YES  NO   (Flashback is turned on in section 7.4)
EOF
```

On **prod2**:

```bash
oracle$ lsnrctl status | grep -A1 '"proddb_stby'    # proddb_stby now also shows READY (mounted instance)
oracle$ grep -E 'HugePages_(Total|Free)' /proc/meminfo   # Free about 50-60: the SGA is in HugePages
```

On **prod**, compare:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select dbid, name from v$database;
-- same DBID as on prod2
select count(*) from v$datafile;
-- same count as on prod2
EOF
```

**Why the DBID must match:** a physical standby is a copy of *the same*
database. If the DBIDs differ, something other than a standby duplicate
was run, and redo from the primary will never be accepted.

### 6.9 Snapshot both servers

Stop the standby first, then the primary:

On **prod2** (standby):

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
shutdown immediate
EOF
```

On **prod** (primary):

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
shutdown immediate
EOF
```

On the **KVM host**:

```bash
host$ virsh shutdown prod2; virsh shutdown prod
host$ for vm in prod2 prod; do until [ "$(virsh domstate $vm)" = "shut off" ]; do sleep 5; done; done   # returns when both are shut off
host$ virsh snapshot-create-as prod  standby-built "primary ready, standby built, before broker"
host$ virsh snapshot-create-as prod2 standby-built "primary ready, standby built, before broker"
host$ virsh start prod; virsh start prod2
```

Start the databases again: the **primary first**, then the standby, which
only goes to `MOUNT`.

On **prod** and **prod2**, start the listener first (it doesn't start at
boot in this lab):

```bash
oracle$ lsnrctl start
```

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
startup
EOF
```

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
startup mount
EOF
```

**Why the order:** when the broker is running (section 7), a standby
started before its primary simply waits for redo, but starting the primary
first means transport can begin as soon as the standby comes up. Shutting
the standby down first keeps it from logging connection errors while the
primary goes away.

The physical standby `proddb_stby` now exists on prod2, mounted and
identical to the primary as of the duplicate. **No redo is flowing yet.**
Section 7 creates the Data Guard broker configuration, which sets up
redo transport and starts redo apply.

---

## 7. Configure the Data Guard broker

The **Data Guard broker** manages the primary and standby as one
configuration. Each database runs a broker process (`DMON`) that keeps a
copy of the configuration file and talks to the other database. You give
commands in `DGMGRL`, and the broker sets the underlying parameters,
starts and stops redo transport and apply, and carries out role changes.

When the configuration is enabled in this section, the broker:

- sets `LOG_ARCHIVE_CONFIG` on both databases,
- sets `LOG_ARCHIVE_DEST_2` on the primary (redo transport to the standby),
- sets `FAL_SERVER` on the standby (so it can fetch any missing redo),
- starts **redo apply** with real-time apply on the standby.

| Step | Runs on |
| --- | --- |
| 7.1 Start the broker processes | prod **and** prod2 |
| 7.2 Create the configuration | prod (`DGMGRL`) |
| 7.3 Add the standby | prod (`DGMGRL`) |
| 7.4 Enable the configuration, then Flashback on the standby | prod (`DGMGRL`), prod2 |
| 7.5 Check the network setup the broker will use | either (`DGMGRL`) |
| 7.6 Choose the protection mode | either (`DGMGRL`) |
| 7.7 Verify | prod **and** prod2 |

**Rule from here on: use `DGMGRL` (`EDIT DATABASE ... SET PROPERTY`)
to change anything the broker manages.** If you change
`LOG_ARCHIVE_DEST_2`, `LOG_ARCHIVE_CONFIG` or `FAL_SERVER` with
`ALTER SYSTEM`, the broker either overwrites your change or reports the
databases as inconsistent (`ORA-16714`, `ORA-16792`).

Before you start, both databases must be running: prod open and prod2
mounted (end of section 6).

Every `DGMGRL` box is a here-document that connects with the `SYS`
password held in the shell variable `SYSPW` (see
[Conventions](#conventions)). `DGMGRL` has no comment syntax, so expected
results are listed under each box, not inside it.

### 7.1 Start the broker processes (prod and prod2)

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter system set dg_broker_start = true scope=both;
EOF
```

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter system set dg_broker_start = true scope=both;
EOF
```

Verify on **both servers**:

```bash
oracle$ ps -ef | grep -E 'ora_dmon_' | grep -v grep   # ora_dmon_proddb (prod) / ora_dmon_proddb_stby (prod2)
```

**Why both:** each database has its own `DMON` process and its own
copy of the configuration (by default `$ORACLE_HOME/dbs/dr1<db_unique_name>.dat`
and `dr2<db_unique_name>.dat`). A standby whose `DMON` isn't running
can't be added, and `ADD DATABASE` fails with `ORA-16525` / `ORA-16596`.

### 7.2 Create the configuration (prod)

Every `DGMGRL` box connects **with a password**, not with `dgmgrl /`.
Put the `SYS` password in a shell variable first:

On **prod**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo    # once per shell: the DGMGRL boxes below use it
```

**Why use a password:** commands such as `SWITCHOVER`, `VALIDATE` and
`REINSTATE` connect from `DGMGRL` to the *other* database as well. With OS
authentication (`/`), those connections have no credentials to use, and
the command fails halfway through with `ORA-01017`.

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
create configuration dg_lab as
  primary database is proddb
  connect identifier is PRODDB;
EOF
```

**Why `CONNECT IDENTIFIER IS PRODDB`:** this becomes the database's
`DGConnectIdentifier` property, the `tnsnames.ora` alias (section 5.6)
that the *other* database uses to send redo to it after a role change.
It must resolve the same way on both servers.

### 7.3 Add the standby (prod)

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
add database proddb_stby as connect identifier is PRODDB_STBY;
show configuration;
EOF
```

Expected at this point:

```text
Configuration - dg_lab
  Protection Mode: MaxPerformance
  Members:
  proddb      - Primary database
    proddb_stby - Physical standby database
Fast-Start Failover:  Disabled
Configuration Status:
DISABLED
```

`DISABLED` is correct. Nothing is changed until you enable the
configuration.

If `ADD DATABASE` fails:

| Error | Cause |
| --- | --- |
| `ORA-16698` (member has a `LOG_ARCHIVE_DEST_n` parameter set for another member) | `LOG_ARCHIVE_DEST_2` or similar was set by hand on prod or prod2. Clear it with `alter system set log_archive_dest_2='' scope=both;` and retry (section 5.4 explains why you don't set it yourself). |
| `ORA-12514` / `ORA-12541` / `ORA-16625` | `DGMGRL` (on prod) can't reach `PRODDB_STBY`. Recheck the 5.7 tests. |
| `ORA-16525` / `ORA-16596` | `DG_BROKER_START` isn't `TRUE` on prod2 (7.1). |
| `ORA-16642` (DB_UNIQUE_NAME mismatch) | The name after `ADD DATABASE` must be exactly `proddb_stby`. |

### 7.4 Enable the configuration (prod)

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
enable configuration;
EOF
```

Wait 30–60 seconds, then:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
EOF
```

Expected:

```text
Configuration Status:
SUCCESS   (status updated N seconds ago)
```

**Right after enabling, a short-lived `WARNING` is normal**, for example
`ORA-16853: apply lag has exceeded specified threshold` or `ORA-16857:
member disconnected from redo source for longer than specified
threshold`, while the standby catches up on the redo generated since the
duplicate. Wait a minute and run `show configuration` again. If it doesn't
clear within a few minutes, see the table in 7.7.

**What just happened:** the broker set `LOG_ARCHIVE_CONFIG` on both
databases, set `LOG_ARCHIVE_DEST_2` on prod with `SERVICE="PRODDB_STBY"`
and `ASYNC`, set `FAL_SERVER` on prod2, and started Redo Apply on prod2
(the `MRP0` managed recovery process). You can see these in 7.7.

**Now turn on Flashback on the standby.** Once `show configuration`
says `SUCCESS`, redo has been applied and the standby's datafiles are
consistent. On **prod2**:

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter database flashback on;
select flashback_on from v$database;
-- YES
EOF
```

If it fails with `ORA-01153` (an incompatible media recovery is active),
stop Redo Apply, turn Flashback on, and start apply again.

Set the `SYS` password for this shell first (the `DGMGRL` commands below
connect with `SYSPW`):

On **prod2**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo
```

On **prod2**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
edit database proddb_stby set state = 'APPLY-OFF';
EOF
oracle$ sqlplus -s / as sysdba <<'EOF'
alter database flashback on;
select flashback_on from v$database;
-- YES
EOF
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
edit database proddb_stby set state = 'APPLY-ON';
EOF
```

**Why Flashback on the standby too:** after a switchover or failover, this
database *is* the primary. If it then fails, you'll want to reinstate it
the same way (section 5.2).

### 7.5 Check the network setup the broker will use (either server)

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show database proddb      StaticConnectIdentifier;
show database proddb_stby StaticConnectIdentifier;
EOF
```

Each value must contain `SERVICE_NAME=<db_unique_name>_DGMGRL` (or
`proddb_DGMGRL` / `proddb_stby_DGMGRL`) and the right host. That's the
static entry from section 5.5, which the broker uses to restart an instance
during a switchover.

Then let the broker test every connection it will need:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
validate network configuration for all;
validate static connect identifier for all;
EOF
```

Both must report success for every member. These are the cheapest
switchover tests there are: a failure here is a switchover that would
have stopped halfway in section 9.

**Why the static identifier gets its own check:** a missing or
misspelled `_DGMGRL` entry doesn't affect normal operation at all. It
only shows up as `ORA-12514` in the *middle* of the first switchover, when
the old primary is down and the broker can't start it again as a
standby.

### 7.6 Choose the protection mode (either server)

The configuration starts in **Maximum Performance** (`ASYNC` transport).
This guide keeps it that way for the lab. It's the right default when the
network between the two databases isn't guaranteed to be fast.

| Mode | Transport | Commits wait for the standby? | Data loss on failover |
| --- | --- | --- | --- |
| **Maximum Performance** (default) | `ASYNC` | No | Possibly a few seconds of redo |
| **Maximum Availability** | `SYNC` or `FASTSYNC` | Yes, unless the standby is unreachable | None while the standby is in sync |
| **Maximum Protection** | `SYNC` | Yes, always. The primary **shuts down** if no standby acknowledges. | None |

*(Optional)* To try **Maximum Availability**, which is the usual choice
for zero data loss with a standby nearby:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
edit database proddb_stby set property LogXptMode = 'SYNC';
edit database proddb      set property LogXptMode = 'SYNC';
edit configuration set protection mode as MaxAvailability;
show configuration;
EOF
```

What to look for:

- `show configuration`: Protection Mode: MaxAvailability, SUCCESS

**Why set it on both databases:** `LogXptMode` describes how redo is
*sent to* that database. Setting it on `proddb` as well means the mode
stays the same after a switchover, when prod becomes the standby.

**Why not Maximum Protection in a lab:** with a single standby, any
standby outage (a reboot, a snapshot, a paused VM) shuts down the
primary.

To go back to the default:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
edit configuration set protection mode as MaxPerformance;
edit database proddb_stby set property LogXptMode = 'ASYNC';
edit database proddb      set property LogXptMode = 'ASYNC';
EOF
```

### 7.7 Verify (DGMGRL, prod and prod2)

In **DGMGRL**:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration verbose;
show database proddb;
show database proddb_stby;
EOF
```

What to look for:

- `show configuration verbose`: Configuration Status: SUCCESS
- `show database proddb`: Intended State: TRANSPORT-ON, Database Status: SUCCESS
- `show database proddb_stby`: Intended State: APPLY-ON, Transport Lag / Apply Lag: 0 seconds (or a few)

On **prod**, the parameters the broker set:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
show parameter log_archive_config
-- dg_config=(proddb,proddb_stby)
show parameter log_archive_dest_2
-- service="PRODDB_STBY", ASYNC ... db_unique_name="proddb_stby" ...
select dest_id, status, error, gap_status
from v$archive_dest_status where dest_id = 2;
-- 2  VALID  (no error)  NO GAP
EOF
```

**`RESOLVABLE GAP` on the first run is normal.** The primary kept
generating redo while the duplicate ran and before the broker started
transport, so the standby is missing a few archived logs. Gap resolution
fetches the missing logs automatically: prod2 asks prod through
`FAL_SERVER`, and prod sends them. Wait a minute, then check the gap on
prod2 and run the query on prod again.

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
select thread#, low_sequence#, high_sequence# from v$archive_gap;
-- no rows selected (the gap is filled)
EOF
```

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select dest_id, status, error, gap_status
from v$archive_dest_status where dest_id = 2;
-- 2  VALID  (no error)  NO GAP
EOF
```

If `RESOLVABLE GAP` stays for more than a few minutes, look for errors
about the missing sequence numbers in prod2's alert log and in prod's
alert log, and check that `show parameter fal_server` on prod2 shows
`PRODDB`. `UNRESOLVABLE GAP` means a needed archived log no longer exists
on prod (deleted, or not in the recovery area): restore that log on prod
with RMAN, or rebuild the standby (section 6).

On **prod2**, redo apply is running:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
show parameter fal_server
-- PRODDB
select name, role, action from v$dataguard_process
where role like 'recovery%' or name like 'MRP%';
-- MRP0  managed recovery PSBY BG  IDLE (the coordinator)
-- PR00, PR01 ...  recovery logmerger / recovery applier  APPLYING_LOG
select name, value from v$dataguard_stats
where name in ('transport lag','apply lag');
-- both +00 00:00:00 or a few seconds
EOF
```

If the status isn't `SUCCESS`, start with
`show database <name>` for the member that has the error. The **first**
`ORA-` it lists is the one to fix.

| Status / error | Likely cause and fix |
| --- | --- |
| `ORA-16853` apply lag / `ORA-16857` transport lag that doesn't clear | Look at `v$archive_dest_status` on prod (7.7). A non-empty `ERROR` there is the real cause. |
| `ORA-16191` / `ORA-01017` in `v$archive_dest_status.error` | The password files differ. Copy prod's to prod2 again (section 6.1) and wait for the next log switch. |
| `ORA-12541` / `ORA-12514` in the destination error | prod can't reach `PRODDB_STBY`: listener, firewall or `tnsnames.ora` on **prod**. |
| `ORA-16766` Redo Apply is stopped | `edit database proddb_stby set state = 'APPLY-ON';` then read prod2's alert log for why it stopped. |
| `ORA-16714` / `ORA-16792` (property inconsistent) | A broker-managed parameter was changed with `ALTER SYSTEM`. `show database proddb InconsistentLogXptProps` lists redo transport properties that don't match, and `validate database proddb_stby spfile` lists parameter differences. Set the value back through `DGMGRL`. (The older `InconsistentProperties` property isn't in the 26ai broker documentation.) |
| `ORA-16664` / `ORA-16631` (unable to receive the result from a member) | The broker on that database can't be reached: `DG_BROKER_START`, the listener, or the instance is down. |

Redo is now flowing from prod to prod2 and being applied. Section 8
proves it end to end, with log switches, a change on the primary, lag
figures and `VALIDATE DATABASE`, and then takes a snapshot of the working
configuration.

---

## 8. Verify end to end

`show configuration` saying `SUCCESS` means the broker is happy *right
now*. This section proves the parts you'll rely on: that redo really
arrives and is applied, that a real change made on the primary exists on
the standby, that lag recovers after load, that the standby heals a gap
on its own, and that the configuration is ready for a switchover. Then it
sets up archived-log cleanup and snapshots the working lab.

| Step | Proves | Runs on |
| --- | --- | --- |
| 8.1 `VALIDATE DATABASE` | Both databases are ready for role changes | `DGMGRL` |
| 8.2 Log switch test | Redo is shipped and applied | prod, then prod2 |
| 8.3 Commit test | A committed change has been applied (no Active Data Guard needed) | prod, then prod2 |
| 8.4 Snapshot standby test *(optional)* | You can *see* the change on the standby | prod2 (`DGMGRL`) |
| 8.5 Load test | Lag returns to zero after a burst of redo | prod, `DGMGRL` |
| 8.6 Gap test | The standby fetches missing redo by itself | `DGMGRL`, prod, prod2 |
| 8.7 Archived-log cleanup | The recovery area won't fill up | prod **and** prod2 (RMAN) |
| 8.8 Alert logs | No hidden errors | prod **and** prod2 |
| 8.9 Snapshot | You can return to a working configuration | host |

Remember: the `DGMGRL` boxes need `SYSPW` set in the current shell, and
their expected results are listed under each box.

### 8.1 Validate both databases (DGMGRL)

On **prod**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo    # once per shell: the DGMGRL boxes below use it
```

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
validate database proddb;
validate database proddb_stby;
validate database proddb_stby spfile;
validate database proddb_stby strict all;
EOF
```

What to look for:

- `show configuration`: SUCCESS
- `validate database proddb_stby spfile`: parameter differences between the two databases
- `validate database proddb_stby strict all`: new in 26ai: stricter checks (see below)

For `proddb_stby`, look for:

| Line | Expected |
| --- | --- |
| `Ready for Switchover` | `Yes` |
| `Ready for Failover` | `Yes (Primary Running)` |
| `Flashback Database Status` | `On` for both databases |
| Static connect identifier checks | "allows for a connection" for both databases |
| `Standby Apply-Related Information` | `Apply State: Running`, lag 0 or a few seconds |
| Standby redo log check | Enough standby log files of the right size, for both databases |

A note that online redo logs on the standby are **"not cleared"** is
informational. They're cleared automatically during a switchover.

`validate database ... spfile` lists parameters whose values differ.
Expect `db_unique_name`, `control_files`,
`dispatchers` and `log_archive_dest_1` (the ones set in section 6.6),
plus the broker-managed `fal_server`. Anything **else** that differs is
drift. Decide whether it should, and fix it on the database where it's
wrong.

`validate database ... strict all` (new in 26ai) adds stricter checks:
Flashback and force logging on both databases, matching apply and
transport properties, cleared log files, no offline datafiles or PDBs,
and PDB saved state. In this lab the PDB saved state check may warn until
you've saved `pdb1`'s state on prod2 (section 9.2). Treat its other
warnings as things to fix before a switchover.

**Why `VALIDATE` before testing further:** it checks, in one command,
the things that otherwise only fail during a switchover: static
listener entries, standby redo logs on *both* sides, Flashback, and
parameter drift.

### 8.2 Log switch test (prod, then prod2)

On **prod**, switch logs a few times and note the newest sequence:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
alter system archive log current;
alter system archive log current;
alter system archive log current;
select thread#, max(sequence#) last_archived
from v$archived_log where dest_id = 1 group by thread#;
-- e.g. thread 1, 27
EOF
```

On **prod2**, within a few seconds:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select thread#, max(sequence#) last_received
from v$archived_log group by thread#;
-- same number as on prod
select thread#, max(sequence#) last_applied
from v$archived_log where applied = 'YES' group by thread#;
-- same number as on prod (or one less for a moment)
select group#, sequence#, status from v$standby_log where status = 'ACTIVE';
-- one ACTIVE standby log holding the primary's *current* sequence (real-time apply)
EOF
```

**Why look at `v$standby_log`:** an `ACTIVE` standby log with the
primary's current sequence proves **real-time apply**. Redo is applied as
it arrives, not only when a whole log file is archived. If no standby log
is ever `ACTIVE`, the standby redo logs are missing or the wrong size
(section 5.3), and the standby is up to one full log behind at all times.

### 8.3 Commit test: prove a committed change was applied (prod, then prod2)

The standby is `MOUNTED` (no Active Data Guard), so you can't query the
table there. Instead, commit a change on prod, switch logs so the log
that holds the commit is archived and sent, and check that prod2 has
applied that log.

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter session set container = pdb1;
insert into dgtest.heartbeat (note) values ('commit test');
commit;
alter session set container = cdb$root;
alter system archive log current;
select max(sequence#) from v$archived_log where dest_id = 1;
-- e.g. 14, note it
EOF
```

On **prod2**, a few seconds later:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select max(sequence#) from v$archived_log where applied = 'YES';
-- the number noted on prod (or higher)
select name, value from v$dataguard_stats
where name in ('transport lag','apply lag');
-- both +00 00:00:00 or a few seconds
EOF
```

**Why this proves it:** the commit's redo is written to the current
online log. `archive log current` closes that log, archives the log as
sequence N and sends the log to prod2. When prod2 shows sequence N as
applied, the commit's redo has been received **and applied**. This works
on a mounted standby without the Active Data Guard option.
`archive log current` runs in the root container, hence the switch back
to `cdb$root`.

**Why not compare SCNs:** on a mounted 26ai standby,
`v$database.current_scn` can trail the redo that has actually been
applied. This lab saw prod2's `CURRENT_SCN` stay below an SCN noted on
prod **before** the commit, while both lags were 0 and the log holding
the commit was already applied. Log sequence numbers don't have that
problem.

**If prod2's number is lower than the number you noted,** work through
these steps in order.

**Step 1.** Wait about 10 seconds and run the prod2 query again. If the
number now matches, the test has passed.

**Step 2.** If the number is still lower, check apply and the lags. On
**prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
col name for a20
col value for a20
select name, role, action from v$dataguard_process where role like '%recovery%';
select name, value from v$dataguard_stats where name in ('transport lag','apply lag');
EOF
```

What to look for:

- **`PR00`, `PR01` … rows show `APPLYING_LOG`, and `MRP0` shows `IDLE`:**
  apply is running. `MRP0` coordinates Redo Apply, and the `PR0n`
  processes do the applying, so `IDLE` on `MRP0` is normal. If both lags
  are a few seconds or less, repeat step 1.
- **No `MRP0` row:** Redo Apply is stopped. Run
  `DGMGRL> edit database proddb_stby set state='APPLY-ON';` on **prod**,
  and check the prod2 alert log for the error that stopped Redo Apply.
- **Transport lag is high or empty:** redo isn't arriving. Run
  `DGMGRL> show database proddb_stby;` on **prod**, and see Common Issues,
  stage G. A `RESOLVABLE GAP` on prod is covered in section 7.7.

### 8.4 Snapshot standby test: see the row on prod2 (optional)

A **snapshot standby** opens the standby read-write temporarily. Redo
keeps arriving but isn't applied, and when you convert back, Flashback
throws away every change made on it and apply catches up. It's included
in Enterprise Edition and needs Flashback (on since section 7.4).

In `DGMGRL`, on **either server** (prod is simplest, if `SYSPW` is
already set there). It connects to the broker through `PRODDB`, so it
works the same from prod or prod2:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
convert database proddb_stby to snapshot standby;
show configuration;
EOF
```

What to look for:

- `show configuration`: proddb_stby - Snapshot standby database

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select database_role, open_mode from v$database;
-- SNAPSHOT STANDBY  READ WRITE
alter pluggable database pdb1 open;
-- ORA-65019 (already open) is harmless here
alter session set container = pdb1;
select id, ts, note from dgtest.heartbeat order by id;
-- 'created on primary' and 'commit test' rows are there
EOF
```

Convert it back, then **check that apply has resumed** (`DGMGRL`, either
server):

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
convert database proddb_stby to physical standby;
show configuration;
show database proddb_stby;
EOF
```

What to look for:

- `show configuration`: Physical standby, SUCCESS (after a short WARNING)
- `show database proddb_stby`, straight after the conversion: Transport
  Lag of a few minutes and Apply Lag `(unknown)` are normal. The broker
  has just restarted the standby instance, so the broker has no fresh
  lag figures yet, and Redo Apply first has to apply the redo that
  arrived while the database was a snapshot standby.

Wait a few minutes (about 3 in this lab), then check the lags again:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show database proddb_stby;
EOF
```

What to look for:

- Intended State: APPLY-ON, Database Status: SUCCESS
- Transport Lag and Apply Lag: 0 seconds (or a few)

The lags often reach 0 before the status clears. For a few minutes the
output can show both lags at 0 seconds together with Database Status
`WARNING` and these warnings:

- `ORA-16853: apply lag has exceeded specified threshold`
- `ORA-16855: transport lag has exceeded specified threshold`

The warnings describe the lag from just after the conversion. The broker
re-checks the warnings on a periodic health check, so the warnings stay
until the next check. Run the box again every minute until Database
Status is `SUCCESS`.

If Apply Lag is still `(unknown)` or growing after a few minutes, check
Redo Apply on prod2 with the step 2 box in section 8.3.

**Why convert back promptly:** while it's a snapshot standby, the
standby *isn't* protecting you. Redo piles up unapplied, and a failover
would first have to apply all of it.

> With an **Active Data Guard** license, you can instead open the standby
> read-only *while* apply runs (real-time query) and query the table
> directly. This guide doesn't need that, so it doesn't use it.

### 8.5 Load test: watch lag rise and recover (prod and DGMGRL)

Generate a burst of redo on **prod** (about 2–4 GB, a 2 GB table in `pdb1`):

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
alter session set container = pdb1;
drop table if exists dgtest.load_test purge;
-- lets the box be run again
create table dgtest.load_test as
  select level id, rpad('x', 500, 'x') pad from dual connect by level <= 1000000;
insert into dgtest.load_test select * from dgtest.load_test;
commit;
insert into dgtest.load_test select * from dgtest.load_test;
commit;
EOF
```

While that runs, watch the standby from a second `oracle` shell (set
`SYSPW` there first with the `read` command from 7.2). Run this box
several times:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show database proddb_stby;
EOF
```

What to look for:

- `show database proddb_stby`: Transport Lag and Apply Lag stay at 0
  seconds, or rise for a few seconds and return to 0 within a minute of
  the load stopping. Either result is a pass.

**Apply lag often stays at 0 in this lab.** prod2 applies redo with
several parallel processes (`PR01`, `PR02` … in section 8.3) on fast
local disks, so Redo Apply keeps up with the load as fast as prod
generates redo. The lag figures also count whole seconds, so a delay
shorter than one second shows as 0.

**Optional: make apply lag rise on purpose.** Stop Redo Apply, run the
load box again, watch Apply Lag grow while Transport Lag stays near 0,
then start Redo Apply and watch the standby catch up. This shows that
transport and apply are separate, and how fast prod2 works through a
backlog.

Stop Redo Apply:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
edit database proddb_stby set state = 'APPLY-OFF';
EOF
```

Run the first box of this section again (the load box), then run the
`show database proddb_stby` box a few times. What to look for:

- Intended State: APPLY-OFF
- Transport Lag: 0 seconds (or a few): redo still arrives on prod2
- Apply Lag: rises with every run (tens of seconds, then minutes)

Start Redo Apply again:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
edit database proddb_stby set state = 'APPLY-ON';
EOF
```

Run the `show database proddb_stby` box every minute. What to look for:

- Intended State: APPLY-ON
- Apply Lag falls back to 0 seconds as prod2 applies the backlog
- Database Status: `SUCCESS`. As in section 8.4, `ORA-16853` (apply lag)
  warnings can stay for a few minutes after the lag reaches 0.

**Don't leave Redo Apply off.** While Redo Apply is off, the standby falls
behind the primary, and a failover would first have to apply the whole
backlog.

Clean up on **prod**:

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter session set container = pdb1;
drop table dgtest.load_test purge;
EOF
```

**Why test under load:** an idle lab always shows 0 lag. A load
test shows whether this disk and network setup can keep up: transport lag
that grows points at the network or the primary's archiving, and apply lag
that grows points at the standby's disk or CPU.

### 8.6 Gap test: the standby heals itself (DGMGRL, prod and prod2)

Turn redo transport off, generate redo the standby will miss, check that
prod2 is missing logs, then turn transport back on and watch the gap
close.

Turn redo transport off:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
edit database proddb set state = 'TRANSPORT-OFF';
show database proddb;
EOF
```

What to look for:

- `Intended State: TRANSPORT-OFF`. If the output still shows
  `TRANSPORT-ON`, the edit didn't take effect: read the error after the
  `edit` line and don't go on, because the test needs transport off.

Generate three archived logs that prod2 doesn't receive, and note the
last sequence number:

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter system archive log current;
alter system archive log current;
alter system archive log current;
select max(sequence#) from v$archived_log where dest_id = 1;
-- e.g. 20, note it
EOF
```

Check that prod2 is missing those logs:

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
select max(sequence#) from v$archived_log;
-- lower than the number noted on prod (e.g. 17): the gap
EOF
```

Optionally, wait a minute or two and look at the broker's view of the
gap:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show database proddb_stby;
EOF
```

What to look for:

- Transport Lag: grows with each run (a minute or more), and Database
  Status may show `WARNING`.

The broker refreshes the lag figures about once a minute (the
"computed N seconds ago" text shows the age), so a `show database` run
straight after the log switches still shows 0 seconds. The sequence
check on prod2 is the reliable proof of the gap.

Turn redo transport back on:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
edit database proddb set state = 'TRANSPORT-ON';
EOF
```

Within a minute or two, check that the gap has closed:

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
select max(sequence#) from v$archived_log where applied = 'YES';
-- the number noted on prod (or higher)
select thread#, low_sequence#, high_sequence# from v$archive_gap;
-- no rows selected
EOF
```

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select dest_id, status, gap_status from v$archive_dest_status where dest_id = 2;
-- 2  VALID  NO GAP
EOF
```

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
show database proddb_stby;
EOF
```

What to look for:

- `show configuration`: SUCCESS again
- `show database proddb_stby`: Transport Lag and Apply Lag back to 0.
  As in section 8.4, lag warnings can stay for a few minutes after the
  lags reach 0.

**Why this matters:** in real life the network drops, or the standby
is rebooted, and archived logs pile up on the primary. When transport
resumes, the primary sends the missing logs, and the standby can also ask
for them itself through `FAL_SERVER`. This test proves that recovery
works *before* you need it. If the gap doesn't close, look for
`ORA-16401`/`ORA-16055`/`FAL` errors in prod2's alert log.

### 8.7 Set up archived-log cleanup (prod and prod2)

Every log switch leaves an archived log in `/u03/fra` on **both**
servers. If nothing deletes them, the recovery area fills, and the
primary stops (`ORA-00257` / `ORA-19809`) or the standby stops receiving
redo. Tell RMAN when an archived log is safe to delete, and the recovery
area will delete eligible logs by itself when it needs space.

On **prod**:

```bash
oracle$ rman target / <<'EOF'
configure archivelog deletion policy to applied on all standby;
show archivelog deletion policy;
EOF
```

On **prod2**:

```bash
oracle$ rman target / <<'EOF'
configure archivelog deletion policy to applied on all standby;
show archivelog deletion policy;
EOF
```

**Why on both:** each database keeps its own RMAN configuration in its
control file, and after a switchover the roles swap. With this policy,
a log isn't deleted on the primary until every standby has applied it, so
a lagging standby never loses redo it still needs.

Check how full the recovery area is, on **both servers**:

On **prod** and **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select space_limit/1024/1024/1024 limit_gb,
       space_used/1024/1024/1024 used_gb,
       space_reclaimable/1024/1024/1024 reclaimable_gb
from v$recovery_file_dest;
select file_type, percent_space_used, percent_space_reclaimable
from v$recovery_area_usage where percent_space_used > 0;
EOF
```

Used space minus reclaimable space should stay well under the 90 GB
limit. Flashback logs (24 hours) and archived logs are the main users.

**The two lists differ, and that's expected:**

| File type | prod | prod2 | Why |
| --- | --- | --- | --- |
| `REDO LOG`, `ARCHIVED LOG`, `FLASHBACK LOG` | yes | yes | Both databases have redo logs, archive their logs and keep Flashback logs in the recovery area. |
| `CONTROL FILE` | yes | usually not | DBCA (with OMF) created prod's second control file in the recovery area, so it's counted there. On prod2, section 6.6 gave the second control file an explicit name (`control02.ctl`), so the recovery area doesn't count it, even though it sits under `/u03/fra`. |
| `BACKUP PIECE` | yes (tiny) | no | Control file autobackups that RMAN wrote on prod when its structure changed (for example adding the standby redo logs). The duplicate copied the files over the network and wrote no backup pieces on prod2, and no RMAN backup has run there yet. |

Check prod2's control files are both in place with:
`select name from v$controlfile;` (two rows, one under `/u02/oradata`, one
under `/u03/fra`).

> This is cleanup, not backup. Data Guard isn't a backup (see Advantages and disadvantages).
> Schedule RMAN backups in addition, normally on the standby to keep the
> load off the primary.

### 8.8 Check both alert logs (prod and prod2)

On **prod**:

```bash
oracle$ adrci exec="set home diag/rdbms/proddb/proddb; show alert -p \"message_text like '%ORA-%'\" -term" | tail -20
```

On **prod2**:

```bash
oracle$ adrci exec="set home diag/rdbms/proddb_stby/proddb_stby; show alert -p \"message_text like '%ORA-%'\" -term" | tail -20
```

Errors from the tests in this section are expected around the times
you ran the tests. Match each error's timestamp to a test:

| Error | Where | When and why | Harmless when |
| --- | --- | --- | --- |
| `ORA-03113: end-of-file on communication channel` / `ORA-03135: connection lost contact`, in a `tt0n` trace file | prod | The redo transport process (`TT0n`) lost the connection while prod2 restarted: the snapshot conversions in 8.4, or Redo Apply or transport being turned off and on in 8.5 and 8.6. | The errors stop after the restart, and `v$archive_dest_status` for `dest_id = 2` on prod shows `VALID`, no error, `NO GAP`. |
| `ORA-01186`, `ORA-01157`, `ORA-01110` for a temp file (`o1_mf_temp_%u_.tmp`, file numbers 201 and up) | prod2 | The RMAN duplicate doesn't copy temp files, so the control file lists temp files that don't exist yet. The database checks the files when the database opens, here as a snapshot standby in 8.4. | Only temp files are named (`.tmp`, file numbers 201 and up), never a datafile. Oracle creates the temp files when the database opens; a mounted standby doesn't use temp files. |
| `ORA-16037: user requested cancel of managed recovery operation` | prod2 | Redo Apply was stopped on purpose: the snapshot conversion in 8.4, or `APPLY-OFF` in 8.5. | `show database proddb_stby` shows `Intended State: APPLY-ON` afterwards. |
| `ORA-65019: pluggable database PDB1 already open` | prod2 | `alter pluggable database pdb1 open` in 8.4, when the snapshot standby had already opened `pdb1`. | Always. |

Check that transport is healthy now:

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select dest_id, status, error, gap_status
from v$archive_dest_status where dest_id = 2;
-- 2  VALID  (no error)  NO GAP
EOF
```

Anything **else** in either alert log needs explaining, and the oldest
error comes first. See the Common Issues guide.

### 8.9 Final checklist and snapshot

| Check | Where | Command | Expected |
| --- | --- | --- | --- |
| Configuration | `DGMGRL` | `show configuration` | `SUCCESS` |
| Switchover readiness | `DGMGRL` | `validate database proddb_stby` | `Ready for Switchover: Yes` |
| Transport | prod | `v$archive_dest_status` (dest 2) | `VALID`, no error, `NO GAP` |
| Real-time apply | prod2 | `v$standby_log` | One `ACTIVE` log at the primary's current sequence |
| Apply | prod2 | `v$dataguard_stats` | Transport and apply lag about 0 |
| Data reached standby | prod2 | `v$archived_log` applied sequence (8.3) | The sequence archived on prod after the commit |
| Gap healing | `DGMGRL` | 8.6 | `SUCCESS` after `TRANSPORT-ON` |
| Recovery area | both | `v$recovery_file_dest` | Well under the limit; deletion policy set |
| Flashback | both | `v$database.flashback_on` | `YES` |

When every row matches, snapshot the working configuration. Stop the
**standby first**, then the primary:

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
shutdown immediate
EOF
```

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
shutdown immediate
EOF
```

On the **KVM host**:

```bash
host$ virsh shutdown prod2; virsh shutdown prod
host$ for vm in prod2 prod; do until [ "$(virsh domstate $vm)" = "shut off" ]; do sleep 5; done; done   # returns when both are shut off
host$ virsh snapshot-create-as prod  dg-working "Data Guard configured and verified"
host$ virsh snapshot-create-as prod2 dg-working "Data Guard configured and verified"
host$ virsh start prod; virsh start prod2
```

Start the primary, then the standby (the broker restarts transport and
apply on its own).

On **prod** and **prod2**, start the listener first (it doesn't start at
boot in this lab):

```bash
oracle$ lsnrctl start
```

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
startup
EOF
```

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
startup mount
EOF
```

On **prod**, set `SYSPW` again (the restart started a new shell):

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo
```

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
EOF
```

What to look for:

- `show configuration`: SUCCESS within a minute or two

**Why snapshot both VMs together:** the two databases only make sense
as a pair. Reverting just one leaves it at a different point in time from
the other, so the standby either has redo the primary never sent, or is
missing redo the primary has already deleted. Always revert **both** VMs
to the **same** snapshot name.

The Data Guard configuration is now built and proven. Section 9 uses it:
switchover and switchback, failover, reinstating the old primary, and
optionally Fast-Start Failover with an observer.

---

## 9. Role changes

This section does what Data Guard is for: moving the primary role between
the servers. Do the steps in order. Each one leaves the lab in the state
the next one expects, and the section ends with the original roles
restored.

| Step | What happens | Data loss | Old primary afterwards |
| --- | --- | --- | --- |
| 9.2 **Switchover** | Planned role swap, both databases healthy | None | Becomes the standby automatically |
| 9.3 Role-based service | Applications follow the primary | — | — |
| 9.4 **Switchback** | Swap back to the original roles | None | Becomes the standby automatically |
| 9.5 **Failover** | Primary is lost; the standby takes over | None to a few seconds (depends on protection mode) | Disabled; must be reinstated |
| 9.6 **Reinstate** | Old primary rejoins as a standby | — | Standby again |
| 9.7 **Fast-Start Failover** *(optional)* | The observer fails over automatically | Bounded by the lag limit | Reinstated automatically |
| 9.8 Planned maintenance with FSFO | Turn FSFO off first, so the observer doesn't fail over | None | — |

Before **any** role change, start from the `dg-working` state (end of
section 8): prod is primary and open, prod2 is standby and mounted,
`show configuration` says `SUCCESS`.

Remember: the `DGMGRL` boxes need `SYSPW` set in the current shell, and
their expected results are listed under each box. They always connect
with a password, never `dgmgrl /`, because role changes connect to both
databases.

### 9.1 Before every switchover (DGMGRL)

On **prod**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo    # once per shell: the DGMGRL boxes below use it
```

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
validate database proddb_stby;
show database proddb_stby;
EOF
```

What to look for:

- `show configuration`: SUCCESS
- `validate database proddb_stby`: Ready for Switchover: Yes
- `show database proddb_stby`: Apply Lag: 0 seconds (or close)

**Why check first:** a switchover first converts the primary to a
standby, *then* converts the standby to the primary. If anything is wrong
with the target, `VALIDATE` tells you now, while both databases are still
in their normal roles, rather than with the old primary already down.

### 9.2 Switchover: prod2 becomes the primary

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
switchover to proddb_stby;
EOF
```

The broker, in order:

1. converts `proddb` (prod) to a physical standby and shuts it down,
2. converts `proddb_stby` (prod2) to the primary and opens it,
3. restarts `proddb` (prod) in `MOUNT` through its static `proddb_DGMGRL`
   service (section 5.5) and starts redo apply on it,
4. reverses redo transport: prod2 → prod.

It takes one to a few minutes and ends with
`New primary database "proddb_stby" is opening...` and
`Switchover succeeded, new primary is "proddb_stby"`.

Verify on **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
EOF
```

What to look for:

- `show configuration`: proddb_stby - Primary database; proddb - Physical standby database; SUCCESS (a short WARNING while apply catches up is normal)

On **prod2** (the new primary):

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select db_unique_name, database_role, open_mode from v$database;
-- proddb_stby  PRIMARY  READ WRITE
select name, open_mode from v$pdbs;
-- PDB1  READ WRITE   (if MOUNTED, see below)
EOF
```

If `pdb1` is `MOUNTED`, open it and save the state **once** on prod2:

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
alter pluggable database pdb1 open;
alter pluggable database pdb1 save state;
EOF
```

**Why:** a PDB's saved open state is recorded per instance. The one saved
in section 4.3 belongs to instance `proddb`. Saving it once on
`proddb_stby` means `pdb1` opens automatically on prod2 every time it
becomes the primary in the future.

On **prod** (the new standby):

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select db_unique_name, database_role, open_mode from v$database;
-- proddb  PHYSICAL STANDBY  MOUNTED
EOF
```

If the switchover stops partway with `ORA-12514` and a message telling
you to start the old primary yourself, the static `_DGMGRL` listener
entry on prod is missing or misspelled (section 5.5). Start the instance
on prod with `startup mount`, and the broker finishes the job. Then fix
`listener.ora` before the next switchover.

### 9.3 Give applications a role-based service

So far, applications connect to the `PDB1` alias, which only points at
prod. After a switchover, they'd be connecting to a standby. The fix is a
service that **only runs on whichever database is the primary**, plus a
connect string that lists **both** servers.

Do this on the **current primary** (prod2 after 9.2). Because the service
definition and the trigger are stored in the database, they reach the
standby through redo automatically.

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
alter session set container = pdb1;
exec dbms_service.create_service(service_name => 'pdb1_rw', network_name => 'pdb1_rw');
exec dbms_service.start_service('pdb1_rw');

create or replace trigger sys.pdb1_rw_service
  after startup on database
declare
  v_role varchar2(30);
begin
  select database_role into v_role from v$database;
  if v_role = 'PRIMARY' then
    dbms_service.start_service('pdb1_rw');
  end if;
end;
/
EOF
```

Add this alias to `tnsnames.ora` on **both servers** (and on any client).

On **prod** and **prod2**:

```bash
oracle$ grep -q '^PDB1_RW' $ORACLE_HOME/network/admin/tnsnames.ora || \
        cat >> $ORACLE_HOME/network/admin/tnsnames.ora <<'EOF'

PDB1_RW =
  (DESCRIPTION =
    (CONNECT_TIMEOUT = 5)(TRANSPORT_CONNECT_TIMEOUT = 3)
    (RETRY_COUNT = 3)(RETRY_DELAY = 3)
    (ADDRESS_LIST =
      (LOAD_BALANCE = off)(FAILOVER = on)
      (ADDRESS = (PROTOCOL = TCP)(HOST = prod.dg.lab)(PORT = 1521))
      (ADDRESS = (PROTOCOL = TCP)(HOST = prod2.dg.lab)(PORT = 1521))
    )
    (CONNECT_DATA = (SERVER = DEDICATED)(SERVICE_NAME = pdb1_rw))
  )
EOF
oracle$ tnsping PDB1_RW                         # OK (n msec)
```

`tnsping` only proves that a listener answers on the first address. The
check doesn't log in, and doesn't check that `pdb1_rw` is running, so
`OK` here doesn't prove the connection test below will work.

The `grep -q ... ||` adds the alias only if it isn't there yet, so running
the box twice doesn't create a duplicate entry.

**Why each setting is there:** a plain alias with one address works only
while that server is the primary. These settings make the client try both
servers, fail fast on a server that's down, and keep trying through the
short gap during a role change.

| Setting | What it does | Why it's here |
| --- | --- | --- |
| `ADDRESS_LIST` with two `ADDRESS` lines | Lists every server that might be the primary. | After a switchover or failover the primary is on the other server. The client must know both, because it can't tell in advance which one is the primary. |
| `FAILOVER = on` | If an address doesn't answer, or its listener doesn't know the service (`ORA-12514`), the client tries the next address. | This is what moves the connection to prod2 when prod is down or is the standby. Without it, the client stops at the first error. |
| `LOAD_BALANCE = off` | Tries the addresses in the order listed, not in random order. | Gives a predictable order (prod first). Load balancing makes no sense here, because only one server offers `pdb1_rw` at a time. |
| `TRANSPORT_CONNECT_TIMEOUT = 3` | Gives up on the TCP connection to one address after 3 seconds. | When a server is powered off, nothing refuses the connection: the packets just get no answer. Without this limit the client waits for the operating system's TCP timeout (a minute or more) before trying the next address. |
| `CONNECT_TIMEOUT = 5` | Limits the whole connection to one address to 5 seconds: TCP, plus the listener handoff and the database's reply. | Catches the case where TCP connects but the listener or database doesn't answer, for example a hung server. Keep it larger than `TRANSPORT_CONNECT_TIMEOUT`. |
| `RETRY_COUNT = 3` | Goes through the whole address list up to 3 more times after the first pass fails. | During a switchover there's a short window when neither server offers `pdb1_rw`: the old primary has stopped it, and the new one hasn't opened `pdb1` yet. Retrying carries the connection over that gap instead of failing at once. |
| `RETRY_DELAY = 3` | Waits 3 seconds before each new pass through the address list. | Without a delay, the retries follow each other almost at once and can all fall inside the gap. With 3 passes 3 seconds apart, the client keeps trying for about 10 seconds, which is long enough for a lab switchover to open `pdb1` on the new primary. |
| `SERVER = DEDICATED` | Asks for a dedicated server process. | The lab doesn't configure shared servers, so this is just explicit. |

These are short lab values so a failed test returns in seconds. For real
applications, Oracle's Maximum Availability Architecture (MAA) client
failover guidance uses much longer retry windows (a high `RETRY_COUNT`
times `RETRY_DELAY`), so connections survive a
failover that takes a minute or more.

**Why it works:** the client tries prod first, then prod2. Only the
listener on the primary's server has `pdb1_rw` registered, so the
connection always lands on the primary, whichever server that is. The
trigger fires when `pdb1` opens, and that only happens on the primary
(the standby stays mounted).

Test it by connecting as `dgtest`, the ordinary user created in `pdb1`
in section 4.5 (it owns `dgtest.heartbeat`). Use the password you chose
there.

**Why `dgtest` and not `SYS`:** least privilege. Don't type the most
powerful password into connection tests when an ordinary account proves
the same thing.

On **prod2**:

```bash
oracle$ read -rsp 'dgtest password: ' DGPW; echo
```

On **prod2**:

```bash
oracle$ sqlplus -s /nolog <<EOF
connect dgtest/"${DGPW:?is not set, run the password box first}"@PDB1_RW
set lines 200 pages 100
select sys_context('userenv','db_unique_name') from dual;
-- proddb_stby (the current primary)
EOF
```

What to look for:

- **`ORA-01017: invalid credential or not authorized`:** the password is
  wrong, or `dgtest` was never created (section 4.5 skipped). Check with
  the box below.
- **`ORA-12514`:** `pdb1_rw` isn't running on the primary. See Common
  Issues, stage H.

To check `dgtest`, look in `pdb1`, not the root container (`CDB$ROOT`):
it's a local user of `pdb1`, so `dba_users` in the root doesn't list it.

On **prod2** (the current primary):

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
alter session set container = pdb1;
select username, account_status from dba_users where username = 'DGTEST';
-- DGTEST  OPEN
EOF
```

If no row comes back, run the section 4.5 boxes on **prod2** instead of
prod. The new user reaches prod through redo.

If `DGTEST` is there (`OPEN`, or `LOCKED` after several failed logins)
and the connection test still fails with `ORA-01017`, the password typed
now doesn't match the password from section 4.5. Set the password again
from `DGPW`, and unlock the account, in `pdb1` on **prod2** (the current
primary). The change reaches prod through redo.

On **prod2**:

```bash
oracle$ read -rsp 'dgtest password (new): ' DGPW; echo
```

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<EOF
alter session set container = pdb1;
alter user dgtest identified by "${DGPW:?is not set, run the password box first}" account unlock;
-- User altered.
EOF
```

Then run the connection test again. Use the same `DGPW` in 9.4.

After the switchback in 9.4, the same test returns `proddb`.

### 9.4 Switchback: prod becomes the primary again

On **prod2**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo    # once per shell: the DGMGRL boxes below use it
```

On **prod2**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB_STBY
validate database proddb;
switchover to proddb;
show configuration;
EOF
```

What to look for:

- `validate database proddb`: Ready for Switchover: Yes
- `show configuration`: proddb - Primary, proddb_stby - Physical standby, SUCCESS

Verify on **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select db_unique_name, database_role, open_mode from v$database;
-- proddb  PRIMARY  READ WRITE
select name, open_mode from v$pdbs;
-- PDB1  READ WRITE
EOF
```

On **prod**:

```bash
oracle$ lsnrctl status | grep pdb1_rw            # pdb1_rw is registered on prod
```

On **prod**:

```bash
oracle$ read -rsp 'dgtest password: ' DGPW; echo
```

On **prod**:

```bash
oracle$ sqlplus -s /nolog <<EOF
connect dgtest/"${DGPW:?is not set, run the password box first}"@PDB1_RW
select sys_context('userenv','db_unique_name') from dual;
-- proddb
EOF
```

**Why practise the switchback:** a switchover you can't reverse isn't
something you'd use for routine maintenance. Doing both directions proves
that each server's static entry, standby redo logs, Flashback and
`tnsnames.ora` are complete, not just the ones used the first time.

### 9.5 Failover: the primary is lost

Simulate losing the primary server by pulling its power. On the **host**:

```bash
host$ virsh destroy prod                    # immediate power-off; no clean shutdown
```

Connect to the **standby** (the primary is gone) and look:

On **prod2**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo    # once per shell: the DGMGRL boxes below use it
```

On **prod2**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB_STBY
show configuration;
show database proddb_stby;
EOF
```

What to look for:

- `show configuration`: `ERROR` status, with `ORA-16662: Network timeout when contacting a member` (or `ORA-12543` / `ORA-12541`) for proddb. Expected: prod is down. **It can take a few minutes to return**, while the broker waits for prod to time out.
- `show database proddb_stby`: note the transport and apply lag. `WARNING` with `ORA-16857` (disconnected from its redo source) is expected

Fail over:

On **prod2**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB_STBY
failover to proddb_stby;
EOF
```

The broker applies all the redo the standby has received, ends redo
apply, and opens `proddb_stby` as the new primary. It ends with
`Failover succeeded, new primary is "proddb_stby"`.

On **prod2**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB_STBY
show configuration;
EOF
```

What to look for:

- `show configuration`: proddb_stby - Primary database; proddb - Physical standby database (disabled); ORA-16661: the standby database needs to be reinstated

Verify on **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
set lines 200 pages 100
select db_unique_name, database_role, open_mode from v$database;
-- proddb_stby  PRIMARY  READ WRITE
select name, open_mode from v$pdbs;
-- PDB1  READ WRITE (saved state from 9.2)
EOF
```

**Data loss:** in Maximum Performance (`ASYNC`), any redo the primary
generated but hadn't yet sent is lost: at most the transport lag you saw
before the failover, usually seconds. In Maximum Availability with the
standby in sync, nothing is lost.

**Why a failover is a decision, not a reflex:** after a failover, the
old primary can't simply carry on as primary; it has to be reinstated or
rebuilt. Fail over when the primary really is gone or won't be back in
time. If it's only a short network blip or a reboot, waiting is often
cheaper.

**Never open the old primary read-write after a failover.** You would
then have two primaries (split brain), each accepting different changes.
The broker stops this when it can (`ORA-16649` when the old primary tries
to open), but don't test that by hand.

### 9.6 Reinstate the old primary as a standby

Start the prod VM and the old primary **only to `MOUNT`**:

On the **KVM host**:

```bash
host$ virsh start prod
```

On **prod**:

```bash
oracle$ lsnrctl start
oracle$ sqlplus -s / as sysdba <<'EOF'
startup mount
-- on prod, do NOT open it
EOF
```

Reinstate it from `DGMGRL` connected to the **new primary**:

On **prod2**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo    # once per shell: the DGMGRL boxes below use it
```

On **prod2**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB_STBY
reinstate database proddb;
show configuration;
EOF
```

What to look for:

- `show configuration`: proddb_stby - Primary, proddb - Physical standby, SUCCESS

The broker uses **Flashback Database** to rewind `proddb` to just before
the failover SCN, converts it to a physical standby, and starts redo apply
from the new primary. That's why Flashback was turned on in sections 5.2
and 7.4. Without it, the only way back is to rebuild prod as a new
standby with RMAN (section 6, in reverse).

If `REINSTATE` fails with `ORA-16653` / `ORA-38754` (flashback not
possible), the Flashback logs don't go back far enough or Flashback was
off. Rebuild prod from prod2 with RMAN duplicate, swapping the roles of
the two servers in section 6.

Return to the original roles:

On **prod2**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB_STBY
validate database proddb;
switchover to proddb;
show configuration;
EOF
```

What to look for:

- `validate database proddb`: Ready for Switchover: Yes
- `show configuration`: proddb - Primary, SUCCESS

### 9.7 Fast-Start Failover with an observer (optional)

**Fast-Start Failover (FSFO)** lets the broker fail over *automatically*.
A separate process, the **observer**, watches both databases. If the
primary can't be reached for longer than a threshold, and the standby
agrees, the observer starts the failover. When the old primary comes
back, it's reinstated automatically.

**Where to run the observer:** on a *third* machine, so that it can tell
"the primary is down" apart from "my own network is down". This lab
builds a small third VM for it, **obs**:

| Item | Value |
| --- | --- |
| Hostname | `obs.dg.lab` — 192.168.200.13, on the `dglab` network |
| Size | 2 vCPU, 4 GB RAM, 4 GB swap, one 40 GB disk |
| Software | The same 26ai database home as prod and prod2, **software only** (no database), for `dgmgrl` |

**Why not prod2 or the host:** an observer on prod2 is cut off together
with the standby, so the two could agree on a failover the primary never
sees. (The primary shuts itself down in that case,
`FastStartFailoverPmyShutdown` defaults to `TRUE`, but it's not a design
to copy.) The KVM host would work, but it's Ubuntu, where Oracle doesn't
support the database software.

**Why the database home and not the client:** `dgmgrl` comes with the
database software and the full (Administrator) client. The 26ai
*Database Client Installation Guide for Linux* says that only the
Instant Client is available for this release so far, so the guide
installs the same database home as section 3, without creating a
database.

#### Build the observer VM

Add `obs` to the lab network's DNS, without restarting the network:

On the **KVM host**:

```bash
host$ virsh net-update dglab add dns-host \
  "<host ip='192.168.200.13'><hostname>obs.dg.lab</hostname><hostname>obs</hostname></host>" \
  --live --config
host$ virsh net-dumpxml dglab | grep -A1 192.168.200.13    # obs.dg.lab is listed
```

The network's DNS serves only the VMs. The host itself finds lab names
through its own `/etc/hosts` (section 2.1), so add obs there too:

On the **KVM host**:

```bash
host$ grep -qw 'obs\.dg\.lab' /etc/hosts || \
      echo '192.168.200.13 obs.dg.lab obs' | sudo tee -a /etc/hosts
host$ getent hosts obs.dg.lab                 # 192.168.200.13  obs.dg.lab obs
```

The `grep -qw ... ||` adds the line only if `obs.dg.lab` isn't in
`/etc/hosts` yet, so running the box twice doesn't create a duplicate
entry.

Make its kickstart file from `ks-prod.cfg` (section 2.3): a new hostname
and address, one disk instead of four, and 4 GB of swap:

On the **KVM host**:

```bash
host$ sed -e 's/prod\.dg\.lab/obs.dg.lab/g' \
          -e 's/192\.168\.200\.11/192.168.200.13/' \
          -e 's/vda,vdb,vdc,vdd/vda/g' \
          -e 's/--size=16384/--size=4096/' \
          -e '/^# Disks:/d' \
          -e '/^part \/u0/d' ks-prod.cfg > ks-obs.cfg
host$ grep -E 'network|ignoredisk|clearpart|swap|^part|^bootloader' ks-obs.cfg
                    # .13, vda only, 4096, only pv.01; bootloader has clocksource=tsc tsc=reliable
```

Check that you can still read the ISO. Libvirt may have taken it over
while prod and prod2 were installed:

On the **KVM host**:

```bash
host$ head -c1 /VM/OL9.iso >/dev/null && echo readable   # readable
```

If it says "Permission denied", `virt-install` fails with "Could not
find an installable distribution". Recreate the volume with mode 0644
(the volume box in section 2.2, after `virsh vol-delete OL9.iso --pool VM`),
then check again.

Install it the same way as prod (section 2.4), with smaller sizes:

On the **KVM host**:

```bash
host$ virt-install \
  --name obs \
  --memory 4096 --vcpus 2 --cpu host-passthrough \
  --os-variant ol9.0 \
  --disk path=/VM/obs-os.qcow2,size=40,format=qcow2,bus=virtio,cache=none,io=native \
  --network network=dglab,mac=52:54:00:c8:00:13,model=virtio \
  --location /VM/OL9.iso \
  --initrd-inject ks-obs.cfg \
  --extra-args "inst.ks=file:/ks-obs.cfg console=ttyS0,115200n8" \
  --graphics none --console pty,target_type=serial
```

When the install finishes, the VM reboots and the console shows
`obs login:`. **Your terminal is still attached to the VM's console**, so
anything you type now goes to obs, not to the host. Press `Ctrl+]` to
detach and get the `host$` prompt back, then run the next box.

On the **KVM host**:

```bash
host$ [ "$(virsh domstate obs)" = "shut off" ] && virsh start obs
                    # only needed if you pressed Ctrl+] before the install finished; otherwise does nothing
host$ ping -c2 obs.dg.lab && ssh-keyscan -t ed25519 obs.dg.lab 2>/dev/null   # one "obs.dg.lab ssh-ed25519 ..." line
host$ virsh console obs                        # press Enter for "obs login:", log in as root
```

#### Prepare obs and install the software

These are the steps from sections 2.5 and 3, cut down for a server that
never runs a database.

On **obs**:

```bash
root# dnf -y update
root# dnf -y install oracle-ai-database-preinstall-26ai tmux
root# rpm -q bash-completion || dnf -y install bash-completion   # installs the package only if missing
root# usermod -aG wheel oracle
root# cat >> /etc/hosts <<'EOF2'
192.168.200.11  prod.dg.lab   prod
192.168.200.12  prod2.dg.lab  prod2
192.168.200.13  obs.dg.lab    obs
EOF2
root# mkdir -p /u01/app/oracle /u01/app/oraInventory /u01/stage
root# chown -R oracle:oinstall /u01
root# chmod -R 775 /u01
root# passwd oracle                            # set the oracle OS password; sudo asks for this password
root# reboot
```

As on prod and prod2 (section 2.5, step 1), this is the only `root` box
on obs. Press `Ctrl+]` after the reboot to get the `host$` prompt back. After the reboot, log in as `oracle` and check that `sudo` works:

On the **KVM host**:

```bash
host$ ssh oracle@obs.dg.lab
```

On **obs**:

```bash
oracle$ sudo whoami                            # asks for the oracle password, then prints root
```

On **obs**:

```bash
oracle$ cat >> ~/.bash_profile <<'EOF2'
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/26ai/dbhome_1
export PATH=$ORACLE_HOME/bin:$ORACLE_HOME/OPatch:$PATH
umask 022
[ -t 0 ] && stty erase ^H                      # Backspace works in dgmgrl (see 2.5 step 5)
shopt -s direxpand                             # see 2.5 step 5
EOF2
oracle$ source ~/.bash_profile
```

Copy the database zip from the host (section 3.1):

On the **KVM host**:

```bash
host$ scp <DB_ZIP> oracle@obs.dg.lab:/u01/stage/
```

Unzip it:

On **obs**:

```bash
oracle$ mkdir -p $ORACLE_HOME && cd $ORACLE_HOME && unzip -q /u01/stage/<DB_ZIP>
```

*(Only if you're going to install a patch on obs)* Replace the bundled
OPatch with the latest one, as on prod and prod2 (section 3.3). **Not
needed with the gold image:** the gold image (section 3.1) already
includes the RU, so this lab installs no patch on obs. Skip to **Check
the clock source** below. Copy the zip:

On the **KVM host**:

```bash
host$ scp <OPATCH_ZIP> oracle@obs.dg.lab:/u01/stage/
```

Then install it:

On **obs**:

```bash
oracle$ mv $ORACLE_HOME/OPatch $ORACLE_HOME/OPatch.orig
oracle$ unzip -q /u01/stage/<OPATCH_ZIP> -d $ORACLE_HOME
oracle$ $ORACLE_HOME/OPatch/opatch version     # the same version as on prod and prod2
```

*Why only for a patch:* OPatch is the tool that installs patches. obs
only runs `DGMGRL` as the observer, and the observer doesn't use OPatch.
Install the latest OPatch only when you apply an RU or one-off patch to
obs, for example to keep obs at the same patch level as prod and prod2.
New RUs often need a newer OPatch than the one in the image.

**Check the clock source** before the prerequisite checks, as on prod and
prod2 (section 3.5). Otherwise they fail with `PRVE-10350` (Expected
`tsc`, Found `kvm-clock`).

On **obs**:

```bash
oracle$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource     # tsc
```

If it shows `tsc`, go on to the prerequisite checks below. If it shows
`kvm-clock`, `ks-obs.cfg` didn't put `clocksource=tsc` on the kernel
command line (for example, because `ks-prod.cfg` was written without it).
Fix it:

On **obs**:

```bash
oracle$ cat /sys/devices/system/clocksource/clocksource0/available_clocksource   # must include tsc
oracle$ sudo grubby --update-kernel=ALL --args="clocksource=tsc tsc=reliable"
oracle$ sudo reboot
```

After the reboot, verify:

On **obs**:

```bash
oracle$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource     # tsc
oracle$ sudo grubby --info=DEFAULT | grep args                              # includes clocksource=tsc tsc=reliable
```

*Why:* the same check runs on obs as on the database servers, and it has
the same fix. If `tsc` isn't available, stay on `kvm-clock`: `PRVE-10350`
is **IGNORABLE**, and `-ignorePrereqFailure` in the install below lets it
through. The observer only runs `DGMGRL`, so the clock source makes no
practical difference on obs.

Reuse prod's response file, and check the prerequisites:

On **obs**:

```bash
oracle$ cd $ORACLE_HOME
oracle$ scp oracle@prod.dg.lab:db_swonly.rsp ~/            # the response file from section 3.4
oracle$ ./runInstaller -executePrereqs -silent -responseFile ~/db_swonly.rsp
```

The prerequisite check may report **physical memory** or **swap size** on
obs, because they're sized for running a database. obs never runs one,
so on obs only, those two checks may be skipped, and so may
`PRVE-10350` if `tsc` isn't available (above). Fix anything else it
reports (see the table in section 3.5) before installing:

On **obs**:

```bash
oracle$ ./runInstaller -silent -responseFile ~/db_swonly.rsp -ignorePrereqFailure
```

On **obs**:

```bash
oracle$ sudo /u01/app/oraInventory/orainstRoot.sh
oracle$ sudo /u01/app/oracle/product/26ai/dbhome_1/root.sh
```

Give obs the same `tnsnames.ora` as the database servers, then check it
can reach both:

On **obs**:

```bash
oracle$ scp oracle@prod.dg.lab:/u01/app/oracle/product/26ai/dbhome_1/network/admin/tnsnames.ora $ORACLE_HOME/network/admin/
oracle$ tnsping PRODDB                         # OK (n msec)
oracle$ tnsping PRODDB_STBY                    # OK (n msec)
oracle$ rm -rf /u01/stage                      # free the space
oracle$ rm -rf $ORACLE_HOME/OPatch.orig        # only there if you replaced OPatch
```

**Why only the `tnsnames.ora`:** the observer is just a `DGMGRL` client.
It connects to both databases through their listeners, using the same
`PRODDB` and `PRODDB_STBY` aliases. It needs no listener, database or
password file of its own.

#### Configure and start FSFO

**Configure FSFO** (`DGMGRL` connected to the primary):

On **prod2**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB_STBY
edit database proddb      set property FastStartFailoverTarget = 'proddb_stby';
edit database proddb_stby set property FastStartFailoverTarget = 'proddb';
edit configuration set property FastStartFailoverThreshold = 30;
edit configuration set property FastStartFailoverLagLimit  = 30;
enable fast_start failover;
EOF
```

| Setting | Why |
| --- | --- |
| `FastStartFailoverTarget` on both | Says which database takes over in each direction, so FSFO keeps working after a switchover. |
| `FastStartFailoverThreshold = 30` | Seconds without contact with the primary before failing over. Too low and a short hiccup causes a failover. Too high and the outage lasts longer. |
| `FastStartFailoverLagLimit = 30` | In Maximum Performance, the observer won't fail over if the standby is more than 30 seconds behind, which caps data loss. In Maximum Availability, this isn't used and there's no data loss. |

**Start the observer** in a `tmux` session on **obs**. It runs in the
foreground:

On **obs**:

```bash
oracle$ tmux new -s observer
```

On **obs**, inside `tmux`:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo
```

On **obs**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
start observer obs1 file is '/home/oracle/fsfo_obs1.dat' logfile is '/home/oracle/fsfo_obs1.log';
EOF
```

Detach with `Ctrl+B`, `d` (see [Working in `tmux`](#working-in-tmux)). Then, from any other `oracle` shell with
`SYSPW` set:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show fast_start failover;
show observer;
show configuration;
EOF
```

What to look for:

- `show fast_start failover`: Fast-Start Failover: Enabled in Potential Data Loss Mode (MaxPerformance); Threshold 30 seconds, Lag Limit 30 seconds, Observer obs1, Active Target proddb_stby. `Observer: obs1` shows the registered observer; `(none)` means no observer has started (check the observer log on obs).
- `show observer`: obs1 on host obs.dg.lab, with `Last Ping to Primary` and `Last Ping to Target` a few seconds ago. That proves the observer is running and reaches both databases.
- `show configuration`: `proddb_stby - (*) Physical standby database` (the `(*)` marks the Fast-Start Failover target); Fast-Start Failover: Enabled in Potential Data Loss Mode; Configuration Status SUCCESS.

`show configuration` can still show `Warning: ORA-16819: fast-start
failover observer not started` and Configuration Status `WARNING` for a
minute or two after the observer starts. The text after the status
gives the age, for example `(status updated 58 seconds ago)`: the broker
refreshes the configuration status periodically, so the warning
describes the time before the observer started. If `show observer`
shows recent pings, run the box again after a minute; the status
changes to `SUCCESS`.

**Test it:**

On the **KVM host**:

```bash
host$ virsh destroy prod                    # power off the primary
```

Wait about 30–60 seconds, then:

On **prod2**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB_STBY
show configuration;
EOF
```

What to look for:

- `show configuration`: `proddb_stby - Primary database`, and `proddb - (*) Physical standby database (disabled)` with `ORA-16661: The standby database must be reinstated`. The failover worked.
- `ORA-16824: Multiple warnings, including fast-start failover-related warnings` on proddb_stby, and Configuration Status `WARNING`, are expected now. The new primary's failover target (proddb) is down, so it can't fail over again until proddb is back. The warning clears after the reinstatement below.

The observer's log (`/home/oracle/fsfo_obs1.log`) shows when it detected
the failure and started the failover.

Bring prod back:

On the **KVM host**:

```bash
host$ virsh start prod
```

On **prod**:

```bash
oracle$ lsnrctl start
oracle$ sqlplus -s / as sysdba <<'EOF'
startup mount
EOF
```

Within a minute or two, the observer reinstates `proddb` as a standby
automatically (`FastStartFailoverAutoReinstate`, default `TRUE`):

On **prod**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo    # once per shell: the DGMGRL boxes below use it
```

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
EOF
```

What to look for:

- `show configuration`: `proddb - (*) Physical standby database` (no longer disabled) and Configuration Status `SUCCESS`. While the reinstatement runs, it shows `ORA-16661`. Straight after it, proddb_stby may show `Warning: ORA-16829: Fast-start failover configuration is lagging` while the reinstated proddb catches up on the redo it missed and its apply lag is above the 30-second `FastStartFailoverLagLimit`. Run the box again every minute until it shows `SUCCESS`, and don't switch over before then. If ORA-16829 lasts more than about 5 minutes, run `show database proddb;` and check that `Intended State` is `APPLY-ON` and that `Apply Lag` is falling.

**Why wait:** a switchover needs a healthy standby. If you start it
while proddb is still being reinstated or catching up on redo, it fails
with ORA-16516 or ORA-16661.

Then switch back to the original roles:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
switchover to proddb;
show configuration;
EOF
```

What to look for:

- `switchover to proddb`: Switchover succeeded, new primary is "proddb"
- `show configuration`: `proddb - Primary database`, `proddb_stby - (*) Physical standby database`

Straight after the switchover, `show configuration` usually shows
`Warning: ORA-16824: Multiple warnings, including fast-start
failover-related warnings, detected for the database` on proddb, and
Configuration Status `WARNING`. The broker has just restarted
proddb_stby as the standby: Redo Apply is still starting, and the
observer hasn't yet confirmed the new target. Wait a minute or two, then
check again:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
show database proddb;
EOF
```

What to look for:

- `show configuration`: Configuration Status `SUCCESS`, no warnings.
- `show database proddb`: if a warning is still listed, the specific
  errors under `Database Warning(s)` say what's left. For example,
  `ORA-16829` (lagging) clears once proddb_stby's apply lag is under the
  30-second `FastStartFailoverLagLimit`, and `ORA-16819`/`ORA-16820`
  mean the observer has stopped (check `show observer`).

Run the box again every minute until the status is `SUCCESS`.

**Turn FSFO off** when you're done with FSFO, or before any maintenance
(section 9.8 covers maintenance in detail). Otherwise the observer will
fail over in the middle of your maintenance:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
disable fast_start failover;
stop observer obs1;
EOF
```

### 9.8 Prevent an accidental failover during planned maintenance

This section matters only while Fast-Start Failover (FSFO) is enabled
(section 9.7). Without FSFO, a failover happens only when someone runs
`failover to` in DGMGRL, as in 9.5.

With FSFO enabled, the observer can't tell a planned outage from a real
one. By default, the observer fails over when **neither the observer nor
the standby can reach the primary** for longer than
`FastStartFailoverThreshold` (30 seconds in this lab). The observer then
makes prod2 the primary, and prod needs a reinstate (9.6) before prod can
rejoin the configuration.

**What triggers a failover in this lab, and what doesn't:**

| Action | With FSFO enabled | Why |
| --- | --- | --- |
| `shutdown immediate` (or `normal`, `transactional`) on prod | No failover | Oracle's broker documentation says FSFO isn't attempted for these shutdown types. The broker records the clean shutdown, and no failover happens until prod and prod2 are connected again. |
| `shutdown abort` on prod | **Failover** | An abort looks the same as a crash of the primary instance. |
| `virsh destroy prod`, `virsh reboot prod`, or a reboot inside prod while the database is open | **Failover** | The instance disappears without a clean shutdown. 9.7 uses `virsh destroy` on purpose to test FSFO. |
| `virsh suspend prod`, or the KVM host suspends or pauses prod, for more than 30 seconds | **Failover** | The observer and prod2 can't reach prod for longer than the threshold. After prod resumes, prod needs a reinstate (9.6). |
| Restarting the `dglab` network, or a firewall change that blocks port 1521 to prod | **Failover** | Same as above: prod is unreachable from obs and prod2. |
| Taking prod2 **and** obs down together (for example, a hard power-off of both VMs) | **prod can shut itself down** | With `FastStartFailoverPmyShutdown = TRUE` (the default), a primary that is stalled and has lost contact with both the observer and the target for longer than the threshold shuts down. This protects against split brain, but stops the primary you meant to keep running. |
| A clean `shutdown immediate` of prod2 | No failover | The same rule as for prod: a normal shutdown of the standby doesn't trigger FSFO. |

**The rule for this lab:** turn FSFO off before **any** planned work on
prod, prod2, obs, the `dglab` network or the KVM host, and turn FSFO on
again afterwards. Clean shutdowns alone are safe only when every step
goes exactly as planned. One `shutdown abort`, one hung shutdown followed
by `virsh destroy`, or one snapshot taken in the wrong order, and the
observer fails over in the middle of the maintenance.

**What to use for each kind of maintenance:**

| Maintenance | Do this |
| --- | --- |
| Patch or restart the **primary** database, or reboot prod | Turn FSFO off, then switch over (9.2) so prod2 is the primary while prod is down. Switch back (9.4) afterwards. Applications see one short pause instead of an outage. |
| Patch, restart or rebuild the **standby** (prod2) | Turn FSFO off. prod keeps running as the primary, and redo catches up when prod2 is back. |
| Restart or rebuild **obs** | Turn FSFO off and stop the observer first. |
| Restart the KVM host, take VM snapshots, or work on the `dglab` network | Turn FSFO off and stop the observer, then shut down the databases cleanly and take the snapshots as in 8.9. |

#### Before the maintenance: turn FSFO off

Set the SYS password in this shell:

On **prod**:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo
```

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
disable fast_start failover;
stop observer obs1;
show fast_start failover;
EOF
```

What to look for:

- `show configuration`: Configuration Status `SUCCESS` before anything is changed. If the status is `WARNING` or `ERROR`, find out why first (Common Issues stage F to H).
- `disable fast_start failover`: Disabled.
- `stop observer obs1`: Observer stopped. The observer doesn't stop at once: allow a few seconds. The `dgmgrl` command in the `observer` `tmux` session on obs should then return to the shell prompt.
- `show fast_start failover`: `Fast-Start Failover: Disabled`.

Check the same setting from the database itself:

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
select fs_failover_mode, fs_failover_status, fs_failover_observer_present from v$database;
EOF
```

What to look for:

- `FS_FAILOVER_STATUS`: `DISABLED`.
- `FS_FAILOVER_OBSERVER_PRESENT`: `NO` once the observer has stopped.

**Why `disable` and `stop observer` both:** `stop observer` alone
doesn't disable FSFO (the DGMGRL reference says so). With FSFO still
enabled and no observer, the broker reports observer warnings (Common
Issues stage H), and an observer started later would resume watching in
the middle of the work. `disable fast_start failover` prevents the
observer from initiating a failover. Doing both makes the state obvious:
FSFO `Disabled`, no observer.

**If prod can't reach prod2:** `disable fast_start failover` without
`FORCE` needs the primary and the target connected, and then turns FSFO
off on every member. `disable fast_start failover force` exists for a
broken connection, but turns FSFO off **only on the database DGMGRL is
connected to**. Oracle's reference warns that `FORCE` on a disconnected
primary doesn't stop the observer from failing over. Fix the connection
between prod and prod2 first (Common Issues stage G), then disable FSFO
without `FORCE`.

#### Do the maintenance

Follow the row for your kind of maintenance in the table above. Shut
databases down with `shutdown immediate`, never `shutdown abort`, even
with FSFO off: an abort means instance recovery at the next startup.

#### After the maintenance: turn FSFO on again

Start the VMs, listeners and databases you stopped (9.9 lists the
startup steps), and switch back to the original roles if you switched
over. Then check the configuration before turning FSFO on:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
enable fast_start failover;
EOF
```

What to look for:

- `show configuration`: `proddb - Primary database`, `proddb_stby - Physical standby database`, Configuration Status `SUCCESS`. If prod2 is still catching up, wait a minute and run the box again before `enable`.
- `enable fast_start failover`: Enabled in Potential Data Loss Mode.

Start the observer again, in the same way as in 9.7:

On **obs**:

```bash
oracle$ tmux new -s observer                  # or tmux attach -t observer, if the session still exists
```

On **obs**, inside `tmux`:

```bash
oracle$ read -rsp 'SYS password: ' SYSPW; echo
```

On **obs**, inside `tmux`:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
start observer obs1 file is '/home/oracle/fsfo_obs1.dat' logfile is '/home/oracle/fsfo_obs1.log';
EOF
```

Detach with `Ctrl+B`, `d`, then check:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show fast_start failover;
show configuration;
EOF
```

What to look for:

- `show fast_start failover`: Enabled; `Observer: obs1`; `Target: proddb_stby`.
- `show configuration`: `proddb_stby - (*) Physical standby database`; Fast-Start Failover: Enabled; Configuration Status `SUCCESS`.

**If a failover happened anyway:** prod2 is now the primary, and
`show configuration` reports that proddb needs to be reinstated
(`ORA-16661`). Start prod to `MOUNT` and reinstate proddb (9.6), then
switch back (9.4). With FSFO enabled and the observer running, the
observer may reinstate proddb by itself once prod is mounted, as in
9.7.

### 9.9 Back to the starting point

After this section, the lab should be back in its original roles:

On **prod**:

```bash
oracle$ dgmgrl -silent <<EOF
connect sys/${SYSPW:?is not set, run the password box first}@PRODDB
show configuration;
EOF
```

What to look for:

- `show configuration`: proddb - Primary database; proddb_stby - Physical standby database; Fast-Start Failover: Disabled (unless you left it on); Configuration Status: SUCCESS
- Within a minute or two of a switchover or reinstatement, proddb_stby may show `Error: ORA-16810: Multiple errors or warnings detected for the member` and the status `ERROR`. The status is up to a minute old (`status updated 50 seconds ago`) and was recorded while the standby was restarting. Run the box again. If it stays, `show database proddb_stby;` shows the real errors (its `Database Status` should be `SUCCESS`, with `Intended State: APPLY-ON` and lags of a few seconds).

If anything is in a state you can't explain, you can always shut down both
VMs and revert **both** to the `dg-working` snapshot from section 8.9:

On the **KVM host**:

```bash
host$ virsh destroy prod2; virsh destroy prod
host$ virsh snapshot-revert prod  dg-working
host$ virsh snapshot-revert prod2 dg-working
host$ virsh start prod; virsh start prod2
```

On **prod** and **prod2**, start the listener first (it doesn't start at
boot in this lab):

```bash
oracle$ lsnrctl start
```

On **prod**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
startup
EOF
```

On **prod2**:

```bash
oracle$ sqlplus -s / as sysdba <<'EOF'
startup mount
EOF
```

You now have a working Oracle Data Guard 26ai lab that you've built,
verified, switched over, failed over and reinstated. When something
goes wrong, the [**Common Issues**](Oracle-DataGuard-26ai-Common-Issues.md) guide lists symptom → cause → fix by
the stage where the problem shows up. Start with the **first** error in
time order.

---

## Glossary

Definitions of the terms used in this guide and in the Common Issues
guide. Data Guard terms are explained in more detail in
[What Data Guard is](#what-data-guard-is), and core Oracle terms in
[Oracle Database basics](#oracle-database-basics).

| Term | Meaning |
| --- | --- |
| **Active Data Guard** | A separately licensed Enterprise Edition option. It lets a physical standby be open read-only while it applies redo, and adds features such as DML redirection, far sync and automatic block repair. |
| **AppArmor** | The Linux security module Ubuntu uses to limit what each program may access. libvirt gives every VM its own AppArmor profile listing the files it may open. (The Oracle Linux VMs use SELinux instead.) |
| **Apply lag** | How far behind, in time, the standby is in *applying* the redo it has received. |
| **Archived redo log** | A copy of a filled online redo log, kept so the full history of changes is available. |
| **ARCHIVELOG mode** | The database setting that makes it archive every filled online redo log. Data Guard requires it. |
| **ASM** (Automatic Storage Management) | Oracle's volume manager and file system for database files. Not used in this lab, which stores files on ordinary file systems. |
| **Broker** | See *Data Guard broker*. |
| **CDB** (container database) | The outer database that holds the root container and one or more PDBs. Data Guard protects the whole CDB. |
| **Connect identifier** | A name, such as `PRODDB`, that Oracle Net resolves (here through `tnsnames.ora`) to a host, port and service. |
| **Control file** | A small file that records the database's name, DBID, file locations and log history. A standby has its own *standby control file*. |
| **Data Guard broker** | Oracle's management framework for Data Guard. It runs as the `DMON` process in each database and is controlled with `DGMGRL`. |
| **Datafile** | A file that holds table and index data. |
| **DBCA** (Database Configuration Assistant) | Oracle's tool for creating databases. Used here to create the primary. |
| **DBID** | A number that identifies a database. A physical standby has the same DBID as its primary. |
| **`DB_NAME`** | The database's name. The same on the primary and a physical standby (`proddb`). |
| **`DB_UNIQUE_NAME`** | A name that is different for each database in a Data Guard configuration (`proddb`, `proddb_stby`). Data Guard uses it to tell them apart. |
| **`DGMGRL`** | The Data Guard broker's command-line interface. |
| **Disaster recovery (DR)** | Restoring service after losing a whole site or all of its storage. |
| **DMON** | The broker's background process. Each database in a broker configuration runs one. |
| **Dynamic registration** | A running instance telling the listener which services it offers. |
| **EE / SE2** | Oracle Database Enterprise Edition / Standard Edition 2. Data Guard needs EE. |
| **Failover** | An unplanned role change: a standby becomes the primary because the primary has failed. May lose data, depending on the protection mode. |
| **FAL** (fetch archive log) | How a standby asks the primary for archived logs it's missing. The `FAL_SERVER` parameter says where to ask. |
| **Far sync instance** | A lightweight Data Guard instance (with no datafiles) that relays redo to a distant standby. Needs Active Data Guard. Not used here. |
| **Fast Recovery Area (FRA)** | A disk location the database manages for archived logs, Flashback logs and backups (`/u03/fra` here). |
| **Fast-Start Failover (FSFO)** | Automatic failover started by the observer when the primary is lost. |
| **Flashback Database** | Rewinds the whole database to an earlier time using Flashback logs. Needed to reinstate a failed primary. |
| **Force logging** | A database setting that makes every change write redo, even operations that ask to skip it (`NOLOGGING`). Required so the standby misses nothing. |
| **Gap** | A range of archived logs the standby is missing. Filled automatically by the primary or through FAL. |
| **High availability (HA)** | Keeping a service running through local failures with little or no interruption. |
| **HugePages** | Linux memory pages of 2 MB instead of 4 KB. Oracle's SGA uses them to save memory and CPU. |
| **Instance** | The memory (SGA) and background processes that run a database. |
| **KVM / QEMU / libvirt** | The Linux virtualization stack used for this lab: KVM is the kernel's hypervisor, QEMU runs each virtual machine, and libvirt (with `virsh` and `virt-install`) manages them. |
| **Kickstart** | A file that answers every question of the Oracle Linux installer, so servers can be installed unattended and identically. |
| **Lag** | See *transport lag* and *apply lag*. |
| **Listener** | The Oracle Net process that accepts client connections on a port (1521 here) and passes them to database services. |
| **Log switch** | Moving from one online redo log group to the next, after which the full one is archived. |
| **Logical standby** | A standby, converted from a physical standby, that is kept current by turning redo into SQL (SQL Apply). It's open read-write, so it can hold extra reporting structures, and a temporary ("transient") one is used for rolling upgrades. Not built in this guide. |
| **MOUNT** | The instance startup stage where the control file is open but the database isn't open to users. A physical standby normally runs mounted. |
| **MRP** (managed recovery process) | The standby process that applies redo (Redo Apply). Shown as `MRP0`. |
| **NOLOGGING** | An option on some operations to skip writing redo. Dangerous with Data Guard, which is why force logging is turned on. |
| **NOMOUNT** | The instance startup stage where the instance is running but no database files are open. |
| **Observer** | A separate `DGMGRL` process that monitors the primary and standby and starts Fast-Start Failover when needed. Ideally runs on a third machine. |
| **OMF** (Oracle Managed Files) | Lets the database name and place its own files in a given directory, instead of you naming each file. |
| **Online redo log** | The set of files (groups) that the database writes redo to, in rotation. |
| **OPatch** | Oracle's tool for applying and listing patches in an Oracle home. |
| **OPEN** | The startup stage where the database is available to users. |
| **Oracle home (`ORACLE_HOME`)** | The directory where the Oracle Database software is installed. |
| **Oracle Net** | Oracle's networking layer for client and database-to-database connections. |
| **Password file** | A file holding the passwords of administrative users. Redo transport uses it to authenticate, so the standby needs an exact copy of the primary's. |
| **PDB** (pluggable database) | A database inside a CDB that applications connect to as if it were separate (`pdb1` here). |
| **PGA** (Program Global Area) | Memory private to each server process, used for sorting and similar work. |
| **Physical standby** | A block-for-block copy of the primary kept current by Redo Apply. |
| **Primary database** | The database currently in the primary role: open, read-write, and used by applications. |
| **Protection mode** | Maximum Performance, Maximum Availability or Maximum Protection: how strongly Data Guard avoids data loss, at what cost to commit speed. |
| **`qemu:///system` / `qemu:///session`** | The two libvirt connections on a KVM host: the host-wide one that `root` uses, and a private one per user. This lab uses `qemu:///system`, set with `LIBVIRT_DEFAULT_URI`. |
| **RAC** (Real Application Clusters) | Several servers running instances of one database on shared storage at the same time. A separate option from Data Guard, often used together with it. |
| **Real-time apply** | Applying redo from the standby redo logs as it arrives, instead of waiting for each log to be archived. |
| **Redo** | Records describing every change made to the database, written to the online redo log before the change is saved in datafiles. |
| **Redo Apply** | Applying received redo to a physical standby, performed by the MRP. |
| **Redo transport** | Sending redo from the primary to the standby, in `SYNC` or `ASYNC` mode. |
| **Reinstate** | Converting a failed primary into a standby of the new primary after a failover, using Flashback Database. |
| **Release Update (RU)** | Oracle's quarterly bundle of fixes. 26ai RUs are numbered 23.26.x. Primary and standby must run the same RU. |
| **RFS** (remote file server) | The standby process that receives redo from the primary and writes it to the standby redo logs. |
| **RMAN** (Recovery Manager) | Oracle's backup, restore and duplication tool. |
| **Role** | Whether a database is currently the primary or a standby. Roles change with switchover and failover. |
| **RPO / RTO** | Recovery point objective (how much data you can afford to lose) and recovery time objective (how long you can be down). |
| **SCN** (system change number) | An ever-increasing number stamped on every change. Used to compare how far two databases have got. |
| **Service** | A name a database offers through the listener, which clients ask for when they connect. |
| **SGA** (System Global Area) | The instance's shared memory: data cache, SQL cache and more (16 GB in this lab). |
| **SID** (`ORACLE_SID`) | The name of an instance on its server (`proddb` on prod, `proddb_stby` on prod2). |
| **Snapshot standby** | A physical standby opened read-write for testing, then rewound with Flashback and turned back into a standby. |
| **Split brain** | Two databases both acting as primary. Data Guard and the broker are designed to prevent it. |
| **spfile / pfile** | The server parameter file (binary, changed with `ALTER SYSTEM`) and its plain-text form, which hold the instance's initialization parameters. |
| **Standby database** | A copy of the primary, kept current from its redo, ready to take over. |
| **Standby redo log (SRL)** | Log files on a standby that receive redo from the primary in real time. |
| **Static registration** | Listing a service in `listener.ora` so the listener can connect to an instance that's down or in `NOMOUNT`. The broker needs it to restart databases. |
| **`sudo` / `wheel` group** | `sudo` runs one command as `root` and records the command in the system journal. On Oracle Linux, members of the `wheel` group may use `sudo` for any command. This lab adds `oracle` to `wheel` (section 2.5, step 1), so `oracle` does all the work on the VMs. |
| **Switchover** | A planned role swap between primary and standby with no data loss. |
| **`SYSDBA` / `SYSDG`** | Administrative privileges. `SYSDBA` can do anything; `SYSDG` is limited to Data Guard tasks. |
| **`SYNC` / `ASYNC`** | Redo transport modes. With `SYNC`, a commit waits until the standby confirms it has the redo; with `ASYNC`, it doesn't wait. |
| **TSC** (time stamp counter) / clock source | The TSC is a counter in the CPU that the kernel can use as its clock. The *clock source* is the timer Linux reads the time from: `tsc` on physical servers, `kvm-clock` by default in KVM guests. Oracle's checks expect `tsc`. |
| **Transient logical standby** | A physical standby converted to a logical standby only for the length of a rolling upgrade (`DBMS_ROLLING`). |
| **Transparent HugePages (THP)** | A Linux feature that manages large pages automatically. Oracle recommends turning it off. |
| **`tnsnames.ora`** | The file that maps connect identifiers to network addresses and services. |
| **Transport lag** | How far behind, in time, the standby is in *receiving* redo from the primary. |
| **UEK** (Unbreakable Enterprise Kernel) | Oracle's Linux kernel for Oracle Linux. |
