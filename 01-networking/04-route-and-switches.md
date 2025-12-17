 ***

## ⚙️ Routing & Switching Essentials

### **Switch Operation**

A **switch** operates at **Layer 2** (Data Link Layer) of the OSI model. Its primary function is to forward data frames between devices on the same **Local Area Network (LAN)** based on **MAC addresses**.

* **MAC Address Table (Content-Addressable Memory or CAM Table):** The core intelligence of a switch. It maps the **MAC addresses** of connected devices to the specific **switch port** they are plugged into.
    * *Learning:* When a switch receives a frame, it reads the **source MAC address** and records it, along with the incoming port, in the CAM table.
    * *Aging:* Entries are typically timed out after a period of inactivity to keep the table current.
* **Frame Forwarding Logic:**
    1.  **Unknown Unicast:** If the switch receives a frame destined for a MAC address *not* in its table, it **floods** the frame out *all* ports (except the ingress port).
    2.  **Known Unicast:** If the destination MAC address is in the table, the switch performs **unicast forwarding**, sending the frame only out the corresponding port.
    3.  **Broadcast/Multicast:** Broadcast frames (destination MAC of all F's) are always flooded out all ports.


---

### **Router Operation**

A **router** operates at **Layer 3** (Network Layer) and connects different **IP networks** (subnets). Its primary function is to forward **IP packets** between networks based on **IP addresses**.

* **Routing Table (Forwarding Information Base or FIB):** The router's intelligence. It stores routes (paths) to various network destinations.
    * *Table Entries:* Each entry usually contains the **Destination Network** (the subnet), the **Subnet Mask**, the **Gateway/Next-Hop IP** (the next router in the path), and the **Interface** (the router's own port to exit).
* **Next-Hop Logic:**
    1.  When a router receives a packet, it extracts the **Destination IP address**.
    2.  It compares the Destination IP against entries in its routing table (using a logical AND operation with the subnet mask).
    3.  It selects the **Best Match** (the route with the longest prefix length, known as the **Longest Prefix Match**).
    4.  It consults the selected entry to find the **Next-Hop IP address**—the IP of the next router to send the packet to—and the exit interface.

---

### **ARP (Address Resolution Protocol)**

ARP is a protocol used to dynamically map a **Layer 3 IP address** to a **Layer 2 MAC address** within the same network segment. This mapping is essential for sending a packet to the final destination on the local subnet.

* **ARP Table (ARP Cache):** A temporary storage maintained by every host (PC, server, router) that stores recently learned IP-to-MAC mappings. Entries are timed out frequently.
* **ARP Request/Response Flow:**
    1.  **Request:** A host wants to communicate with an IP address ($192.168.1.10$) on its local network but doesn't know its MAC address. The host sends a **broadcast ARP Request** frame (addressed to all MAC addresses) asking, "Who has $192.168.1.10$? Tell me your MAC address."
    2.  **Response:** The device with the IP $192.168.1.10$ receives the broadcast and replies with a **unicast ARP Response** (or ARP Reply) containing its MAC address.
    3.  The initiating host updates its ARP table and can now encapsulate its IP packet into a frame for delivery. 


***

