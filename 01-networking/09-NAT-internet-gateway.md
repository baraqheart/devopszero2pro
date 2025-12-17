

## 🔄 NAT & Internet Gateways

### **NAT Purpose**

**NAT (Network Address Translation)** 
Its primary historical purpose was to conserve public IPv4 addresses by allowing an entire private network to use a single public IP address when accessing the internet.

* **Core Function:** It modifies the IP address information in the header of an IP packet as it passes through a routing device.

---

### **Internet Gateways**

An **Internet Gateway (IGW)** is a service or device that enables communication between a private network (like a VPC in the cloud) and the public internet.

* **Function:** It serves two main purposes:
    1.  It provides a **target in the VPC route tables** for internet-routable traffic (i.e., the next hop for $0.0.0.0/0$).
    2.  It performs **1:1 NAT** for instances that are assigned public IP addresses, essentially allowing them to be directly addressed by the public internet.
* **Note:** In cloud environments (like AWS), the IGW is typically a highly available, redundant component managed by the cloud provider.

---

### **Egress vs. Ingress Flows**

These terms describe the direction of traffic flow, which is crucial for defining firewall and NAT policies.

* **Egress Traffic (Outbound):** Traffic **leaving** the private network (VPC/LAN) and moving toward an external destination (the internet).
   
* **Ingress Traffic (Inbound):** Traffic **entering** the private network (VPC/LAN) from an external source (the internet).
   

***
