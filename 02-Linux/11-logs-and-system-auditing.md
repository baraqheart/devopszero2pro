
Here is the breakdown of how to track what is happening on your system. 

In DevOps, logs are your primary source of truth. When something breaks, "check the logs" is always step one.

-----

### **Log Files Location (`/var/log`)**

Historically, Linux applications write plain text files to the `/var/log` directory. While specific applications (like Nginx or Postgres) might have their own subdirectories here, there are a few standard files you will check constantly:

  * **`/var/log/syslog`** (or `/var/log/messages` on RHEL/CentOS): The generic "catch-all" log. If a service doesn't have its own log file, it usually writes here.
  * **`/var/log/auth.log`** (or `/var/log/secure`): Tracks security events. This is where you look to see if someone is trying to brute-force SSH into your server or who ran a `sudo` command.
  * **`/var/log/dmesg`**: Contains kernel buffer messages. This is vital for debugging hardware issues (e.g., a hard drive failing or a network card driver crashing).
  * **`/var/log/kern.log`**: Similar to dmesg, but persistent. It logs kernel warnings and errors.

### **Viewing Logs (`tail`, `less`, `grep`)**

You rarely open a log file in a text editor like `vim` or `nano` because they load the whole file into memory (which can crash your terminal if the log is huge) and you might accidentally edit it.

  * **`tail -f` (Follow):** The standard for real-time monitoring.
      * *Scenario:* You are testing a new API endpoint and want to see the requests hit the server as you make them.
      * *Command:* `tail -f /var/log/nginx/access.log`
  * **`less`:** The best tool for reading historical logs. It supports navigation (PageUp/Down) and search (`/search_term`).
      * *Scenario:* You need to find an error that happened 3 hours ago.
      * *Command:* `less /var/log/syslog` (Press `Shift+G` to jump to the end, then scroll up).
  * **`grep`:** Used to filter noise.
      * *Scenario:* You only care about errors, not info messages.
      * *Command:* `grep -i "error" /var/log/syslog`

### **Journald (`journalctl`)**

Modern Linux distros (using `systemd`) have moved beyond plain text files to a binary logging system called the **Journal**. It captures everything: kernel messages, service logs, and stdout/stderr from applications.

  * **`journalctl`**: The command to query this database.
      * *View everything:* `journalctl` (shows logs starting from the very first boot record available).
      * *Follow live (like tail -f):* `journalctl -f`.
      * *Filter by Service:* This is the most useful feature. You don't need to know *where* the log file is; you just need the service name.
          * *Command:* `journalctl -u nginx` (Show me all logs for the Nginx unit).
      * *Filter by Time:*
          * *Command:* `journalctl --since "1 hour ago"`
      * *Filter by Priority:*
          * *Command:* `journalctl -p err` (Show me only errors and critical failures).

> **Pro Tip:** If your disk is filling up, check the journal size. You can vacuum old logs safely: `journalctl --vacuum-time=2d` (delete logs older than 2 days).

### **Auditing Basics (`auditd`)**

Standard logs tell you *what* happened (e.g., "Service stopped"). The Audit Daemon (`auditd`) tells you *who* did it and precisely *how*. It is required for compliance (SOC2, HIPAA, PCI-DSS).

  * **`auditd`**: The daemon that listens for specific kernel events.
  * **`ausearch`**: The tool to query audit logs (which are stored in `/var/log/audit/audit.log`).
      * *Scenario:* A critical configuration file was deleted, and you need to know which user did it.
      * *Command:* `ausearch -f /etc/passwd` (Search for events involving this specific file).
  * **`auditctl`**: Used to set up rules.
      * *Example:* Watch a file for any write/change (w) or attribute change (a) and tag it with a key ("passwd\_change").
        ```bash
        auditctl -w /etc/passwd -p wa -k passwd_change
        ```

This level of logging is "noisy." You usually only enable `auditd` on specific, sensitive files or binaries, rather than the whole system.

