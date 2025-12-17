***

## 🌐 IP Addressing & Subnetting

This section covers the core concepts of addressing on TCP/IP networks, specifically focusing on IPv4 and IPv6 structures, address types, and the techniques used to logically segment networks (subnetting, CIDR, VLSM, and supernetting).

---

### **IPv4 Structure**

IPv4 addresses are **32-bit** numbers, typically represented in **dotted-decimal notation** (four octets separated by dots, e.g., $192.168.1.1$). Historically, IPv4 used a class-based system to define the network and host portions of an address.

| Class | Range (First Octet) | Default Subnet Mask | Use Case |
| :---: | :---: | :---: | :--- |
| **A** | 1-126 | 255.0.0.0 | Large networks |
| **B** | 128-191 | 255.255.0.0 | Medium-sized networks |
| **C** | 192-223 | 255.255.255.0 | Small networks |
| **D** | 224-239 | N/A | Multicasting |
| **E** | 240-255 | N/A | Experimental/Reserved |

* **Ranges:**
    * **Loopback Address:** $127.0.0.0/8$ (Most commonly $127.0.0.1$). Used for testing local machine services.
    * **APIPA (Automatic Private IP Addressing):** $169.254.0.0/16$. Used when a device can't get an IP from a DHCP server.
    * **Link-Local:** $0.0.0.0$. Used by a host during the boot process to indicate it doesn't have an address.
    * **Broadcast:** The highest address in a network, used to send data to all hosts on that network.
    * **Network Address:** The lowest address in a network, used to identify the network itself.

---

### **IPv6 Structure**

IPv6 was developed to address the IPv4 address exhaustion problem, using **128 bits** for addresses.

* **Notation:** Addresses are written as **eight groups of four hexadecimal digits** separated by colons, e.g., $2001:0db8:85a3:0000:0000:8a2e:0370:7334$.
* **Compression Rules:** To simplify notation:
    1.  **Leading Zeros:** Omit leading zeros in any 4-digit block. (e.g., $0db8 \to db8$).
    2.  **Double Colon (::):** Replace a single contiguous string of one or more blocks of **all zeros** with a double colon. **This can only be done once** in an address.
    * *Example of Compression:* The address $2001:0db8:0000:0000:0000:8a2e:0370:7334$ can be compressed to $2001:db8::8a2e:370:7334$.

---

### **Public vs. Private IP Addresses**

* **Private Addresses:** Non-routable addresses used for hosts within a private network (like a home or corporate LAN). They are defined by RFC 1918. 
    * *Examples (The Private Ranges):*
        * **Class A:** $10.0.0.0$ to $10.255.255.255$ ($10.0.0.0/8$)
        * **Class B:** $172.16.0.0$ to $172.31.255.255$ ($172.16.0.0/12$)
        * **Class C:** $192.168.0.0$ to $192.168.255.255$ ($192.168.0.0/16$)
    * **NAT (Network Address Translation)** is used to translate private addresses into a single public address when accessing the internet.
* **Public Addresses:** Globally unique and routable on the internet. Assigned by ISPs and registrars.

---

### **CIDR Notation**

**CIDR (Classless Inter-Domain Routing)** is the current standard for IP addressing, replacing the rigid class-based system.

CIDR expresses the **subnet mask** by appending a **slash (/) and a decimal number** to the IP address. This number represents the **count of network bits** (bits set to 1 in the subnet mask).
* **Example:** $192.168.1.0/24$ means the first 24 bits are the network ID, and the remaining $32 - 24 = 8$ bits are for hosts.

---

### **Subnet Masks**

A **Subnet Mask** is a 32-bit number used to differentiate the **Network ID** from the **Host ID** within an IP address.

* **Function:** When a router performs a logical **AND** operation between an IP address and its subnet mask, the result is the **Network Address**.
* **Format:** The mask consists of contiguous ones (representing the network part) followed by contiguous zeros (representing the host part).
* **Example:**
    * **CIDR /24** corresponds to the dotted-decimal mask **255.255.255.0**.
    * **CIDR /16** corresponds to the mask **255.255.0.0**.

---

### **Subnet Calculations**

Subnetting is the process of borrowing bits from the host portion of an IP address to create new, smaller **subnetworks**. This reduces broadcast traffic and improves network management. 

* **Key Calculations (for a given subnet):**
    * **Network Address:** The first address in the range (all host bits are 0).
    * **Broadcast Address:** The last address in the range (all host bits are 1).
    * **Host Ranges:** The usable addresses between the Network and Broadcast addresses.
    * **Number of Subnets:** $2^n$ (where $n$ is the number of bits borrowed).
    * **Number of Usable Hosts per Subnet:** $2^h - 2$ (where $h$ is the number of host bits remaining; we subtract 2 for the Network and Broadcast addresses).

---



## 🧮 Subnet Calculation Exercise

We'll use the private Class C network **$192.168.10.0$** and assume we need to create **5 usable subnets**.

### **Step 1: Determine the Required Subnet Bits ($n$)**

The formula for the number of subnets is $2^n$, where $n$ is the number of bits borrowed from the host portion. We need at least 5 subnets.

* If $n=2$, $2^2 = 4$ (Not enough)
* If $n=3$, $2^3 = 8$ (**This is the number we use**)

We need to borrow **3 bits** ($n=3$) to create 8 total subnets.

---

### **Step 2: Calculate the New Subnet Mask**

An original Class C mask is $255.255.255.0$ or $/24$. We borrow 3 host bits:

* **Original Mask:** $11111111.11111111.11111111.\underline{00000000}$ (24 bits)
* **New Mask:** $11111111.11111111.11111111.\underline{11100000}$ (24 + 3 = **27 bits**)

The last octet in binary is $11100000$, which is $128 + 64 + 32 = 224$ in decimal.

* **New Subnet Mask:** $255.255.255.224$ (or **/27** in CIDR notation).

---

### **Step 3: Determine Host Bits ($h$) and Usable Hosts**

The host bits ($h$) are the remaining bits in the last octet. The last octet has 8 bits, and we used 3 for the network, leaving:

* **Host Bits ($h$):** $8 - 3 = **5$ bits**
* **Total Addresses per Subnet:** $2^h = 2^5 = **32$ addresses**
* **Usable Hosts per Subnet:** $2^h - 2 = 32 - 2 = **30$ usable hosts**

The **block size** (the increment of each subnet) is 32.

---

### **Step 4: List the Subnets, Ranges, and Broadcasts**

We can now list the **8 total subnets** created by borrowing 3 bits. We only need 5, but the addressing space gives us 8.

| Subnet Number | Network Address (The $N$ in $192.168.10.N$) | Usable Host Range | Broadcast Address |
| :---: | :---: | :---: | :---: |
| **Subnet 0** | **.0** | $192.168.10.1$ to $192.168.10.30$ | **.31** |
| **Subnet 1** | **.32** | $192.168.10.33$ to $192.168.10.62$ | **.63** |
| **Subnet 2** | **.64** | $192.168.10.65$ to $192.168.10.94$ | **.95** |
| **Subnet 3** | **.96** | $192.168.10.97$ to $192.168.10.126$ | **.127** |
| **Subnet 4** | **.128** | $192.168.10.129$ to $192.168.10.158$ | **.159** |
| Subnet 5 | **.160** | $192.168.10.161$ to $192.168.10.190$ | **.191** |
| Subnet 6 | **.192** | $192.168.10.193$ to $192.168.10.222$ | **.223** |
| Subnet 7 | **.224** | $192.168.10.225$ to $192.168.10.254$ | **.255** |

The **5 usable subnets** you needed are Subnet 0 through Subnet 4 (or any 5 of the 8).

---
