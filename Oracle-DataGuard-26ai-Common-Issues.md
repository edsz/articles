# Oracle Data Guard 26ai — Common Issues

Symptom → cause → fix tables for the two-server lab built in the
[How-To guide](Oracle-DataGuard-26ai-HowTo.md). Problems are grouped by the
**stage where they first show up**, which matches the How-To sections. Every
fix has a verification command and says **which server it runs on**.

| Stage | How-To section |
| --- | --- |
| [A. KVM host and VMs](#a-kvm-host-and-vms) | 1–2 |
| [B. Oracle software install](#b-oracle-software-install) | 3 |
| [C. Creating the primary (DBCA)](#c-creating-the-primary-dbca) | 4 |
| [D. Primary prep and Oracle Net](#d-primary-prep-and-oracle-net) | 5 |
| [E. RMAN duplicate (building the standby)](#e-rman-duplicate-building-the-standby) | 6 |
| [F. Data Guard broker](#f-data-guard-broker) | 7 |
| [G. Redo transport and apply (day to day)](#g-redo-transport-and-apply-day-to-day) | 8 |
| [H. Switchover, failover, reinstate, FSFO](#h-switchover-failover-reinstate-fsfo) | 9 |
| [I. Snapshots and VM operations](#i-snapshots-and-vm-operations) | 2–9 |
| [Error code index](#error-code-index) | — |

Lab values used throughout: primary `proddb` on `prod.dg.lab`
(192.168.200.11), standby `proddb_stby` on `prod2.dg.lab` (192.168.200.12),
`ORACLE_HOME=/u01/app/oracle/product/26ai/dbhome_1`. If your environment
differs, substitute your names first.

New to Data Guard? Terms such as *redo*, *apply lag* and *static registration* are defined in the How-To guide's [Glossary](Oracle-DataGuard-26ai-HowTo.md#glossary).

Prompts show where a command runs: `host$` (KVM host), `oracle$` (the
named VM, as `oracle`; commands that need root privileges start with
`sudo`), and `root#` only before `oracle` is in the `wheel` group
(How-To 2.5 step 1). Single statements in the tables keep a short prefix that
names the tool: `SQL>` (SQL\*Plus as `SYSDBA`), `DGMGRL>` (the broker) and
`RMAN>`. Run them as `oracle` the same way the How-To does, in a
here-document: `sqlplus -s / as sysdba <<'EOF'`, `dgmgrl -silent
<<EOF` (with `connect sys/${SYSPW}@PRODDB` as the first line) or
`rman target / <<'EOF'`, then the statement, then `EOF`. In `DGMGRL>`
lines, text after `#` is a note, not part of the command.

---

## How to troubleshoot

1. **Get the exact error.** The full code and text (`ORA-16191`, not "a
   transport error"), and the **stage**: what you were doing when it
   appeared.
2. **Find the first error in time order.** Data Guard errors cascade: one
   password-file mismatch produces `ORA-16191` on the primary, `ORA-16857`
   in the broker and a lag warning in `show configuration`. Only the first
   one is the cause. Look in the logs below, oldest first, on **both**
   servers.
3. **Fix the cause, then verify** with the command given, on the server
   given. Don't move on until the verification passes.

### Where to look

| Log | Path or command | Server |
| --- | --- | --- |
| Alert log, `proddb` | `$ORACLE_BASE/diag/rdbms/proddb/proddb/trace/alert_proddb.log` | prod |
| Alert log, `proddb_stby` | `$ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/alert_proddb_stby.log` | prod2 |
| Broker log, `proddb` | `$ORACLE_BASE/diag/rdbms/proddb/proddb/trace/drcproddb.log` | prod |
| Broker log, `proddb_stby` | `$ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/drcproddb_stby.log` | prod2 |
| Trace files (`*.trc`), `proddb` | `$ORACLE_BASE/diag/rdbms/proddb/proddb/trace/` | prod |
| Trace files (`*.trc`), `proddb_stby` | `$ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/` | prod2 |
| Broker view of a member | `DGMGRL> show database <name>;` (lists that member's errors) | either |
| Transport status | `select dest_id, status, error, gap_status from v$archive_dest_status where dest_id = 2;` | primary |
| Apply status | `select name, role, action from v$dataguard_process;` and `v$dataguard_stats` | standby |
| Listener log | `$ORACLE_BASE/diag/tnslsnr/prod/listener/trace/listener.log` | prod |
| Listener log | `$ORACLE_BASE/diag/tnslsnr/prod2/listener/trace/listener.log` | prod2 |
| Observer log | `/home/oracle/fsfo_obs1.log` | obs |
| RMAN duplicate log | `/home/oracle/dup_proddb_stby.log` | prod2 |
| DBCA logs | `$ORACLE_BASE/cfgtoollogs/dbca/proddb/` | prod |
| Installer logs | `/u01/app/oraInventory/logs/` | prod, prod2, obs |
| VM / QEMU log | `/var/log/libvirt/qemu/<vm>.log` (`prod.log`, `prod2.log`, `obs.log`) | KVM host |

`$ORACLE_BASE` is `/u01/app/oracle` on prod, prod2 and obs (set in the `oracle` user's profile, How-To 2.5 step 5). Run `echo $ORACLE_BASE` as `oracle` to check it.

The logs stay with the **database**, not the role: after a switchover, `proddb`'s alert log on prod is the standby's, and `proddb_stby`'s on prod2 is the primary's. Below, "the primary's alert log" means the one on whichever server is the primary at the time.

Error codes and fixes here follow the Oracle AI Database 26ai documentation; the How-To guide's [Oracle documentation (26ai)](Oracle-DataGuard-26ai-HowTo.md#oracle-documentation-26ai) section lists the books.

Show the first `ORA-` errors in an alert log since a given time:

```bash
oracle$ adrci exec="set home diag/rdbms/proddb/proddb; show alert -p \"message_text like '%ORA-%' and originating_timestamp > systimestamp - 1/24\" -term"
```

(Use `diag/rdbms/proddb_stby/proddb_stby` on prod2. `1/24` means the last
hour.)

---

## A. KVM host and VMs

| Symptom | Cause | Fix | Verify (where) |
| --- | --- | --- | --- |
| `virsh net-list` or `virsh list --all` is empty, or "network 'dglab' not found", although the network or VM exists | `virsh` is connected to `qemu:///session` (your private, per-user libvirt), not the host's `qemu:///system`. This is the default for a user other than root. | `host$ export LIBVIRT_DEFAULT_URI=qemu:///system` and add it to `~/.bashrc` (How-To section 2). Anything already created under `qemu:///session` must be created again. | `host$ virsh uri` shows `qemu:///system`. |
| `virsh`: "authentication unavailable: no polkit agent available" or "Permission denied" on `qemu:///system` | Your user isn't in the `libvirt` group, or you haven't logged in again since being added. | Have an administrator run `usermod -aG libvirt <user>`, then log out and back in. | `host$ id -nG` lists `libvirt`; `host$ virsh -c qemu:///system list` works. |
| `virt-install`: "Cannot access storage file ... Permission denied" | The ISO is in your home directory, which `qemu` can't read (permissions or AppArmor). | Upload it into the `VM` pool with `virsh vol-upload` (How-To 2.2). | `host$ virsh vol-list VM` lists `OL9.iso` at `/VM/OL9.iso`. |
| `virt-install`: "Error validating install location: Could not find an installable distribution at URL '/VM/OL9.iso'" (often on a later install, such as obs) | `virt-install --location` reads the ISO as your Linux user, and you can't read it: `ls -l /VM/OL9.iso` shows `-rw-------`, owned by root or `libvirt-qemu`. `vol-create-as` makes volumes with mode 0600, and libvirt changes the owner while a VM uses the ISO. | Make sure no VM still has it attached (`virsh domblklist <vm>` shows `-` for `sda`), then `host$ virsh vol-delete OL9.iso --pool VM` and create it again with mode 0644 (the `vol-create` and `vol-upload` box in How-To 2.2). No `sudo` needed. If you have `sudo`, this also works and is faster: `host$ sudo chown $USER:libvirt-qemu /VM/OL9.iso && sudo chmod 0644 /VM/OL9.iso`. Without the `chmod`, the error comes back after the next install, because libvirt sets the owner back to `libvirt-qemu`. | `host$ head -c1 /VM/OL9.iso >/dev/null && echo readable` prints `readable` (KVM host). |
| `virt-install` or `virsh vol-create-as`: "Storage pool not found", or the disk path isn't in a pool | The `VM` pool wasn't created or isn't running (for example after a host reboot without autostart). | `host$ virsh pool-start VM` then `virsh pool-autostart VM` (How-To 2.2). | `host$ virsh pool-info VM` shows `State: running` and `Autostart: yes`. |
| A VM won't start: "Permission denied" on a file in `/VM`, and `journalctl -k` shows `apparmor="DENIED"` for that file | The VM's AppArmor profile doesn't allow the path. libvirt adds each disk listed in the VM's definition automatically, but not files it can't see from there (for example a backing file, or a disk edited into the XML by hand). | Allow `/VM` for every VM (needs root): `sudo sh -c "echo '/VM/** rwk,' >> /etc/apparmor.d/local/abstractions/libvirt-qemu"` then `sudo systemctl restart libvirtd`. | `host$ virsh start prod` works and no new `apparmor="DENIED"` lines appear in `journalctl -k`. |
| After `virt-install` finishes, `virsh list --all` shows the new VM `shut off` | During the install the VM is set to power off instead of rebooting. `virt-install` restarts it only if you stayed attached to the console; if you pressed `Ctrl+]`, it stays off. Nothing is wrong with the install. | `host$ virsh start <vm>` (How-To 2.4, or 9.7 for obs). | `host$ virsh domstate <vm>` shows `running`, and `ssh-keyscan -t ed25519 <vm>.dg.lab` prints a key line (KVM host). |
| After `virt-install` finishes, the next host command doesn't work: typing gives a `login:` prompt or odd output, and `virsh` or `ping` never runs | `virt-install --console pty` leaves your terminal attached to the VM's serial console after the install reboots it. What you type goes to the VM, not the host. | Press `Ctrl+]` to detach, then run the command again. Reattach later with `virsh console <vm>`. | The prompt is `host$` again; `virsh list` shows the VM `running` (KVM host). |
| `ssh root@prod.dg.lab` says "Permission denied, please try again" for the correct root password, then "Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password)" | Oracle Linux 9 doesn't allow `root` to log in over SSH with a password: the `sshd` default is `PermitRootLogin prohibit-password`, and the kickstart `rootpw` line doesn't change the default. The password is fine. | Log in as `root` on the serial console instead: `host$ virsh console prod` (or `prod2`, `obs`), press Enter, log in, and press `Ctrl+]` to detach afterwards (How-To 2.5 step 1). After step 1, log in as `oracle` over SSH and use `sudo`. | The console login works; after step 1, `host$ ssh oracle@prod.dg.lab` logs in and `oracle$ sudo sshd -T \| grep -i permitrootlogin` prints `permitrootlogin without-password` (that VM). |
| `virsh console prod` fails with "error: operation failed: Active console session exists for this domain" | Only one client can attach to a VM's serial console at a time. Another terminal is still attached: usually the `virt-install` terminal, an earlier `virsh console` that was never detached with `Ctrl+]`, or a `virt-manager` window open on the VM (`virt-manager` holds the serial console while the window is open). | Press `Ctrl+]` in the other terminal or close the VM's `virt-manager` window, or take the console over: `host$ virsh console prod --force` (disconnects the other session). Press Enter for the `login:` prompt. | `host$ virsh console prod` shows `prod login:` after Enter (KVM host). |
| On the KVM host, `ping` or `ssh` says "obs.dg.lab: Name or service not known" (or `prod`/`prod2`), although the VM is running and its IP answers | The `dglab` network's DNS (`virsh net-update ... dns-host`) answers only the VMs. The host resolves lab names from its own `/etc/hosts`, which doesn't list that VM. | `host$ sudo sh -c "echo '192.168.200.13 obs.dg.lab obs' >> /etc/hosts"` (use the VM's own address and names; How-To 2.1 and 9.7). | `host$ getent hosts obs.dg.lab` returns 192.168.200.13 (KVM host). |
| `virt-install`: "network 'dglab' is not active" | The network was defined but not started, or not set to autostart after a host reboot. | `host$ virsh net-start dglab` then `virsh net-autostart dglab`. | `host$ virsh net-list --all` shows `dglab active yes`. |
| `sudo apt install pykickstart`: "E: Unable to locate package pykickstart" | Recent Ubuntu releases (26.04) don't package `pykickstart`. `pip install` into the system Python is blocked too ("externally-managed-environment"). | Install it into a virtual environment, no `sudo` needed: `host$ python3 -m venv ~/.venvs/pykickstart && ~/.venvs/pykickstart/bin/pip install pykickstart` (How-To 2.3). | `host$ ~/.venvs/pykickstart/bin/ksvalidator -v RHEL9 ks-prod.cfg` prints only "Checking kickstart file" (KVM host). |
| Installer drops to the interactive menu instead of running the kickstart | `inst.ks=file:/<name>` doesn't match the file name given to `--initrd-inject`. | Both must use the same basename (`ks-prod.cfg`). Run `virt-install` again. | The install runs without prompts. |
| Kickstart error "Unable to allocate requested partition scheme" | The VM doesn't have four disks (`vda`–`vdd`), or a disk is smaller than the partitions need. | Check the four `--disk` lines (How-To 2.4). Delete the VM and its disks, then reinstall. | `host$ virsh domblklist prod` lists `vda vdb vdc vdd`. |
| Nothing shows on the console during the install | `--graphics none` without `console=ttyS0` in `--extra-args`. | Add `console=ttyS0,115200n8` to `--extra-args`. | `host$ virsh console prod` shows the installer. |
| `dnf` fails inside a VM; can't reach the internet | NAT not working: wrong gateway or nameserver, or IP forwarding / the firewall on the host. | The gateway and nameserver must both be `192.168.200.1` (kickstart `network` line). On the Ubuntu host, check `sysctl net.ipv4.ip_forward` is `1`, and that `ufw` isn't dropping forwarded traffic: with `ufw` enabled, set `DEFAULT_FORWARD_POLICY="ACCEPT"` in `/etc/default/ufw` (or add `ufw route allow` rules for `virbr-dg`), then `sudo ufw reload`. | `oracle$ ping -c2 192.168.200.1` and `oracle$ getent hosts yum.oracle.com` (both VMs). |
| `hostname -f` returns `localhost` or the wrong name | The hostname wasn't set, or `/etc/hosts` maps it to 127.0.0.1. | `oracle$ sudo hostnamectl set-hostname prod.dg.lab` (or `prod2.dg.lab`). Keep only the 192.168.200.x lines for the lab hosts in `/etc/hosts`. | `oracle$ hostname -f` and `getent hosts $(hostname -f)` return the 192.168.200.x address. |
| Guests are very slow; host is swapping | Host RAM is overcommitted (two 32 GB guests need a 72 GB+ host). | Add host RAM, or reduce the VM memory **and** the SGA together. | `host$ free -g` shows free memory with both VMs running; `host$ vmstat 5` shows `si`/`so` near 0. |
| `HugePages_Total` is lower than 8250 | Memory was already fragmented when `sysctl` ran. | Reboot the VM so the pages are reserved at boot. | `oracle$ grep HugePages_Total /proc/meminfo` shows 8250 (that VM). |
| `cat /sys/devices/system/clocksource/clocksource0/current_clocksource` shows `kvm-clock` | The kernel arguments `clocksource=tsc tsc=reliable` are missing (kickstart `bootloader --append` didn't include them). | `oracle$ sudo grubby --update-kernel=ALL --args="clocksource=tsc tsc=reliable"` then reboot (How-To 3.5). | `oracle$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource` shows `tsc` (that VM). |
| `transparent_hugepage/enabled` still shows `[always]` | The kernel argument is missing (kickstart `bootloader --append` was skipped). | `oracle$ sudo grubby --update-kernel=ALL --args="transparent_hugepage=never"` then reboot. | `oracle$ cat /sys/kernel/mm/transparent_hugepage/enabled` shows `[never]` (that VM). |
| `chronyc tracking` shows "Leap status: Not synchronised" | No NTP server is reachable. | Check the VM can reach the internet (above), or add `server 192.168.200.1 iburst` to `/etc/chrony.conf` if the host serves NTP. Then `sudo systemctl restart chronyd`. | `oracle$ chronyc sources` shows a `^*` line (both VMs). |
| `sudo` says "oracle is not in the sudoers file. This incident will be reported." | `oracle` isn't in the `wheel` group (How-To 2.5 step 1 was skipped or ran before the guide added `usermod`), or the login session started before `oracle` joined `wheel`. | Log in as `root` on the serial console (`host$ virsh console prod`, or the VM that reported the error; press Enter for the `login:` prompt), run `root# usermod -aG wheel oracle`, then log out of every `oracle` session and log in again. | `oracle$ id -nG` lists `wheel`, and `oracle$ sudo whoami` prints `root` (that VM). |
| `sudo cat >> /etc/hosts <<'EOF'` (or `sudo echo ... > file`) says "Permission denied" | The shell opens the file named after `>>` or `>` as `oracle`, before `sudo` runs. `sudo` raises only the command, not the redirection. | Write through `tee`: `oracle$ sudo tee -a /etc/hosts >/dev/null <<'EOF'` to append, or `sudo tee <file>` to overwrite (How-To 2.5 steps 2 and 3). | `oracle$ tail -3 /etc/hosts` shows the new lines (that VM). |
| Tab doesn't complete options for `systemctl`, `dnf` or `firewall-cmd`, only file names | The `bash-completion` package is missing, or the shell started before the package was installed. | `oracle$ sudo dnf -y install bash-completion` (How-To 2.5 step 1; 9.7 on obs), then log out and log in again. | `oracle$ rpm -q bash-completion` prints a version, and `systemctl st` + Tab offers `start`, `status` and `stop` (that VM). |
| `ulimit -l` as `oracle` is below 16896000 | The preinstall package's limits aren't applied (not installed, or you're in an old login session). | Install the preinstall package (How-To 2.5 step 1), then log in again. | `oracle$ ulimit -l` shows at least 16896000 (both VMs). |

---

## B. Oracle software install

| Symptom | Cause | Fix | Verify (where) |
| --- | --- | --- | --- |
| `PRVE-10350` Current clock source is not set to the expected value [Expected = "tsc" ; Found = "kvm-clock"] | The VM uses KVM's default clock source; Oracle's check expects the CPU's TSC. | If `/sys/devices/system/clocksource/clocksource0/available_clocksource` lists `tsc`: `oracle$ sudo grubby --update-kernel=ALL --args="clocksource=tsc tsc=reliable"`, reboot, and run the check again (How-To 3.5 on prod and prod2, 9.7 on obs). Run it on the server that reported it. If it doesn't, leave `kvm-clock`: the check is IGNORABLE. | `oracle$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource` shows `tsc`, then `oracle$ ./runInstaller -executePrereqs -silent -responseFile ~/db_swonly.rsp` passes (that server). |
| `[INS-13013]` / `[INS-13014]` target environment does not meet requirements | A prerequisite check failed: kernel parameter, limit, package, swap, hostname. | Read the failed checks in the installer log (`/u01/app/oraInventory/logs/`) and fix each one (How-To 3.5 table). Don't use `-ignorePrereqFailure`. | `oracle$ ./runInstaller -executePrereqs -silent -responseFile ~/db_swonly.rsp` passes (that server). |
| `unzip` errors or missing files; installer fails with "file not found" | The download is incomplete or corrupt. | Download again and compare `sha256sum` with the download page. | `host$ sha256sum <DB_ZIP>` matches, and so does the copy on each VM. |
| Installer ignores a setting (wrong edition, wrong groups) | The response-file parameter name differs in your release, so the `sed` didn't change anything. | List the names your template uses (How-To 3.4) and set the matching ones. | The `grep` in How-To 3.4 prints 12 lines with your values (that server). |
| `ORA-27140: attach to post/wait facility failed` or permission errors when users other than `oracle` connect | `root.sh` wasn't run, so the `oracle` binary isn't setuid. | `oracle$ sudo /u01/app/oracle/product/26ai/dbhome_1/root.sh` | `oracle$ ls -l $ORACLE_HOME/bin/oracle` shows `-rwsr-s--x` (that server). |
| `[WARNING] [INS-32047]` The location (/u01/app/oraInventory) specified for the central inventory is not empty | Expected: the 3.5 prerequisite check (or an earlier install attempt) wrote logs into `/u01/app/oraInventory/logs`. | Nothing to fix. Let the install continue, and don't empty the inventory directory. | The installer ends with `Successfully Setup Software` (that server). |
| `/etc/oraInst.loc` missing; a later `opatch` or install can't find the inventory | `orainstRoot.sh` wasn't run. | `oracle$ sudo /u01/app/oraInventory/orainstRoot.sh` | `oracle$ cat /etc/oraInst.loc` shows `inventory_loc=/u01/app/oraInventory` (that server). |
| `opatch lspatches` differs between prod and prod2 | Different images or RUs, or `-applyRU` was used on only one server. | Bring the lower server up to the same RU (or reinstall it from the same image and RU) **before** creating databases. | How-To 3.7 `diff` prints `PATCH LEVELS MATCH` (on prod). |
| OPatch reports it is too old for the RU | The OPatch bundled in the image is older than the RU needs. | Replace `$ORACLE_HOME/OPatch` with the latest patch 6880880 (How-To 3.3). | `oracle$ $ORACLE_HOME/OPatch/opatch version` shows the same new version on both servers. |

---

## C. Creating the primary (DBCA)

| Symptom | Cause | Fix | Verify (where) |
| --- | --- | --- | --- |
| Instance won't start: `ORA-27137: unable to allocate large pages to create a shared memory segment` | `USE_LARGE_PAGES=ONLY` and not enough free HugePages, or `memlock` is too low. | Set `vm.nr_hugepages` to (SGA in MB / 2) + 50, run `sudo sysctl --system` (reboot if it doesn't reach the target), and check `memlock` (stage A). | `oracle$ grep HugePages_Free /proc/meminfo` ≥ 8250 before startup; after startup, `$ORACLE_BASE/diag/rdbms/proddb/proddb/trace/alert_proddb.log` says 100% of the SGA is in large pages (prod). |
| `ORA-27102: out of memory` at startup | The SGA is larger than the OS allows (`memlock`, `shmall`/`shmmax`), or larger than the VM's free memory. | Check the preinstall package is installed and `ulimit -l`. Don't set SGA + PGA limit near total RAM. | `SQL> startup` works; `show parameter sga_target` shows 16G (prod). |
| `ORA-00845: MEMORY_TARGET not supported on this system` | Automatic Memory Management (`MEMORY_TARGET`) was chosen. It can't use HugePages. | Use `-memoryMgmtType AUTO_SGA` with `sga_target`/`pga_aggregate_target` (How-To 4.2), and set `memory_target=0`. | `SQL> show parameter memory_target` is 0 (prod). |
| `[DBT-11211]` The Automatic Memory Management option is not allowed when total physical memory is greater than 4 GB | Same as above: AMM was requested. | Use `AUTO_SGA` (How-To 4.2). | DBCA runs past the memory checks. |
| `[DBT-06801]` Specified Fast Recovery Area size is less than the recommended value | A warning; the recovery area is smaller than DBCA's estimate. | Fine for the lab at 90 GB. Raise `-recoveryAreaSize` if `/u03/fra` is bigger. | DBCA continues; `show parameter db_recovery_file_dest_size` shows 90G (prod). |
| `sga_target` / PGA values aren't what was asked for | DBCA's memory type overrode the `-initParams` values. | `alter system set sga_target=16G sga_max_size=16G pga_aggregate_target=4G pga_aggregate_limit=8G scope=spfile;` then restart. | `SQL> show parameter sga_target` and `show parameter pga_aggregate` (prod). |
| After a restart, connecting to `pdb1` gives `ORA-01109: database not open` | No saved state for `pdb1`. | `SQL> alter pluggable database pdb1 open;` then `alter pluggable database pdb1 save state;` | Restart the CDB; `select name, open_mode from v$pdbs` shows `PDB1 READ WRITE` (prod). |
| `alter pluggable database pdb1 open` fails with `ORA-65019: pluggable database PDB1 already open` | `pdb1` is already open; DBCA opens `pdb1` when DBCA creates the database. Nothing is wrong. | None. Run the next statement (`alter pluggable database pdb1 save state`); in a `sqlplus` here-document the next statement runs anyway. | `select name, open_mode from v$pdbs` shows `PDB1 READ WRITE` (the server where the error appeared). |
| `ORA-12514` connecting to `PDB1` | The listener isn't running, or the database hasn't registered yet. | `oracle$ lsnrctl start`, then `SQL> alter system register;` | `oracle$ lsnrctl status` lists service `pdb1` as `READY` (prod). |

---

## D. Primary prep and Oracle Net

| Symptom | Cause | Fix | Verify (where) |
| --- | --- | --- | --- |
| `alter database flashback on` fails with `ORA-38706` / `ORA-38709` | No recovery area configured. | `alter system set db_recovery_file_dest_size=90G; alter system set db_recovery_file_dest='/u03/fra';` then retry. | `select flashback_on from v$database` is `YES` (prod). |
| `ORA-01156` when adding standby redo logs | Run on a standby while redo apply is running. | `DGMGRL> edit database proddb_stby set state='APPLY-OFF';`, add the logs, then `set state='APPLY-ON'`. | `select count(*) from v$standby_log` is 4 (that database). |
| Standby's alert log (prod2: `$ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/alert_proddb_stby.log`): "No standby redo logfiles of size N blocks available" | Standby redo logs are missing or a different size from the online logs. | Drop and re-add them at exactly the online log size (1 GB), with one more group than the online logs (How-To 5.3). Do it on **both** databases. | `select bytes/1024/1024 from v$standby_log` all 1024 on both; `v$log` also 1024. |
| `TNS-12541: no listener` / `ORA-12541: Cannot connect. No listener at host ... port 1521` (often right after a VM restart or snapshot revert) | The listener isn't started on the target server (it doesn't start at boot in this lab), or port 1521 is blocked. | `oracle$ lsnrctl start` on the target; `oracle$ sudo firewall-cmd --permanent --add-port=1521/tcp && sudo firewall-cmd --reload`. | `oracle$ tnsping PRODDB_STBY` returns OK (from the **other** server). |
| `ORA-12170` / `TNS-12535` connect timeout | A firewall drops the packets (instead of refusing them), or the address is wrong. | Open 1521/tcp on the target (above). Check the IP in `tnsnames.ora`. | `oracle$ tnsping` to the other server returns OK in a few ms. |
| `ORA-12154: could not resolve the connect identifier` | The alias is missing from `tnsnames.ora` on the server you're connecting **from**, or there's a typo. | Copy the identical `tnsnames.ora` to both servers (How-To 5.6). | `oracle$ tnsping PRODDB` and `tnsping PRODDB_STBY` both resolve (on **both** servers). |
| `ORA-12545` / `TNS-12545` target host or object does not exist | The hostname in `tnsnames.ora` doesn't resolve on this server. | Add both hosts to `/etc/hosts` (How-To 2.5 step 2). | `oracle$ getent hosts prod.dg.lab prod2.dg.lab` (both servers). |
| `ORA-12514: listener does not currently know of service` | The service isn't registered, or there's a typo in `SERVICE_NAME`/`GLOBAL_DBNAME`. | Running database: `alter system register;`. Static service: fix `listener.ora`, then `lsnrctl reload`. | `oracle$ lsnrctl status` lists the exact service name (target server). |
| `lsnrctl status` doesn't show `proddb_DGMGRL` / `proddb_stby_DGMGRL` | `listener.ora` was edited after the listener started, or `SID_LIST_LISTENER` doesn't match the listener's name. | `oracle$ lsnrctl reload`. The listener is named `LISTENER`, so the list must be `SID_LIST_LISTENER`. | `oracle$ lsnrctl status` shows the `_DGMGRL` service with status `UNKNOWN` (that server). |
| `TNS-01155: Incorrectly specified SID_LIST_LISTENER parameter` | A syntax error (unbalanced parentheses) in `listener.ora`. | Fix the file; compare it with How-To 5.5. | `oracle$ lsnrctl reload` gives no error (that server). |
| `TNS-12542: address already in use` on `lsnrctl start` | A listener is already running on 1521 (possibly from another home). | `oracle$ lsnrctl status` to see which; stop the old one. | `oracle$ sudo ss -ltnp` shows one `tnslsnr` on 1521 (that server). |
| `ORA-01017: invalid username/password` for `sys@PRODDB as sysdba` from prod2 | Wrong password, or `REMOTE_LOGIN_PASSWORDFILE` isn't `EXCLUSIVE`, or the password file is missing. | Check the parameter and `$ORACLE_HOME/dbs/orapwproddb`. Reset the password only with `alter user sys identified by ...` (it updates the file). | `oracle$ sqlplus sys@PRODDB as sysdba` works **from prod2**. |

---

## E. RMAN duplicate (building the standby)

Find the **first** error: `oracle$ grep -nE 'RMAN-|ORA-' /home/oracle/dup_proddb_stby.log | head`
(prod2), then read prod2's alert log at the same time:
`$ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/alert_proddb_stby.log`.

| Symptom | Cause | Fix | Verify (where) |
| --- | --- | --- | --- |
| `tmux new -s dup` on prod2: "-bash: tmux: command not found" | `tmux` was installed only on prod (for DBCA). Older copies of the guide installed it in section 4.1 on prod only. | `oracle$ sudo dnf -y install tmux` on prod2 (How-To 2.5 installs it on both servers). | `oracle$ tmux -V` prints a version (prod2). |
| `ORA-12528: listener: all appropriate instances are blocking new connections` | The auxiliary is in `NOMOUNT` and there's no static `proddb_stby` entry. | Add the static `proddb_stby` entry to prod2's `listener.ora` (How-To 5.5), then `lsnrctl reload`. | `oracle$ sqlplus sys@PRODDB_STBY as sysdba` connects to the `STARTED` instance (from prod2). |
| `RMAN-04006: error from auxiliary database: ORA-01017` | The password file on prod2 is missing, misnamed, or not a copy of the primary's. | `scp` prod's `orapwproddb` to prod2 as `orapwproddb_stby` (How-To 6.1). | `md5sum` of both files match; `sqlplus sys@PRODDB_STBY as sysdba` works (prod2). |
| `ORA-17627` / `ORA-17629`: cannot connect to the remote database server | The auxiliary pulls from the primary by its connect string, and `PRODDB` doesn't resolve or connect **from prod2**. | Fix `tnsnames.ora` on prod2 and the network (stage D). | `oracle$ sqlplus sys@PRODDB as sysdba` works **from prod2**. |
| `ORA-27137` when RMAN restarts the auxiliary | The standby inherits `USE_LARGE_PAGES=ONLY`, and prod2 has no (or too few) HugePages. | Configure HugePages on prod2 (How-To 2.5 step 3). | `oracle$ grep HugePages_Free /proc/meminfo` ≥ 8250 with no instance running (prod2). |
| `ORA-00205: error in identifying control file` / `ORA-27040: file create error` | A control-file directory from How-To 6.2 doesn't exist. | `oracle$ mkdir -p /u02/oradata/PRODDB_STBY/controlfile /u03/fra/PRODDB_STBY/controlfile` | `ls -ld` on both directories shows `oracle` as owner (prod2). |
| `startup` on the standby shows `ORA-32004: obsolete or deprecated parameter(s) specified for RDBMS instance`, but the instance starts | The duplicate set `AUDIT_FILE_DEST`, which is deprecated in 26ai (older versions of the How-To did this). Find it with `select name, value from v$parameter where isdeprecated = 'TRUE' and isdefault = 'FALSE';` | On prod2: `alter system reset audit_file_dest scope=spfile;` then restart the standby at the next convenient time (`shutdown immediate`, `startup mount`). Keep the `adump` directory: it's the default location. | The `isdeprecated` query returns `no rows selected`, and the next `startup mount` shows no `ORA-32004` (prod2). |
| `ORA-09925: Unable to create audit trail file` | The audit directory doesn't exist. | `oracle$ mkdir -p $ORACLE_BASE/admin/proddb_stby/adump` | `ls -ld` shows it, owned by `oracle` (prod2). |
| `ORA-01261: Parameter db_recovery_file_dest destination string cannot be translated` | `/u03/fra` is missing or not writable on prod2. | `oracle$ sudo mkdir -p /u03/fra && sudo chown oracle:oinstall /u03/fra` | `oracle$ touch /u03/fra/x && rm /u03/fra/x` (prod2). |
| `ORA-19504` / `ORA-27040` failed to create file under `/u02/oradata` | Permissions on `/u02/oradata`, or the disk is full. | `oracle$ sudo chown -R oracle:oinstall /u02`; check `df -h /u02/oradata`. | `oracle$ touch /u02/oradata/x && rm /u02/oradata/x` (prod2). |
| `RMAN-05001: auxiliary file name ... conflicts with a file used by the target database` | `nofilenamecheck` is missing. | Add `nofilenamecheck` to the `duplicate` command (How-To 6.6). | The duplicate gets past the restore step. |
| prod2's alert log shows `ORA-00313: open failed for members of log group N of thread 1` (often with `ORA-00312` and `ORA-27037`) near the end of the duplicate | Expected. RMAN runs `alter database clear logfile group N` for each redo log group; the standby control file lists log files that don't exist on prod2 yet, so the open fails before the clear creates the file. | None, when every such group is followed by `Completed: alter database clear logfile group N` and the duplicate finished. If `Completed` is missing for a group, check that `/u02/oradata` and `/u03/fra` are writable (rows above). | `grep -c 'Finished Duplicate Db' /home/oracle/dup_proddb_stby.log` prints 1, and `grep -E 'ORA-00313\|Completed: alter database clear logfile' alert_proddb_stby.log` shows a `Completed` line for every group (prod2). |
| `RMAN-06136: Oracle error from auxiliary database` | A wrapper: the real error is the `ORA-` right after it. | Look up that `ORA-` in this table. | — |
| On retry, `startup nomount` uses the wrong settings, or fails with `ORA-27137` | A partial `spfileproddb_stby.ora` from the failed attempt is used before the pfile. | `shutdown abort`, remove `$ORACLE_HOME/dbs/spfileproddb_stby.ora`, clean `/u02/oradata/PRODDB_STBY` and `/u03/fra/PRODDB_STBY` (**prod2 only**), recreate the control-file directories, and restart from How-To 6.4. | `SQL> show parameter spfile` is empty after `startup nomount` (prod2). |
| After the duplicate, `v$standby_log` on prod2 is empty | The primary had no standby redo logs when the duplicate ran. | Add 4 × 1 GB standby logs on prod2 (How-To 6.7 has the boxes: stop Redo Apply, then add the logs; the broker starts Redo Apply in How-To section 7). | `select count(*) from v$standby_log` is 4 (prod2). |
| The standby's DBID is different from the primary's | Not created as a standby duplicate (`for standby` missing), or DBCA was run on prod2. | Rebuild: clean prod2 and redo How-To section 6. | `select dbid from v$database` matches (prod and prod2). |
| `alter database flashback on` on the new standby fails with `ORA-38706` / `ORA-38788: More standby database recovery is needed` | The standby's datafiles, fresh from the RMAN duplicate, still need redo applied before they're consistent, and Redo Apply hasn't run yet. | Leave Flashback off until the broker is enabled and Redo Apply is running (How-To 7.4), then run `alter database flashback on` on prod2. If that gives `ORA-01153`, set `APPLY-OFF` in `DGMGRL`, turn Flashback on, then `APPLY-ON`. | `select flashback_on from v$database` is `YES` (prod2). |

---

## F. Data Guard broker

| Symptom | Cause | Fix | Verify (where) |
| --- | --- | --- | --- |
| `ORA-16525: the Oracle Data Guard broker is not yet available` | `DG_BROKER_START` is `FALSE`, or `DMON` has only just started. | `SQL> alter system set dg_broker_start=true scope=both;` on **that** database; wait a few seconds. | `oracle$ ps -ef` shows `ora_dmon_<SID>` (that server). |
| `ORA-16596: member not part of the Oracle Data Guard broker configuration` | `DGMGRL` is connected to a database not yet added, or the name used is wrong. | `show configuration` to list members; use the `DB_UNIQUE_NAME` exactly. | `DGMGRL> show configuration;` lists both members. |
| `ORA-16698: member has a LOG_ARCHIVE_DEST_n parameter with SERVICE attribute set` | `LOG_ARCHIVE_DEST_2` (or another) was set by hand. | `SQL> alter system set log_archive_dest_2='' scope=both;` on the database that has it, then retry. | `SQL> show parameter log_archive_dest_2` is empty before `ADD DATABASE` (both). |
| `ORA-16642: DB_UNIQUE_NAME mismatch` | The name in `ADD DATABASE` doesn't match the standby's `DB_UNIQUE_NAME`. | `add database proddb_stby as connect identifier is PRODDB_STBY;` | `SQL> show parameter db_unique_name` on prod2 is `proddb_stby`. |
| `ORA-16625: cannot reach member` | Network problem between the broker and that member (listener, `tnsnames.ora`, firewall). | Fix the network (stage D). Test from **both** servers. | `DGMGRL> validate network configuration for all;` passes. |
| `ORA-16664: unable to receive the result from a member` | That member's broker can't be reached: instance down, `DMON` not running, or network. | Start the instance (`startup mount` on a standby) and check `DG_BROKER_START`. | `DGMGRL> show database <name>;` shows a status, not an error. |
| `ORA-16532: Oracle Data Guard broker configuration does not exist` | Connected to a database with no configuration file (wrong database, or the `dr1/dr2*.dat` files were removed). | Connect to the right database. If the files are lost on both, recreate the configuration (How-To 7.2–7.4). | `DGMGRL> show configuration;` works. |
| Right after `enable configuration`, `v$archive_dest_status.gap_status` for `dest_id = 2` on prod is `RESOLVABLE GAP` | Normal at first: prod generated redo during the duplicate and before transport started, so prod2 is missing a few archived logs. Gap resolution fetches the missing logs through `FAL_SERVER`. | Wait a minute. If the gap stays, read both alert logs for the missing sequence numbers and check that `fal_server` on prod2 is `PRODDB`. `UNRESOLVABLE GAP`: the log is gone from prod; restore the log with RMAN on prod, or rebuild the standby (How-To 6). | `select * from v$archive_gap;` returns no rows (prod2), and `gap_status` is `NO GAP` (prod). |
| `ORA-16714` / `ORA-16792`: property value is inconsistent with the member setting | A broker-managed parameter was changed with `ALTER SYSTEM`. | `DGMGRL> show database proddb InconsistentLogXptProps;` (redo transport properties) and `DGMGRL> validate database proddb_stby spfile;` (parameter differences) name it. Set the value back through `DGMGRL` (`edit database ... set property ...`). The older `InconsistentProperties` property isn't in 26ai: `show database ... InconsistentProperties` fails with `ORA-16606: unable to find property`. | `show configuration` is `SUCCESS`; `InconsistentLogXptProps` lists nothing. |
| `ORA-16809: multiple warnings detected` / `ORA-16810: multiple errors or warnings detected` | A summary code. Right after a switchover, failover or reinstatement it's often a stale status recorded while a database was restarting (note `status updated NN seconds ago`). | Run `show configuration` again after a minute. If it stays, `DGMGRL> show database <name>;` and `show database <name> StatusReport;` list the real errors. Fix the oldest. | `show configuration` is `SUCCESS`; `show database <name>` shows `Database Status: SUCCESS`. |
| `validate static connect identifier` fails | The `_DGMGRL` static entry is missing or misspelled, or `StaticConnectIdentifier` points at the wrong host. | Fix `listener.ora` (How-To 5.5) and `lsnrctl reload`. | `DGMGRL> validate static connect identifier for all;` passes. |
| `dgmgrl /` works for `show`, but `switchover`/`validate` fails with `ORA-01017` | OS authentication gives `DGMGRL` no credentials for the **other** database. | Always connect with `dgmgrl sys@PRODDB` (or `sys@PRODDB_STBY`). | The command completes. |
| `dgmgrl` prints `Invalid option.` and the `CONNECT` syntax help, then continues (often with `Connected to "proddb"` after it) | `dgmgrl` was started with `/nolog`. That's a SQL\*Plus option: `DGMGRL` reads `/nolog` as a connect string, rejects it, and then runs the here-document's own `connect` line. Earlier versions of the How-To had this. | Start it as `dgmgrl -silent <<EOF`, without `/nolog`. Nothing needs undoing: the commands after the `connect` line ran normally. | The box prints `Connected to "proddb"` with no `Invalid option.` (either server). |

---

## G. Redo transport and apply (day to day)

Check transport first (on the **primary**), then apply (on the
**standby**). Transport errors explain most apply lag.

| Symptom | Cause | Fix | Verify (where) |
| --- | --- | --- | --- |
| `ORA-16855: transport lag has exceeded specified threshold` / `ORA-16857: member disconnected from redo source for longer than specified threshold` | Redo isn't arriving. The real reason is in `v$archive_dest_status.error` on the primary. | Read that error and fix it (rows below). Normal for a minute after `ENABLE CONFIGURATION`, a restart or a snapshot. | `select status, error from v$archive_dest_status where dest_id=2;` is `VALID` with no error (primary). |
| Destination error `ORA-16191: Primary log shipping client not logged on standby` (often with `ORA-01017`) | The password files differ (recreated with `orapwd`, or `SYS` password changed on one side). | Copy the primary's password file to the standby again (How-To 6.1), keeping the standby's file name. | Transport status `VALID` after the next log switch (primary). |
| Destination error `ORA-12541` / `ORA-12514` / `ORA-12170` | The primary can't reach the standby's listener. | Fix the listener, firewall or `tnsnames.ora` **on the primary's side** (stage D). | `oracle$ tnsping PRODDB_STBY` from the primary server. |
| `ORA-03113` / `ORA-03135` in a `tt0n` trace file on prod, only at the times prod2 restarted (snapshot conversion, `APPLY-OFF`/`APPLY-ON`, `TRANSPORT-OFF`/`TRANSPORT-ON`) | The redo transport process lost the connection while prod2 restarted. Expected. | None: transport reconnects by itself. | `select dest_id, status, error, gap_status from v$archive_dest_status where dest_id = 2;` shows `VALID`, no error, `NO GAP` (prod). |
| prod2's alert log shows `ORA-01186` / `ORA-01157` / `ORA-01110` for `o1_mf_temp_%u_.tmp` files (file numbers 201 and up) | The RMAN duplicate doesn't copy temp files, so the standby control file lists temp files that don't exist yet. The database checks the files when the database opens (snapshot standby, or after a role change). Expected. | None. Oracle creates the temp files when the database opens. If a **datafile** (file number below 201, not `.tmp`) is named, that's a real problem: see the `ORA-01111`/`ORA-01274` rows. | `select name from v$tempfile;` (prod2) lists only `.tmp` files, and the errors name no datafile. |
| Destination error `ORA-03113` / `ORA-03135`, coming and going | The network drops idle connections. | Add `SQLNET.EXPIRE_TIME = 10` to `sqlnet.ora` on both servers. | No new `ORA-03135` in the primary's alert log (`$ORACLE_BASE/diag/rdbms/proddb/proddb/trace/alert_proddb.log` on prod, or `$ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/alert_proddb_stby.log` on prod2 after a switchover). |
| Commit test (How-To 8.3): the applied sequence on prod2 is lower than the sequence noted on prod | Apply hasn't reached the log yet (usually seconds), or less often Redo Apply is stopped (`MRP0` missing) or redo isn't arriving. | Wait 10 seconds and query again. If the number is still lower, check `v$dataguard_process` (`PR0n` rows `APPLYING_LOG`, `MRP0` present) and the lags on prod2. | `select max(sequence#) from v$archived_log where applied = 'YES';` on **prod2** equals the noted sequence. |
| `CURRENT_SCN` on prod2 stays below an SCN noted on prod before a commit, although transport lag and apply lag are both 0 | On a mounted 26ai standby, `v$database.current_scn` can trail the redo actually applied. Nothing is wrong. | Compare log sequence numbers instead (How-To 8.3). | The applied sequence on prod2 matches the sequence archived on prod after the commit (prod2). |
| After a snapshot standby is converted back (How-To 8.4), `show database proddb_stby` shows Transport Lag and Apply Lag at 0 seconds but Database Status `WARNING` with `ORA-16853` and `ORA-16855` | The warnings describe the lag from just after the conversion. The broker re-checks warnings on a periodic health check, so the warnings can stay for a few minutes after the lags reach 0. | None. Run `show database proddb_stby;` again every minute. | Database Status is `SUCCESS` and the warnings are gone (`DGMGRL`, prod). |
| `ORA-16853: apply lag has exceeded specified threshold` while transport lag is 0 | Redo arrives but isn't applied fast enough, or apply is stopped. | Check `v$dataguard_process` for `MRP0`. If it's present, the standby is slow: check disk I/O and CPU on prod2. | `select name, value from v$dataguard_stats where name='apply lag';` returns to about 0 (standby). |
| `ORA-16766: Redo Apply is stopped` | Apply stopped because of an error, or was left `APPLY-OFF`. | Read the standby's alert log (`$ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/alert_proddb_stby.log` on prod2, or `$ORACLE_BASE/diag/rdbms/proddb/proddb/trace/alert_proddb.log` on prod after a switchover) for the error that stopped `MRP0`, fix it, then `DGMGRL> edit database proddb_stby set state='APPLY-ON';` | `v$dataguard_process` shows `MRP0` (action `IDLE` is normal) and `PR0n` rows `APPLYING_LOG` (standby). |
| No standby log is ever `ACTIVE`; apply is always one log behind | Real-time apply isn't in use: standby redo logs are missing or the wrong size. | See stage D (standby redo log size). | `select recovery_mode from v$archive_dest_status where dest_id=2;` on the **primary** shows `MANAGED REAL TIME APPLY`. |
| Primary hangs on commit or log switch: `ORA-00257: Archiver error` / `ORA-19809` / `ORA-19815` (recovery area full) | `/u03/fra` is full of archived logs and Flashback logs. | Set the deletion policy (How-To 8.7). Then free space: `RMAN> delete noprompt archivelog all completed before 'sysdate-1';` (only logs already applied), or raise `db_recovery_file_dest_size` if the disk has room. | `select space_used, space_reclaimable, space_limit from v$recovery_file_dest;` well under the limit (that server). |
| Standby apply stops with `ORA-01111` / `ORA-01274` and an `UNNAMED` datafile | A datafile was added on the primary while `STANDBY_FILE_MANAGEMENT=MANUAL`. | On the standby: `alter system set standby_file_management=AUTO;` then `alter database create datafile '<UNNAMED file name>' as new;` then restart apply. | `select name from v$datafile where name like '%UNNAMED%'` returns nothing; `MRP0` is applying (standby). |
| Reading data on the standby (after a role change) gives `ORA-01578` / `ORA-26040` (block was loaded using NOLOGGING) | `NOLOGGING` operations ran on the primary while force logging was off. | Turn on force logging on the primary (How-To 5.1). Then on the standby: `RMAN> recover database from service PRODDB nonlogged block;` (with apply stopped). | `select force_logging from v$database` is `YES` (primary); `select count(*) from v$nonlogged_block` is 0 (standby). |
| `v$archive_dest_status.gap_status` shows a gap that doesn't close | A missing archived log can't be sent: deleted on the primary, or `FAL_SERVER` is wrong. | Check `show parameter fal_server` on the standby (should be `PRODDB`). If the log is gone from the primary, roll the standby forward: `RMAN> recover standby database from service PRODDB;` (on the standby, apply off). | `gap_status` is `NO GAP` (primary); apply lag about 0 (standby). |
| Standby's alert log (prod2: `$ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/alert_proddb_stby.log`): `ORA-16401: archive log rejected by Remote File Server (RFS)` | Usually harmless: the standby already has that log (often after a gap was resolved). | None if the lag is 0. | `DGMGRL> show database proddb_stby;` shows `SUCCESS`. |
| Apply lag grows during load and takes a long time to recover | The standby can't apply as fast as the primary generates redo (disk, CPU or memory). | Check the VM's disk cache settings (`cache=none,io=native`) and host I/O. Compare the active apply rate with the redo rate. | `select item, sofar from v$recovery_progress where item like '%Apply Rate%';` (standby). |
| `show configuration` shows "Snapshot standby database" | The snapshot-standby test (How-To 8.4) wasn't converted back. | `DGMGRL> convert database proddb_stby to physical standby;` | `show configuration` shows `Physical standby database`, `SUCCESS`. |

---

## H. Switchover, failover, reinstate, FSFO

| Symptom | Cause | Fix | Verify (where) |
| --- | --- | --- | --- |
| `validate database` says `Ready for Switchover: No` | Apply lag, missing standby logs, Flashback off, or a static connect identifier problem. The output names it. | Fix what it names (stages D, F, G). | `DGMGRL> validate database <target>;` shows `Ready for Switchover: Yes`. |
| Switchover stops with `ORA-12514`, telling you to start the old primary manually | The broker can't restart the old primary: its static `<db_unique_name>_DGMGRL` service is missing or wrong. | On the old primary's server: `SQL> startup mount`. The broker finishes the switchover. Then fix `listener.ora` (How-To 5.5). | `DGMGRL> show configuration;` is `SUCCESS`; `validate static connect identifier for all` passes. |
| `ORA-16516: current state is invalid for the attempted operation` | A member is in the wrong state for the command: for example, apply off, or the target is a snapshot standby. | `DGMGRL> show database <name>;` and fix the state first. | The command runs. |
| After a switchover, `pdb1` on the new primary is `MOUNTED` | `pdb1`'s saved state only exists for the other instance. | On the new primary: `alter pluggable database pdb1 open;` and `alter pluggable database pdb1 save state;` (once per server). | `select name, open_mode from v$pdbs` is `READ WRITE` after the next switchover (new primary). |
| `connect dgtest/...@PDB1_RW` fails with `ORA-01017: invalid credential or not authorized` (How-To 9.3 or 9.4) | Wrong password, or `dgtest` doesn't exist because How-To 4.5 was skipped. Looking in `CDB$ROOT` doesn't show it: it's a local user of `pdb1`. | In `pdb1` on the **current primary**: create it with the How-To 4.5 box, or `alter user dgtest identified by "<new password>";`. The change reaches the standby through redo. | `alter session set container = pdb1;` then `select username, account_status from dba_users where username = 'DGTEST';` shows `OPEN` (primary). |
| Applications get `ORA-12514` after a switchover | They connect to a service or alias that only exists on the old primary. | Use the role-based service `pdb1_rw` and the `PDB1_RW` alias with both addresses (How-To 9.3). If `pdb1_rw` isn't running: `exec dbms_service.start_service('pdb1_rw')` in `pdb1` on the new primary. | `oracle$ lsnrctl status` on the primary's server lists `pdb1_rw`; `sqlplus dgtest@PDB1_RW` connects. |
| After a failover, `show configuration` shows `ORA-16661: the standby database needs to be reinstated` | Expected: the old primary is disabled until reinstated. | Start it to `MOUNT` and `DGMGRL> reinstate database proddb;` (How-To 9.6). | `show configuration` is `SUCCESS`, with `proddb` as physical standby. |
| The old primary won't open after a failover: `ORA-16649: possible failover to another database prevents this database from being opened` | Protection against split brain: the broker knows another database is primary. | **Don't** force it open. Start it to `MOUNT` and reinstate. | As above. |
| `REINSTATE` fails with `ORA-16653` and `ORA-38754` (required redo log not available) or a Flashback error | Flashback was off on the old primary, or the Flashback logs don't go back far enough. | Rebuild the old primary as a new standby with RMAN duplicate (How-To section 6 with the servers' roles swapped). | `show configuration` is `SUCCESS` after the rebuild. |
| `ORA-16795: the standby database needs to be re-created` | Reinstate isn't possible for this member. | Rebuild it with RMAN duplicate, as above. | As above. |
| FSFO didn't fail over when the primary went down | The observer isn't running, the standby was over `FastStartFailoverLagLimit`, or the threshold hadn't passed yet. | `DGMGRL> show fast_start failover;` and read the observer log (`/home/oracle/fsfo_obs1.log`). | `show fast_start failover` shows the observer and the target as `SYNCHRONIZED` or `TARGET UNDER LAG LIMIT`. |
| `show configuration` shows `Warning: ORA-16819: fast-start failover observer not started` and `WARNING` (`status updated N seconds ago`) just after the observer was started | The configuration status is refreshed periodically, so the status still describes the time before the observer started. Expected for a minute or two. | None. Confirm the observer with `DGMGRL> show observer;`, then run `show configuration` again after a minute. | `show observer` shows `Last Ping to Primary` and `Last Ping to Target` a few seconds ago, and `show configuration` is `SUCCESS` (`DGMGRL`, any server). |
| Straight after a switchover with FSFO enabled, `show configuration` shows `Warning: ORA-16824: Multiple warnings, including fast-start failover-related warnings` on the new primary, and `WARNING` | The old primary was just restarted as the standby: Redo Apply is still starting and the observer hasn't yet confirmed the new target. Expected for a minute or two. | None. Wait, then run `show configuration` and `show database <primary>` again. The errors under `Database Warning(s)` say what's left. | `show configuration` is `SUCCESS` (`DGMGRL`, any server). |
| `ORA-16819: fast-start failover observer not started` / `ORA-16820: fast-start failover observer is no longer observing this database` | The observer process stopped, or can't reach that database. | Restart it in `tmux` (How-To 9.7). Check that the observer machine reaches both databases (`tnsping`). | `show observer` shows `obs1` with `Last Ping to Primary` and `Last Ping to Target` a few seconds ago. |
| `ORA-16817: unsynchronized fast-start failover configuration` / `ORA-16829: fast-start failover configuration is lagging` | The target is behind the lag limit (`FastStartFailoverLagLimit`, 30 s) or isn't receiving redo, so FSFO won't fire. For a few minutes after a reinstatement or a large batch job this is normal, while the standby catches up. | Wait a few minutes. If it persists, run `show database proddb;` against the standby. If `Intended State` isn't `APPLY-ON`, run `edit database proddb set state=APPLY-ON;`. If `Transport Lag` keeps growing, fix transport (stage G). | `show configuration` is `SUCCESS`; `show database <standby>` shows `Apply Lag` and `Transport Lag` of a few seconds (DGMGRL, either server). |
| FSFO failed over during planned maintenance | FSFO was still enabled when prod became unreachable on purpose: `shutdown abort`, `virsh destroy` or `virsh reboot`, a reboot inside the VM, a suspended or paused VM, or a `dglab` network restart. (`shutdown immediate` doesn't trigger FSFO.) | Reinstate (above), then switch back (How-To 9.4). Next time, `DGMGRL> disable fast_start failover;` and `DGMGRL> stop observer obs1;` before the maintenance, and `enable fast_start failover` plus `start observer` afterwards (How-To 9.8). | `show fast_start failover` shows `Disabled` before the maintenance (DGMGRL, prod). |
| The primary (prod) shut itself down while prod2 and obs were both down, with FSFO enabled | `FastStartFailoverPmyShutdown` is `TRUE` (the default): a stalled primary that loses contact with both the observer and the target for longer than `FastStartFailoverThreshold` shuts down, to prevent split brain. | Start prod2 and obs, then check `show configuration` and reinstate if a failover happened (How-To 9.6). Next time, turn FSFO off before taking prod2 or obs down (How-To 9.8). | `show configuration` is `SUCCESS` with the expected primary (DGMGRL, either server). |
| `start observer` on obs fails with `ORA-12154` / `ORA-12541`, or `show fast_start failover` shows no observer | obs has no `tnsnames.ora` (or an old copy), the listener on the target isn't running, or `obs.dg.lab` can't reach port 1521 on prod/prod2. | Copy `tnsnames.ora` from prod to obs (How-To 9.7), start the listeners, and start the observer again inside `tmux` on obs. | `oracle$ tnsping PRODDB` and `tnsping PRODDB_STBY` return OK (obs); `show fast_start failover` lists `obs1` (any server). |

---

## I. Snapshots and VM operations

| Symptom | Cause | Fix | Verify (where) |
| --- | --- | --- | --- |
| After reverting a snapshot, the configuration is in `ERROR`, the standby wants redo the primary doesn't have, or the standby is "ahead" of the primary | Only **one** VM was reverted, or the two were reverted to **different** snapshots. | Shut down both and revert **both** to the **same** snapshot name (How-To 9.9). | `DGMGRL> show configuration;` is `SUCCESS` after starting both. |
| After a host reboot, nothing is running | This lab doesn't start the VMs, listeners or databases at boot. | `host$ virsh start prod; virsh start prod2` (and `virsh start obs` if you use Fast-Start Failover). Then on both servers `oracle$ lsnrctl start`, `SQL> startup` on prod, and `SQL> startup mount` on prod2. | `DGMGRL> show configuration;` is `SUCCESS` within a minute or two. |
| Lag warnings after the host suspended or paused a VM | The paused VM's clock and connections stalled. | Wait for transport to reconnect. If the clock drifted, `oracle$ sudo chronyc makestep` on that VM. | `chronyc tracking` is normal; `show configuration` is `SUCCESS`. |
| `virsh start` after a snapshot: "error: Domain is already active" | The snapshot commands ran before the VM finished shutting down (`virsh shutdown` returns immediately), so the snapshot was taken of a **running** VM, mid-shutdown. | Wait until the VM is shut off, delete that snapshot and take it again: `host$ virsh snapshot-delete prod <name>`, then `host$ virsh snapshot-create-as prod <name> "<description>"` and `host$ virsh start prod`. Use the wait loop from the How-To snapshot steps. | `host$ virsh snapshot-info prod <name>` shows `State: shutoff`. |
| `virsh snapshot-create-as` fails ("internal snapshot ... not supported") | The VM uses UEFI firmware or raw disks; internal snapshots need qcow2 and BIOS. | Use qcow2 disks (How-To 2.4), or take external snapshots with `--disk-only`. | `host$ virsh snapshot-list prod` lists the new snapshot. |
| Snapshot of running databases needs instance recovery after revert | The snapshot was taken while the databases were open (crash-consistent only). | Take snapshots with the databases shut down (standby first, then primary). | After revert, each alert log (`$ORACLE_BASE/diag/rdbms/proddb/proddb/trace/alert_proddb.log` on prod, `$ORACLE_BASE/diag/rdbms/proddb_stby/proddb_stby/trace/alert_proddb_stby.log` on prod2) shows a normal startup, no crash recovery. |

---

## Error code index

| Code | Stage | Short meaning |
| --- | --- | --- |
| `INS-13013`, `INS-13014` | B | Installer prerequisite checks failed |
| `DBT-06801` | C | Recovery area smaller than recommended (warning) |
| `DBT-11211` | C | AMM not allowed with more than 4 GB RAM |
| `ORA-00205` | E | Can't identify control file |
| `ORA-00257` | G | Archiver error (recovery area full) |
| `ORA-00313`, `ORA-00312`, `ORA-27037` | E | Redo log open failed while RMAN clears log groups (expected during duplicate) |
| `ORA-00845` | C | `MEMORY_TARGET` not supported |
| `ORA-01017` | D, E, F, G | Invalid username/password (often the password file) |
| `ORA-01109` | C | Database (PDB) not open |
| `ORA-01111`, `ORA-01274` | G | Datafile added on primary not created on standby |
| `ORA-01156` | D | Recovery in progress (standby logs with apply on) |
| `ORA-01186`, `ORA-01157`, `ORA-01110` | G | Temp file not found on the standby (expected for `.tmp` files) |
| `ORA-01261` | E | Recovery area destination can't be translated |
| `ORA-01578`, `ORA-26040` | G | Block corrupted / loaded with NOLOGGING |
| `ORA-03113`, `ORA-03135` | G | Connection lost |
| `ORA-09925` | E | Can't create audit trail file |
| `ORA-12154` | D | Can't resolve connect identifier |
| `ORA-12170` / `TNS-12535` | D, G | Connect timeout |
| `ORA-12514` | C, D, G, H | Listener doesn't know the service |
| `ORA-12528` | E | Instance blocking connections (`NOMOUNT`) |
| `ORA-12541` / `TNS-12541` | D, G | No listener |
| `ORA-12545` / `TNS-12545` | D | Host doesn't resolve |
| `ORA-16037` | G | Managed recovery cancelled on purpose (expected after `APPLY-OFF`) |
| `ORA-16191` | E, G | Log shipping client not logged on standby (password file) |
| `ORA-16401` | G | Archive log rejected by RFS (usually harmless) |
| `ORA-16516` | H | Invalid state for the operation |
| `ORA-16525` | F | Broker not yet available |
| `ORA-16532` | F | Broker configuration does not exist |
| `ORA-16596` | F | Member not part of the configuration |
| `ORA-16625` | F | Can't reach member |
| `ORA-16642` | F | `DB_UNIQUE_NAME` mismatch |
| `ORA-16649` | H | Failover to another database prevents opening |
| `ORA-16653`, `ORA-38754` | H | Reinstate failed / Flashback redo not available |
| `ORA-16661` | H | Standby needs to be reinstated (expected after failover) |
| `ORA-16664` | F | No result from a member |
| `ORA-16698` | F | `LOG_ARCHIVE_DEST_n` set by hand |
| `ORA-16714`, `ORA-16792` | F | Property inconsistent with the database setting |
| `ORA-16766` | G | Redo Apply stopped |
| `ORA-16795` | H | Standby must be re-created |
| `ORA-16809`, `ORA-16810` | F | Multiple warnings / errors (summary) |
| `ORA-16817`, `ORA-16829` | H | FSFO unsynchronized / lagging |
| `ORA-16819`, `ORA-16820` | H | Observer not started / not observing |
| `ORA-16853` | G | Apply lag over threshold |
| `ORA-16855`, `ORA-16857` | G | Transport lag over threshold / disconnected from redo source |
| `ORA-17627`, `ORA-17629` | E | Can't connect to remote database during duplicate |
| `ORA-19504`, `ORA-27040` | E | Can't create file |
| `ORA-19809`, `ORA-19815` | G | Recovery area limit reached / almost full |
| `ORA-27102` | C | Out of memory |
| `ORA-27137` | C, E | Can't allocate large pages |
| `ORA-27140` | B | Post/wait facility (`root.sh` not run) |
| `ORA-38706`, `ORA-38709` | D | Can't turn on Flashback (no recovery area) |
| `ORA-32004` | E | Deprecated parameter in the standby's spfile (`AUDIT_FILE_DEST`) |
| `ORA-38706`, `ORA-38788` | E | Can't turn on Flashback on the new standby yet (needs Redo Apply first) |
| `RMAN-04006` | E | Error from auxiliary database |
| `RMAN-05001` | E | Auxiliary file name conflicts (`nofilenamecheck`) |
| `RMAN-06136` | E | Oracle error from auxiliary database (wrapper) |
| `TNS-01155` | D | `SID_LIST_LISTENER` syntax error |
| `TNS-12542` | D | Address already in use |
