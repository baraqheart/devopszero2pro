Here is the breakdown of Linux identity and access management. In a DevOps environment, you aren't just managing people; you are managing service accounts for applications (like Jenkins, Nginx, or Postgres) to ensure they have exactly the permissions they need and nothing more.

-----

### **User Management**

In Linux, every process runs under a specific user ID (UID). If you run a web server as `root` and it gets hacked, the attacker owns the machine. If you run it as `www-data`, the attacker is contained.

  * **`useradd`** creates a new user. You almost always want to use flags to set it up correctly the first time.
      * *Example:* Creating a developer user with a home directory and the default Bash shell (system default is often `sh`).
        ```bash
        useradd -m -s /bin/bash dev_jane
        ```
  * **`usermod`** modifies an existing user. The most common use case in DevOps is adding a user to a group (like giving a developer access to Docker).
      * *Example:* `usermod -aG docker dev_jane`.
      * **Critical:** Always use `-aG` (Append + Group). If you just use `-G`, it **removes** the user from all other groups and sets them only to this new one.
  * **`userdel`** removes users. Use `userdel -r` to remove their home directory and mail spool as well, ensuring you don't leave orphaned files cluttering the disk.

### **Group Management**

Permissions should rarely be assigned to individual users. They should be assigned to groups. This scales; assigning permissions to individuals does not.

  * **`groupadd`** simply creates a new group context.
  * **`groups`** lists which groups a user belongs to.
      * *Example:* `groups jenkins` might show `jenkins : jenkins docker AWS-Access`.
  * **`gpasswd`** is used to manage group administrators, but practically, you will mostly use it or `usermod` to handle membership.

**Real-world scenario:** You have a log directory `/var/log/apps`. Instead of `chmod 777` (which is bad), you create a group called `app-logs`, `chgrp` the folder to that group, and add your developers to the `app-logs` group.

### **Switching Users (`su` vs `sudo`)**

There is a distinct difference between "becoming" a user and "acting as" a user.

  * **`su` (Switch User)** switches your entire session to another user identity.
      * *Example:* `su - postgres`. The `-` is crucial—it loads that user's login environment (variables, path, aliases). Without it, you are a weird hybrid user that causes errors.
  * **`sudo` (SuperUser Do)** executes a single command with elevated privileges (usually root). It is safer because it logs the command and requires your password, not the target account's password.
      * *Pro Tip:* If you need a root shell, prefer `sudo -i` over `su root`. It keeps an audit trail that you logged in, whereas `su` might not be allowed depending on SSH configs.

### **Sudoers Configuration**

The `/etc/sudoers` file controls who can do what with `sudo`.

  * **`visudo`**: **Always** use this command to edit the sudoers file. Never open `/etc/sudoers` with `vim` or `nano` directly. `visudo` performs a syntax check before saving. If you make a typo in the sudoers file, you can lock everyone (including yourself) out of administrative access.

  * **Privilege Escalation Rules:** You can be very granular here. You don't have to give full `ALL=(ALL)` access.

      * *Example:* Allowing a deployment script to restart the web server without needing a password, but preventing it from doing anything else:
        ```text
        # User   Host=(User)  NOPASSWD: Command
        deploy   ALL=(root)   NOPASSWD: /usr/sbin/service nginx restart
        ```

    This is a core principle of "Least Privilege." If the `deploy` user is compromised, the attacker can restart Nginx, but they can't read `/etc/shadow` or wipe the disk.

Would you like to move on to **Networking** (ports, IP addresses, DNS) next?