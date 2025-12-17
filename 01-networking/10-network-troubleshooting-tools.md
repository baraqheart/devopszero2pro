
***

## 🔧 Network Troubleshooting Tools

| Tool | Purpose | Key Use Cases & Command Syntax |
| :--- | :--- | :--- |
| **ping** | Checks **reachability** and **latency** between two hosts using ICMP packets. | *Test basic connectivity:* `ping 8.8.8.8` |
| **traceroute / tracepath** | Maps the **network path** (or hops) a packet takes from source to destination. | *Find where traffic drops/slows:* `traceroute google.com` (Uses UDP/ICMP) |
| **mtr (My Traceroute)** | Combines the functionality of **`ping` and `traceroute`** into one. Provides continuous, real-time statistics on latency and packet loss for every hop. | *Diagnose intermittent loss:* `mtr -n google.com` (Interactive CLI tool) |
| **netstat / ss (Socket Statistics)** | Displays active **network connections**, routing tables, interface statistics, and multicast memberships. | *Check listening ports:* `sudo ss -tulpn` (or `netstat -tulpn`) *Check active connections:* `netstat -an` |
| **tcpdump** | A powerful command-line **packet sniffing** tool. Intercepts and logs packets passing through a network interface. | *Capture traffic on port 80:* `sudo tcpdump -i eth0 port 80` |
| **Wireshark** | A graphical user interface (GUI) tool for deep **packet analysis**. Used to visually inspect and decode captured traffic (often captured by `tcpdump`). | *Deep dive into handshake failures:* Analyze TLS/HTTP flows. |
| **nslookup / dig** | Tools used to query the **Domain Name System (DNS)** to retrieve records. **`dig`** is considered the modern, preferred tool, providing more detailed output. | *Check A-record:* `dig +short example.com A` *Check SOA:* `dig example.com SOA` |
| **curl** | A command-line tool for transferring data with URLs. Primarily used to **test API endpoints** and web connectivity. Supports many protocols (HTTP, HTTPS, FTP, etc.). | *Test a web endpoint and headers:* `curl -Iv https://api.service.com` |
| **wget** | A non-interactive command-line tool for **retrieving files** from the web. | *Download a package securely:* `wget https://example.com/file.zip` |
| **Log Analysis** | Reviewing structured and unstructured logs from various services (e.g., firewall logs, web server access logs, load balancer logs, system logs). | *Identify connection resets/timeouts:* Search web server logs for specific 5xx errors or connection closed messages. |

---

### **Practical Comparison: `netstat` vs. `ss`**

In modern Linux distributions, **`ss`** is generally preferred over **`netstat`** for performance reasons.

| Feature | `netstat` (Legacy) | `ss` (Modern) |
| :--- | :--- | :--- |
| **Speed** | Slow, especially on systems with many connections. | **Fast**, retrieves data directly from kernel space. |
| **Primary Use** | General overview of connections. | Detailed socket statistics, often used for performance tuning. |
| **Common Syntax** | `netstat -tulpn` | `ss -tulpn` (Virtually identical flags) |

### **Practical Comparison: `traceroute` vs. `mtr`**

If a simple `traceroute` shows high latency, **`mtr`** is the next step to identify if the issue is **sustained high latency** or **intermittent packet loss** at a specific hop.

* `traceroute` takes a snapshot of the path.
* `mtr` continuously sends probes and provides an **average** and **loss percentage** for each hop, immediately highlighting network instability.

***
