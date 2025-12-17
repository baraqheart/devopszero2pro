**DHCP** is vital for the dynamic management of IP addresses, which is essential for scaling infrastructure. If DHCP fails, endpoints can't get on the network.


***

## ⚙️ DHCP & Address Allocation

### **Purpose of DHCP**

**DHCP (Dynamic Host Configuration Protocol)** is a network protocol that automatically assigns IP configuration parameters (IP addresses, subnet mask, default gateway, etc.) to client devices.

* **Automation:** Eliminates the need for manual, static IP configuration, reducing administrative overhead and errors.
* **Efficiency:** Allows IP addresses to be **reused** and managed centrally, preventing address conflicts.

---

### **DHCP Lease Process (DORA)**

When a client (e.g., a laptop or server) boots up and needs an IP address, it goes through a four-step exchange with a DHCP server, often referred to by the acronym **DORA**: 

1.  **Discover (Client $\to$ Server, Broadcast):** The client sends a **broadcast** message to the network asking, "Are there any DHCP servers out there?" It does this because it doesn't have an IP address yet and can't route.
2.  **Offer (Server $\to$ Client, Broadcast/Unicast):** Any available DHCP server receives the Discover and sends an **Offer** back. This packet contains a **proposed IP address** and other configuration parameters. Multiple servers may offer an IP.
3.  **Request (Client $\to$ Server, Broadcast):** The client receives the offers, selects one (usually the first one it received), and sends a **Request** broadcast, formally asking to use the offered configuration. This broadcast also informs any other offering servers that their offers were declined.
4.  **Acknowledge (Server $\to$ Client, Unicast):** The selected DHCP server sends a final **ACK** (Acknowledgment) message. This confirms the lease, commits the IP to the client in the server's database, and includes all necessary configuration parameters (like the subnet mask, gateway, and lease time).

---

### **DHCP Reservations**

A DHCP **reservation** (also called a fixed or static mapping) is a configuration on the DHCP server that ensures a specific client always receives the **same IP address** from the pool.

The reservation maps a **MAC address** of the client's network interface card (NIC) to a **permanent IP address**.

A typical usecase for DHCP reservations is Critical network devices, infrastructure services, or servers that rely on a predictable IP address (e.g., firewalls, routers, printers, or legacy servers). 

The address is still assigned via DHCP, but it is reserved and outside the pool of dynamically assigned addresses.

---

### **DHCP Options**

**DHCP Options** are additional configuration parameters included in the **Offer** and **Acknowledge** packets to fully configure the client's network stack.

| DHCP Option | Code | Purpose |
| :---: | :---: | :--- |
| **Default Gateway** | 3 | Specifies the **router IP address** the client should use to communicate with hosts outside its subnet. |
| **DNS Servers** | 6 | Specifies the IP addresses of the **DNS resolvers** the client should use to translate domain names. |
| **NTP Servers** | 42 | Specifies the IP addresses of the **Network Time Protocol (NTP)** servers used to synchronize the client's clock. |
| **Lease Time** | 51 | Specifies, in seconds, the duration for which the client can use the assigned IP address before it must attempt to renew the lease. |

---