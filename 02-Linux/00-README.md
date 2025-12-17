
---

## **Linux for DevOps Curriculum**

## **1. Linux Fundamentals**

* Linux architecture overview (Kernel, User space, Shell, Filesystem)
* Distributions and package managers (APT, YUM, DNF)
* Linux boot process (BIOS/UEFI, GRUB, Init system)
* Shell environments (bash, zsh, sh)

---

## **2. File System hierarchy & Directory Structure**

* Linux directory hierarchy (/bin, /etc, /usr, /var, /opt, /home)
* Filesystem types (ext4, xfs, btrfs)
* Absolute vs relative paths
* File permissions (User/Group/Other, rwx bits)
* Permission modification (chmod, chown, chgrp)

---

## **3. File & Directory Operations**

* Basic commands (ls, cd, pwd, mkdir, rm, cp, mv)
* Searching files (find, locate)
* Searching inside files (grep, egrep)
* Viewing file content (cat, less, tail, head)

---

## **4. Working With Text & Streams**

* Redirection operators (> , >> , <)
* Piping commands (|)
* Combining commands (tee, xargs)
* Text processing tools (awk, sed, cut, sort, uniq, tr)

---

## **5. Processes & System Monitoring**

* Process management (ps, top, htop, pgrep, pkill)
* Killing and controlling processes (kill, killall, nice, renice)
* System resource monitoring (free, vmstat, iostat, df, du)
* Background jobs (jobs, bg, fg)

---

## **6. Users, Groups, and Permissions**

* User management (useradd, usermod, userdel)
* Group management (groupadd, groups, gpasswd)
* Switching users (su, sudo)
* sudoers configuration (visudo, privilege escalation rules)

---

## **7. Networking on Linux**

* Network configuration (ip, ifconfig, nmcli)
* DNS configuration (/etc/hosts, /etc/resolv.conf)
* Network diagnostics (ping, traceroute, mtr)
* Socket and port analysis (netstat, ss, lsof -i)

---

## **8. System Services & Daemons**

* Init systems (systemd, SysVinit)
* Managing services (systemctl start/stop/restart/status)
* Enabling services on boot
* Unit files (service, socket, target units)

---

## **9. Software Installation & Package Management**

* Package managers (apt, yum, dnf)
* Installing, updating, removing packages
* Managing repositories
* Compiling from source (configure, make, make install)

---

## **10. Disk Management & Storage**

* Disk identification (lsblk, fdisk, blkid)
* Creating partitions (fdisk, parted)
* Mounting and unmounting (mount, umount)
* Filesystem creation (mkfs variants)
* LVM basics (Physical volumes, Volume groups, Logical volumes)

---

## **11. Logs & System Auditing**

* Log files location (/var/log)
* Viewing logs (tail, less, grep)
* Journald (journalctl commands)
* Auditing basics (auditd)

---

## **12. Security Essentials**

* File permissions and ownership
* SSH hardening (ssh-keygen, authorized_keys, config)
* Firewall management (ufw, firewalld, iptables)
* SELinux/AppArmor basics (enforcing, permissive modes)

---

## **13. Shell Scripting Basics**

* Writing shell scripts (shebang, script structure)
* Variables and environment variables
* Conditionals (if, else, elif)
* Loops (for, while)
* Functions (declaring and calling)
* Script debugging (set -x, set -e)

---

## **14. Automation & Cron Jobs**

* Cron syntax (minute, hour, day, month, weekday)
* crontab commands (crontab -e, -l, -r)
* System-wide cron (/etc/cron.daily etc.)
* at and batch jobs

---

## **15. SSH, Keys & Remote Access**

* SSH configuration (client and server)
* Key-based authentication (public/private keys)
* SSH agent forwarding
* Secure copying (scp, sftp, rsync)

---

## **16. Package Building & System Compilation**

* Building binaries from source
* Managing dependencies
* Using tar and gzip (tar -cvf, -xvf, gzip, gunzip)
* Kernel upgrades (high-level overview)


---

## **17. Hands-On Practice Blueprint**

* Create users/groups and configure sudo privileges
* Write shell scripts for automation (loops, conditions, functions)
* Configure and analyze systemd services
* Create and inspect LVM volumes
* Set up SSH key-based login
* Monitor system performance in real time (top, vmstat, iostat)
* Parse logs and troubleshoot service failures
* Configure firewall rules

* Automate tasks with cron jobs

---
