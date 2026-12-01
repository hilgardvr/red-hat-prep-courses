# F8 — Networking, storage, and SELinux foundations

<div class="module-meta" markdown>

| | |
|---|---|
| **Time** | 90–105 minutes |
| **Prerequisites** | [F6](../f6-users-permissions/index.md) and [F7](../f7-processes-systemd/index.md) |
| **Lab** | Ten exercises across the network, storage, and SELinux layers on `server` |
| **Self-check** | At the end of the page |

</div>

Three layers sit under almost every remaining exam objective: the network, the storage stack, and SELinux. R9 configures networking, R6 and R7 build storage, and R10 handles security.

This module is ten small exercises. Each one asks you to predict an answer, runs a command that settles it, and then explains what you saw. Run them in order on `server`, as `labuser`: later exercises assume the state the earlier ones left. The commands are reference material to return to, not a list to memorise.

!!! note "Before you start"
    Log in to `server` and become the lab user:

    ```bash
    sudo su - labuser
    ```

    If an exercise leaves you somewhere you did not expect, `./bin/lab restore clean` from the host puts both VMs back to the snapshot. F2 explains that workflow.

The one idea: a connection needs an address, a route, a listening socket, and a policy that permits it. Storage needs a device, a partition, a filesystem, and a mount point. SELinux needs a process type, an object type, and a rule that allows the pair. Each part below takes one of those chains apart.

## Networking

### Exercise 1 — Find your address

Before you run anything, decide: which interface reaches `node2`, and which one leads off the machine?

```bash
ip -br a
ip route
nmcli device status
hostnamectl
```

```text { .no-copy }
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.121.129/24 fe80::321f:b193:b682:c58c/64
eth1             UP             10.10.10.10/24
default via 192.168.121.1 dev eth0 proto dhcp src 192.168.121.129 metric 100
10.10.10.0/24 dev eth1 proto kernel scope link src 10.10.10.10 metric 101
192.168.121.0/24 dev eth0 proto kernel scope link src 192.168.121.129 metric 100
DEVICE  TYPE      STATE                   CONNECTION
eth0    ethernet  connected               Wired connection 1
eth1    ethernet  connected               lab-private
lo      loopback  connected (externally)  lo
     Static hostname: server
    Operating System: AlmaLinux 10.2 (Lavender Lion)
              Kernel: Linux 6.12.0-211.74.2.el10_2.x86_64
        Architecture: x86-64
```

Two interfaces, two jobs. `eth0` is the management NIC: it gets `192.168.121.129` by DHCP and owns the **default route** (`default via 192.168.121.1 dev eth0`), which is where traffic for anything outside the local networks goes. `eth1` carries `10.10.10.10/24` and is owned by the `lab-private` profile. Its only route is `scope link`, with no `via`, so it has no gateway.

`node2` is at `10.10.10.11`, so it is reached through `eth1` without touching the default route. That is the whole point of a second network: lab traffic stays local, and nothing about the lab depends on the host's network.

Interface names are not always `eth0` and `eth1`. Modern RHEL-family systems use predictable names such as `ens3` or `enp1s0`; the lab uses virtio devices, so `eth0` and `eth1` are typical here.

`nmcli device status` answers a different question from `ip`: which profile owns each device. A device can be `disconnected` while an address still exists, which is why the two commands do not always agree.

### Exercise 2 — Decode the prefix

`10.10.10.10/24` is an address with a **prefix length**. Predict the network address, the broadcast address, and the usable host range before you look:

```bash
ip -4 addr show eth1
```

```text { .no-copy }
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    altname enp0s7
    altname ens7
    altname enx52540097869a
    inet 10.10.10.10/24 brd 10.10.10.255 scope global noprefixroute eth1
       valid_lft forever preferred_lft forever
```

The `brd 10.10.10.255` line confirms the guess. An IPv4 address is 32 bits written as four decimal octets; `/24` says the first 24 bits identify the network and the last 8 identify the host. That gives 256 addresses: `.0` is the network, `.255` is the broadcast, and `.1` through `.254` are usable. `server` and `node2` are two of them.

| Notation | Netmask | Addresses per network | Usable hosts |
|---|---|---|---|
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/16` | `255.255.0.0` | 65,536 | 65,534 |
| `/8` | `255.0.0.0` | 16,777,216 | 16,777,214 |

The exam asks you to read a prefix and reason about reachability, not to subnet by hand. If two addresses share a prefix, they are on the same network and talk directly; if they do not, traffic goes to a gateway.

### Exercise 3 — Where does a name come from?

Predict: when you ask for `node2`, does the answer come from DNS or from a file?

```bash
getent hosts node2
cat /etc/hosts
cat /etc/resolv.conf
nmcli -f ipv4.method,ipv4.addresses,ipv4.dns,ipv4.never-default connection show lab-private
```

```text { .no-copy }
10.10.10.11     node2
# Loopback entries; do not change.
...
# RHCSA lab
10.10.10.10 server
10.10.10.11 node2
# Generated by NetworkManager
nameserver 192.168.121.1
ipv4.method:                            manual
ipv4.addresses:                         10.10.10.10/24
ipv4.dns:                               --
ipv4.never-default:                     yes
```

`getent` follows the order in `/etc/nsswitch.conf`, and `files` comes before `dns`, so the `/etc/hosts` line answers first. The resolver in `/etc/resolv.conf` names `192.168.121.1` — the libvirt NAT gateway — which is for names on the internet, not for `node2`.

| Piece | Purpose | Lab value |
|---|---|---|
| Default gateway | Where traffic for other networks goes | The libvirt NAT address, on `eth0` |
| DNS resolver | Turns names into addresses | `192.168.121.1`, generated by NetworkManager |
| `/etc/hosts` | Static local name overrides | `10.10.10.10 server`, `10.10.10.11 node2` |
| `/etc/resolv.conf` | Resolver configuration | Generated; do not edit by hand |

`/etc/resolv.conf` says so in its first line. Editing it works until the next connection event, then NetworkManager rewrites it. DNS belongs in the connection profile, which is why the `lab-private` output has an `ipv4.dns` field — it is empty here because this network has no resolver of its own. R9 configures one. The same output shows `ipv4.never-default: yes`, which is why `ip route` had no `default` line for `eth1`.

### Exercise 4 — What is listening?

Predict which ports are open on `server` before you look:

```bash
ss -tuln
sudo ss -tulpn
ping -c 2 node2
ssh -o BatchMode=yes -o ConnectTimeout=2 labuser@node2 hostname
```

```text { .no-copy }
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:Port
udp   UNCONN 0      0          127.0.0.1:323       0.0.0.0:*
udp   UNCONN 0      0              [::1]:323          [::]:*
tcp   LISTEN 0      128          0.0.0.0:22        0.0.0.0:*
tcp   LISTEN 0      128             [::]:22           [::]:*
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:PortProcess
udp   UNCONN 0      0          127.0.0.1:323       0.0.0.0:*    users:(("chronyd",pid=701,fd=4))
udp   UNCONN 0      0              [::1]:323          [::]:*    users:(("chronyd",pid=701,fd=5))
tcp   LISTEN 0      128          0.0.0.0:22        0.0.0.0:*    users:(("sshd",pid=1099,fd=7))
tcp   LISTEN 0      128             [::]:22           [::]:*    users:(("sshd",pid=1099,fd=8))
PING node2 (10.10.10.11) 56(84) bytes of data.
64 bytes from node2 (10.10.10.11): icmp_seq=1 ttl=64 time=0.586 ms
64 bytes from node2 (10.10.10.11): icmp_seq=2 ttl=64 time=1.11 ms
node2
```

Only two things listen: `sshd` on port 22 and `chronyd` on the local NTP port 323. A **port** identifies a service on a host; the pair (address, port, protocol) is a **socket**. `-p` needs root because the socket belongs to another user, and the PID changes on every boot.

`ping` proves ICMP reachability and nothing more. The `ssh` proves the whole chain: a route to `10.10.10.11`, a listener on port 22, a firewall that permits it, and a key that authenticates. When a service is "running" but a client cannot connect, `ss` tells you whether anything is listening at all. If nothing is, the service failed to bind or bound to `127.0.0.1` only; if it is listening, the remaining suspect is the firewall (R9).

| Port | Service |
|---|---|
| 22 | SSH |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 25 | SMTP |
| 123 | NTP |

| Flag | Meaning |
|---|---|
| `-t` | TCP |
| `-u` | UDP |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Process name and PID (root for other users' sockets) |
| `-a` | All sockets |

The first `ssh` to a machine may print `Warning: Permanently added 'node2' ... to the list of known hosts`. That is the client recording the host key, not a failure.

### IPv6, briefly

IPv6 addresses are 128 bits, written as eight groups of four hex digits. `::` collapses one run of zeros, and link-local addresses begin with `fe80::`.

```bash
ip -6 addr show lo
ip -6 route
```

```text { .no-copy }
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
fe80::/64 dev eth0 proto kernel metric 1024 pref medium
```

`::1` is the IPv6 loopback, the equivalent of `127.0.0.1`. `eth0` has a link-local address automatically; `eth1` does not, because the `lab-private` profile sets `ipv6.method: disabled`. R9 configures IPv6 for the exam.

## Storage

Storage is layered. Each layer has to exist before the next one can be used:

```text { .no-copy }
physical disk          /dev/vda, /dev/vdb
      ↓
partition table        GPT or MBR
      ↓
partition              /dev/vda1, /dev/vdb1
      ↓
filesystem             XFS, ext4, VFAT, swap
      ↓
mount point            /, /home, /var, /mnt/data
```

R6 creates partitions, LVM volumes, filesystems, and swap. R7 adds VFAT, NFS, autofs, and filesystem repair. This part teaches you to *see* the stack.

### Exercise 5 — See the stack

Predict: which device holds `/`, and what is on `/dev/vdb`?

```bash
lsblk
lsblk -f
df -hT
findmnt /
sudo blkid
```

```text { .no-copy }
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda    252:0    0   20G  0 disk
├─vda1 252:1    0    1M  0 part
├─vda2 252:2    0  200M  0 part /boot/efi
├─vda3 252:3    0    1G  0 part /boot
└─vda4 252:4    0 18.8G  0 part /
vdb    252:16   0   10G  0 disk
NAME   FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
vda
├─vda1
├─vda2 vfat   FAT16       C030-477D                             190.7M     5% /boot/efi
├─vda3 xfs                34445941-0dda-479a-9440-be5a30d94f2c  747.6M    22% /boot
└─vda4 xfs                bfdf6531-5328-4725-a424-ff1ef506b6a4   17.3G     7% /
vdb
Filesystem     Type      Size  Used Avail Use% Mounted on
/dev/vda4      xfs        19G  1.4G   18G   8% /
/dev/vda3      xfs       960M  213M  748M  23% /boot
/dev/vda2      vfat      200M  9.1M  191M   5% /boot/efi
TARGET SOURCE    FSTYPE OPTIONS
/      /dev/vda4 xfs    rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,noquota
/dev/vda4: UUID="bfdf6531-5328-4725-a424-ff1ef506b6a4" BLOCK_SIZE="512" TYPE="xfs" PARTLABEL="root" PARTUUID="a6a2417f-d498-4b7c-a54b-60858bdfa87b"
/dev/vda2: SEC_TYPE="msdos" UUID="C030-477D" BLOCK_SIZE="512" TYPE="vfat" PARTLABEL="EFI System Partition" PARTUUID="d6a6e9d0-3ab0-4a4c-b35f-24e4fb2b4aa2"
/dev/vda3: UUID="34445941-0dda-479a-9440-be5a30d94f2c" BLOCK_SIZE="512" TYPE="xfs" PARTLABEL="boot" PARTUUID="d7ea44a1-b55f-488b-9706-cdd87c34c219"
```

`/` is `/dev/vda4`, an XFS filesystem on the fourth partition of the first disk. `/dev/vdb` is a second 10 GB disk with no partition table and no filesystem — it appears in `lsblk` and in no `df` line. That is the disk R6 partitions. Do not format it now.

| Tool | Answers |
|---|---|
| `lsblk` | What block devices and partitions exist? |
| `lsblk -f` | What filesystem and UUID is on each? |
| `df -hT` | What is mounted, how full, and with which filesystem type? |
| `findmnt` | What is mounted where, and with which options? |
| `blkid` | What are the UUIDs and labels? (root) |

The `df` output also lists several `tmpfs` filesystems under `/run`. They are runtime state in memory, not storage on disk, and they disappear at reboot.

Device names are not stable. `/dev/sdb` may become `/dev/sdc` when disks are added or reordered, which is why `/etc/fstab` uses `UUID=` or `LABEL=`. The UUID is stored in the filesystem, so it identifies the filesystem regardless of which device name it gets.

### Exercise 6 — A mount hides a directory

Predict: you put a file in `/mnt/demo`, then mount a filesystem over it. Where does the file go?

```bash
sudo mkdir -p /mnt/demo
echo "this file lives on the root filesystem" | sudo tee /mnt/demo/marker.txt
ls -l /mnt/demo
sudo mount -t tmpfs -o size=16M tmpfs /mnt/demo
ls -l /mnt/demo
sudo cp /etc/hosts /mnt/demo/
ls -l /mnt/demo
sudo umount /mnt/demo
ls -l /mnt/demo
cat /mnt/demo/marker.txt
```

```text { .no-copy }
total 4
-rw-r--r--. 1 root root 39 Nov 30 05:18 marker.txt
total 0
total 4
-rw-r--r--. 1 root root 434 Nov 30 05:18 hosts
total 4
-rw-r--r--. 1 root root 39 Nov 30 05:18 marker.txt
this file lives on the root filesystem
```

The marker did not move or get deleted. The mount **covered** the directory: everything that was in it is hidden until the filesystem is unmounted, then it reappears. Meanwhile `hosts` was written into the `tmpfs`, which lives in RAM, so it vanished with the unmount.

That is why a full root filesystem can look empty at a mount point, and why `du` on the underlying directory can disagree with `df`. The directory and the filesystem mounted on it are two different things.

`tmpfs` is temporary by definition. A mount made with `mount` exists only until reboot; persistence requires an entry in `/etc/fstab`:

```text { .no-copy }
UUID=abcd-1234  /mnt/data  xfs  defaults  0 0
```

| Field | Meaning |
|---|---|
| Device | `UUID=`, `LABEL=`, or a device path |
| Mount point | Absolute directory |
| Type | `xfs`, `ext4`, `vfat`, `nfs`, `swap`, ... |
| Options | `defaults`, `ro`, `noatime`, `_netdev`, ... |
| Dump | Usually `0` |
| Pass | `fsck` order: `0` for no check, `1` for root, `2` for others |

Always test an `fstab` change before rebooting:

```bash
sudo mount -a
sudo findmnt --verify
```

A broken entry can leave the system in emergency mode at boot; R6 and R11 cover the repair path. If you get lost during this exercise, `sudo umount /mnt/demo` returns you to the directory.

### Exercise 7 — Two ways to be full

Predict: which is closer to full on this machine, bytes or inodes?

```bash
df -h
df -i
du -sh /var/log
sudo du -h --max-depth=1 /var | sort -h | tail
free -h
swapon --show
```

```text { .no-copy }
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda4        19G  1.4G   18G   8% /
/dev/vda3       960M  213M  748M  23% /boot
/dev/vda2       200M  9.1M  191M   5% /boot/efi
Filesystem      Inodes IUsed   IFree IUse% Mounted on
/dev/vda4      9857984 36912 9821072    1% /
/dev/vda3       524288   327  523961    1% /boot
/dev/vda2            0     0       0     - /boot/efi
du: cannot read directory '/var/log/private': Permission denied
du: cannot read directory '/var/log/sssd': Permission denied
du: cannot read directory '/var/log/audit': Permission denied
27M	/var/log
12K	/var/spool
21M	/var/lib
30M	/var/log
36M	/var/cache
72M	/var/tmp
158M	/var
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       435Mi       3.4Gi       4.5Mi       169Mi       3.4Gi
Swap:             0B          0B          0B
```

The unprivileged `du` cannot read `/var/log/audit` and the other protected subdirectories, so it reports 27 MB for a tree that `sudo du` measures at 30 MB. A `du` total without root is a lower bound, not the truth.

`df` answers a filesystem-level question; `du` answers a directory-level one. `df -i` is the second limit: a filesystem can have free bytes and no free inodes, which happens with very many tiny files. On this machine both are nearly empty.

`swapon --show` prints nothing because the lab has no swap. `free -h` confirms `Swap: 0B`. R6 creates a swap logical volume and adds it to `/etc/fstab`.

| Type | Typical use |
|---|---|
| `xfs` | Default for RHEL. Cannot shrink. |
| `ext4` | General purpose. Can grow and shrink. |
| `vfat` | EFI system partition and removable media. |
| `swap` | Paging and hibernation. Not mounted as a directory. |
| `tmpfs` | RAM-backed temporary storage. |
| `nfs` | Network filesystem from another host. |

If `df` says a filesystem is full while `du` does not, look for **deleted files that are still open**. The inode and its blocks are not freed until the process closes them. `lsof` is not in the base image, so this diagnostic needs an install:

```bash
sudo dnf install -y lsof
sudo lsof +L1
```

Restarting the service releases the space. That failure is worth recognising, but it is not something to reproduce here.

## SELinux

Ordinary permissions answer "which user and group may access this inode?". SELinux answers a different question: "is this *process* allowed to use this *type of object*?". It is **mandatory access control**, so even root is constrained by policy.

### Exercise 8 — Read a label

Predict: is your shell confined by SELinux? Which process owns the `sshd` listener?

```bash
getenforce
sestatus
id -Z
ls -Zd /etc /var/log /home /tmp
ps -ZC sshd
```

```text { .no-copy }
Enforcing
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
Policy MLS status:              enabled
Policy deny_unknown status:     allowed
Memory protection checking:     actual (secure)
Max kernel policy version:      33
unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
      system_u:object_r:etc_t:s0 /etc
system_u:object_r:home_root_t:s0 /home
      system_u:object_r:tmp_t:s0 /tmp
  system_u:object_r:var_log_t:s0 /var/log
LABEL                               PID TTY          TIME CMD
system_u:system_r:sshd_t:s0-s0:c0.c1023 1099 ?   00:00:00 sshd
```

Your shell runs as `unconfined_t`, but the `sshd` listener runs as `sshd_t`. Targeted policy confines selected services — `sshd`, `httpd`, `named` — while an interactive shell is left unconfined. The shell is still checked when it touches a confined resource, which is why `ls -l` can look correct and access still fail.

Every context has four parts:

| Part | Meaning |
|---|---|
| User | SELinux user, not the Linux account |
| Role | Intermediate role, mostly for RBAC |
| Type | The part that does the work in targeted policy |
| Level | MLS/MCS sensitivity, `s0` on ordinary systems |

The type is what matters in practice: a file in `/var/log` is `var_log_t`, and a service allowed to write that type can write it regardless of the `rwx` bits.

Use `ps -ZC sshd`, not `ps -Z | grep sshd`. The plain form also matches `sshd-session`, the per-login child that runs with *your* user context, so its first line is `unconfined_t` and looks wrong.

### Exercise 9 — Change the mode, then put it back

Predict: after `setenforce 0`, what does `getenforce` print, and does anything start working that did not before?

```bash
getenforce
sudo setenforce 0
getenforce
sudo setenforce 1
getenforce
```

```text { .no-copy }
Enforcing
Permissive
Enforcing
```

The mode changed, and nothing else did. On this machine nothing is currently being denied, so permissive mode has nothing to allow. It is still the right diagnostic: in permissive mode the policy is checked and denials are logged, but access is allowed. That tells you whether SELinux is the cause without changing any files. R10 creates a real denial and watches the difference.

Never leave a system permissive, and never disable SELinux to make a lab pass. `setenforce` is temporary and reverts at reboot; the persistent setting is in `/etc/selinux/config`, and `Disabled` requires a reboot and a relabel to reverse.

### Exercise 10 — Break a label, then repair it

Predict: `cp` and `mv` both put a copy of the same file in your home. Which one keeps the `/tmp` type?

```bash
echo "label demo" > /tmp/f8-label.txt
cp /tmp/f8-label.txt ~/f8-copied.txt
mv /tmp/f8-label.txt ~/f8-moved.txt
ls -Z ~/f8-copied.txt ~/f8-moved.txt
sudo restorecon -v ~/f8-copied.txt ~/f8-moved.txt
ls -Z ~/f8-copied.txt ~/f8-moved.txt
```

```text { .no-copy }
unconfined_u:object_r:user_home_t:s0 /home/labuser/f8-copied.txt
 unconfined_u:object_r:user_tmp_t:s0 /home/labuser/f8-moved.txt
Relabeled /home/labuser/f8-moved.txt from unconfined_u:object_r:user_tmp_t:s0 to unconfined_u:object_r:user_home_t:s0
unconfined_u:object_r:user_home_t:s0 /home/labuser/f8-copied.txt
unconfined_u:object_r:user_home_t:s0 /home/labuser/f8-moved.txt
```

`cp` created a new inode in your home, so the file inherited the home directory's default type, `user_home_t`. `mv` renamed the existing inode and kept its `/tmp` type, `user_tmp_t`. `restorecon` reapplied the policy default and relabelled only the moved file.

This is the single most common SELinux surprise. A configuration file moved from `/root` into a web directory keeps `admin_home_t`, and the web server is denied even though the file is readable. The fix is `restorecon`, or copying instead of moving. `restorecon -Rv /path` relabels a whole tree; the command above names the two files so it does not touch the rest of your home, including `.ssh`.

For a location with no policy rule, `semanage fcontext` adds one and `restorecon` applies it. `semanage` comes from `policycoreutils-python-utils`, which is not installed here; R10 installs it and walks that workflow, together with Booleans such as `setsebool -P httpd_can_network_connect on`. The `-P` is what makes a Boolean survive a reboot.

### When something is denied

SELinux writes an **AVC denial** to the audit log. The fix is usually a label, a Boolean, or a policy module, in that order.

```bash
sudo ausearch -m AVC -ts recent
sudo grep ': avc:' /var/log/audit/audit.log | tail
```

```text { .no-copy }
<no matches>
```

On a clean machine that is the correct answer: nothing has been denied yet. R10 creates a denial on purpose. When one does appear, it names the source context, the target context, and the permission that was refused — evidence, not noise. `auditd` owns the kernel's audit socket, so `journalctl -t audit` prints nothing even on a machine full of denials; read the audit log itself.

## Clean up

```bash
rm -f ~/f8-copied.txt ~/f8-moved.txt
sudo rm -f /mnt/demo/marker.txt
sudo rmdir /mnt/demo
```

Check that nothing was left behind:

```bash
ls ~/f8-*
findmnt /mnt/demo
getenforce
```

The first two should report that nothing exists, and `getenforce` should print `Enforcing`.

## Common traps

| Trap | What happens | Fix |
|---|---|---|
| Configuring an address with `ip addr add` | It disappears at reboot | Use `nmcli`, which persists (R9) |
| Editing `/etc/resolv.conf` | NetworkManager overwrites it | Set DNS on the connection |
| Adding a mount without `fstab` | Works until reboot, then the data is unreachable | Add a UUID entry and test with `mount -a` |
| Using `/dev/sdb` in `fstab` | The name changes when disks are added | Use `UUID=` or `LABEL=` |
| `setenforce 0` to "fix" a service | Security is off, and the real cause remains | Read the AVC, fix the label or Boolean |
| Moving a file into a service directory | The label stays with the inode | `restorecon -Rv` after the move, or `cp` |
| Adding a Boolean without `-P` | It reverts at reboot | `setsebool -P` |
| Filling `/` or `/var` | Services fail, logs stop, the system may not boot | Monitor `df -h` and `df -i` |
| Trusting `du` alone | Deleted-but-open files hide usage | `sudo lsof +L1` (install `lsof`) |

## Self-check

Answer first, then open the answer.

### 1. Prefix and gateway

What does `10.10.10.10/24` tell you, and what is the difference between a default gateway and a DNS resolver?

??? question "Answer"
    The first 24 bits are the network, `10.10.10.0`, with mask `255.255.255.0`. There are 256 addresses, of which 254 are usable after the network and broadcast addresses. The gateway routes traffic to networks the host has no direct route for; the resolver turns names into addresses. They are often different hosts, and on this lab they are: `192.168.121.1` is both, on `eth0`, while the private network has neither.

### 2. Listening sockets

A service is active, but `ssh` from `node2` is refused. Name two likely causes.

??? question "Answer"
    The service may be listening only on `127.0.0.1` or a different port, which `ss -tuln` reveals, or `firewalld` may be blocking port 22. A failed bind would also leave nothing listening.

### 3. Storage layers and UUID

Put these in order and explain the relationship: filesystem, partition, mount point, disk. Then explain why `fstab` prefers `UUID=` over `/dev/vdb1`.

??? question "Answer"
    Disk, partition, filesystem, mount point. The disk provides the device, the partition table divides it, the filesystem organizes the partition's blocks, and the mount point attaches that filesystem to the directory tree. Device names depend on discovery order and can change when hardware is added or reordered; a UUID is stored in the filesystem and identifies it regardless of the device name.

### 4. Mount versus directory

You mount a filesystem at `/mnt/demo` that already contains a file. What happens to it, and what happens when you unmount?

??? question "Answer"
    The mount hides the existing directory contents; they are not deleted. They reappear when you unmount. This is why a full root filesystem can look empty at a mount point.

### 5. `df` and `du`

`df -h` says a filesystem is 100% full, but `du -sh` on its directories adds up to far less. What is the likely cause?

??? question "Answer"
    A deleted file is still open by a process. The inode and its blocks are not freed until the process closes it. `sudo lsof +L1` lists those files, and restarting the process releases the space.

### 6. `cp`, `mv`, and labels

Why does moving a configuration file into a service directory often break the service, while copying it does not?

??? question "Answer"
    `mv` within a filesystem preserves the inode and its SELinux label, so the file keeps the type it had in the old location. `cp` creates a new file in the destination directory, which inherits that directory's default type. `restorecon` fixes the moved file, and `ls -Z` shows the difference.

## Next

You have finished the foundations. Continue to [R1 — Essential tools](../../rhcsa/r01-essential-tools/index.md), which turns these concepts into exam tasks with guided labs, a challenge, and an automated checker.

If any self-check felt shaky, rerun the exercise it came from before starting R1. The modules are independent enough to revisit later, but R1 assumes you can read a command, quote an argument, and find a man page.
