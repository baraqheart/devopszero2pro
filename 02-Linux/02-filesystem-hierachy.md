## **2. File System Hierarchy & Directory Structure**

In Linux, everything is a file, and everything lives under a single root directory (`/`). Unlike Windows, which uses drive letters (`C:\`, `D:\`), Linux mounts different storage devices onto branches of this single tree. Understanding where things live is crucial when writing automation scripts or troubleshooting where an application is trying to write logs.



### **Linux Directory Hierarchy**

* **`/bin` & `/usr/bin`**: These contain the executable commands you use daily.
    * **`/bin` (Binaries):** Contains essential command-line tools needed for booting or repairing the system (e.g., `ls`, `cp`, `bash`). If your `/usr` partition fails to mount, these commands are still available.
    * **`/usr` (Unix System Resources):** Originally for user-related programs, but now holds the vast majority of software binaries, libraries, and documentation. You will usually find standard user tools in `/usr/bin` (e.g., `python`, `git`).
* **`/etc` (Etcetera/Configuration):** This is the nerve center for system configuration. If you are configuring Nginx, setting up systemd services, or managing users, you are working here.
    * *Example:* Checking `/etc/nginx/nginx.conf` to modify a reverse proxy or `/etc/fstab` to see disk mounts.
* **`/var` (Variable):** Files that change size and content frequently.
    * **`/var/log`:** The first place you look when something breaks. It holds system and application logs (`syslog`, `auth.log`).
    * **`/var/www`:** The traditional default location for web server content.
* **`/opt` (Optional):** Used for monolithic, third-party software that doesn't split its files across the standard hierarchy.
    * *Example:* Proprietary agents (like the Datadog agent) or self-contained applications (like Chrome or Google Cloud SDK) often install here.
* **`/home`:** Contains personal directories for users. If your user is `jenkins`, your files are in `/home/jenkins`. Note that the `root` user is an exception; its home is typically `/root`.

---

### **Filesystem Types**

When you format a disk, you choose a filesystem that dictates how data is structured and retrieved.

* **ext4 (Fourth Extended Filesystem):** The standard, default Linux filesystem. It is extremely stable, reliable, and widely supported.
    * *Use case:* General purpose servers (web servers, jump hosts) where you need rock-solid compatibility.
* **xfs:** A high-performance 64-bit filesystem known for parallel I/O and handling large files efficiently. It creates, deletes, and searches for files faster than ext4 in high-load scenarios.
    * *Use case:* Database servers (like PostgreSQL or MySQL) or CI/CD build servers with heavy disk I/O often benefit from XFS. It is the default in RHEL/CentOS.
* **btrfs (B-Tree Filesystem):** A modern filesystem with advanced features like pooling, snapshots, and checksumming. It operates somewhat like RAID at the software level.
    * *Use case:* Storage servers where data integrity is paramount, or environments where you need to take instant snapshots of the filesystem before a risky upgrade.

---

### **Absolute vs Relative Paths**

* **Absolute Path:** The full address of a file starting from the root (`/`). It is unambiguous.
    * *Example:* `/var/log/nginx/error.log`
    * *Best Practice:* Always use absolute paths in **cron jobs**, **systemd unit files**, and **scripts**. You cannot rely on the "current working directory" being what you think it is when an automated system runs your code.
* **Relative Path:** The path relative to your current location (Current Working Directory).
    * `.` represents the current directory.
    * `..` represents the parent directory.
    * *Example:* If you are in `/var/log`, typing `cd ../lib` moves you to `/var/lib`.
    * *Best Practice:* Use these during interactive CLI sessions to save typing, but avoid them in configuration files.

---

### **File Permissions (User/Group/Other)**

Linux permissions control who can access files. Every file has an owner (User) and a Group. Permissions are defined for three categories:
1.  **User (u):** The owner of the file.
2.  **Group (g):** Users belonging to the file's group.
3.  **Others (o):** Everyone else.

Each category has three bits: **Read (r)**, **Write (w)**, and **Execute (x)**.



* **Read (4):** View file contents or list directory contents.
* **Write (2):** Modify file contents or create/delete files in a directory.
* **Execute (1):** Run a file as a script/program or enter (cd into) a directory.

**Common Scenarios:**
* **`-rw-r--r--` (644):** The owner can read/write; everyone else can only read. Standard for config files.
* **`-rwxr-xr-x` (755):** The owner can do everything; everyone else can read and execute. Standard for scripts and directories.
* **`drwx------` (700):** Only the owner can access this directory. Required for SSH key directories (`~/.ssh`).

---

### **Permission Modification**

You manage these permissions using three key commands. In a CI/CD pipeline, you often use these to ensure the build agent has the right access.

* **`chmod` (Change Mode):** Changes the r/w/x bits.
    * *Numeric:* `chmod 755 script.sh` (Sets specific permission state).
    * *Symbolic:* `chmod +x script.sh` (Adds execute permission, keeping other bits as they are).
    * *Example:* Your build script fails because it isn't executable. You run `chmod +x ./build.sh` before executing it.
* **`chown` (Change Owner):** Changes the user and/or group ownership.
    * *Syntax:* `chown user:group file`
    * *Example:* If you copy a config file as `root` but the Nginx service runs as `www-data`, Nginx will crash because it can't read the file. You fix this with:
        `chown www-data:www-data /etc/nginx/conf.d/app.conf`
* **`chgrp` (Change Group):** Changes only the group ownership.
    * *Note:* This is rarely used in isolation anymore, as `chown` handles both user and group (the `:group` part of the syntax).

Would you like me to create a quick practice exercise on debugging a permission error?