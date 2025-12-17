Here is the breakdown of Linux networking. In DevOps, 90% of "application errors" turn out to be networking issues (firewalls, DNS, or wrong ports). Mastering these tools makes you the person who solves the outage.

---

### **Network Configuration**

For a long time, `ifconfig` was the standard, but it is technically deprecated. You need to get comfortable with the `ip` command suite (from `iproute2`), which is more powerful and installed on all modern distros.

* **`ip`**: The Swiss Army knife for interface management.
    * **View IP addresses:** `ip addr show` (or just `ip a`). This shows you your interfaces (like `eth0`, `ens33`), their IP addresses, and status (UP/DOWN).
    * **View Routing Table:** `ip route`. This tells you how traffic leaves your box. If you can't reach the internet, check if you have a `default` route listed here.
    * **Modify State:** `ip link set eth0 up` / `down`.

* **`nmcli` (Network Manager CLI)**: While `ip` changes current settings (which reset on reboot), `nmcli` is used to configure persistent connections, especially on RHEL/CentOS systems.
    * *Example:* `nmcli connection show` lists your active profiles.

> **Note:** If you are on an older system or a quick Docker container, `ifconfig` is still fine to use, but `ip` is what you should script with.

---

### **DNS Configuration**

When your server complains it "Typically cannot resolve hostname," check these two files immediately.

* **`/etc/hosts`**: This is your local, manual override. The system checks this file *before* asking a DNS server.
    * *Use Case:* You are migrating a database. You can edit this file to point `db.prod.local` to the *new* IP address to test your application before switching the actual DNS for everyone else.
    * *Format:* `192.168.1.50  my-test-db.local`

* **`/etc/resolv.conf`**: This tells the server *who* to ask for DNS queries.
    * It contains lines like `nameserver 8.8.8.8`.
    * *Warning:* On modern Systemd Linux (Ubuntu 20.04+, RHEL 8+), this file is often a symlink managed by `systemd-resolved`. Editing it manually might work temporarily, but your changes will be overwritten on reboot unless you configure the actual network manager.

---

### **Network Diagnostics**

Is the server down, or is the network just slow?

* **`ping`**: The "Hello World" of networking. It uses ICMP packets to check reachability.
    * *Example:* `ping -c 4 google.com` sends 4 packets and stops. If it hangs, it's likely a firewall dropping the traffic. If it returns "Destination Host Unreachable," you likely have a routing issue.

* **`traceroute`**: Shows the path packets take to reach a destination. It lists every router (hop) in between.
    * *Use Case:* If a connection to a partner API is slow, `traceroute` shows you if the delay is inside your datacenter (Hop 1-3) or somewhere on the public internet (Hop 10+).

* **`mtr` (My Traceroute)**: This combines `ping` and `traceroute` into a real-time, dynamic dashboard. It is the best tool for diagnosing packet loss.
    * *Action:* Run `mtr google.com`. It refreshes constantly. If you see 0% loss at hop 1 and 2, but 50% loss at hop 3, you have pinpointed exactly which router is failing.

---

### **Socket and Port Analysis**

You launched your web server, but you can't access it. Is it actually running? Is it listening on the right port?



* **`netstat`**: The classic tool, but like `ifconfig`, it's slowly being replaced.
    * *Common flags:* `netstat -tulpn`.
        * `t`: TCP
        * `u`: UDP
        * `l`: Listening sockets only
        * `p`: Show the PID/Program name (Crucial!)
        * `n`: Numeric (show IPs instead of resolving hostnames, which is faster).

* **`ss` (Socket Statistics)**: The modern replacement for `netstat`. It is faster and handles more connections.
    * *Example:* `ss -tulpn` works exactly like netstat but is preferred on high-traffic servers.
    * *Check established connections:* `ss -s` gives a summary of how many TCP connections are currently open.

* **`lsof` (List Open Files)**: Since "everything is a file," a network connection is just a file.
    * *The Magic Command:* `lsof -i :80`.
    * *Result:* This tells you *exactly* which process (nginx, apache, python) is holding port 80. If you try to start Nginx and it fails saying "Address already in use," this command tells you who the culprit is so you can kill it.


