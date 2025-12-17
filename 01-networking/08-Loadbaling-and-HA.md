
***

## ⚖️ Load Balancing & High Availability

### **Load Balancer Types**

Load balancers distribute incoming network traffic across a group of backend servers (a server pool). They are primarily categorized by the OSI layer at which they operate:

| Type | **Layer 4 (Transport Layer)** | **Layer 7 (Application Layer)** |
| :--- | :--- | :--- |
| **Logic** | Based purely on **IP addresses and ports** (TCP/UDP). | Based on **application data** (HTTP headers, URLs, cookies, SSL termination). |
| **Speed** | **Faster** and more efficient because it only reads the packet header. | **Slower** because it must inspect the entire packet payload. |
| **Visibility** | Low visibility into application content. | High visibility; allows for intelligent routing and content manipulation. |
| **Use Cases** | Simple TCP/UDP forwarding, high-volume transactional systems (e.g., DNS, simple web services). | Complex routing, URL path-based routing, A/B testing, microservices routing, SSL offloading. |

---

### **Health Checks**

**Health checks** are periodic tests performed by the load balancer to determine if a backend server is capable of receiving traffic.

* **Purpose:** To prevent the load balancer from sending traffic to an unresponsive, crashed, or otherwise unhealthy server.
* **Types:**
    * **L4 (Ping/TCP):** A simple check to see if the server is responding on a specific port (e.g., port 80 or 443).
    * **L7 (HTTP/HTTPS):** The load balancer requests a specific URL (e.g., `/healthz`). The server must respond with a successful HTTP status code (typically **200 OK**) within a defined timeout period to be considered healthy.

* **Action:** If a server fails a configured number of checks, the load balancer marks it as **unhealthy** and removes it from the rotation; traffic is automatically restored when checks begin passing again.

---

### **Session Persistence (Sticky Sessions)**

Load balancers typically use an algorithm (like Round Robin or Least Connections) to send new client requests to the next available server. However, in some applications (especially those that maintain state locally), a client must always return to the same backend server.

* **Concept:** **Session persistence** forces a client's subsequent requests to be directed to the *same* server that handled their initial request.
* **Mechanism (Cookie-based):** The load balancer injects an **HTTP cookie** into the client's first response, containing an identifier for the backend server. The client includes this cookie in all future requests, allowing the load balancer to correctly route the traffic.
* **Trade-off:** While necessary for stateful applications, it can negatively impact load distribution, as one server might become "stickier" and handle a disproportionate amount of traffic.

---

### **Reverse Proxy Basics**

A **reverse proxy** is a server that sits in front of one or more web servers, intercepting client requests. A Layer 7 load balancer often functions as a reverse proxy. 

* **Key Functions:**
    * **Security:** Hides the identity and private IP addresses of the backend servers.
    * **SSL Termination:** Decrypts incoming HTTPS traffic, allowing backend servers to handle unencrypted (and less resource-intensive) HTTP traffic.
    * **Caching:** Caches static content to improve response times.
    * **Load Balancing:** Distributes requests among multiple backend servers.

---

### **High Availability Concepts**

**High Availability (HA)** refers to the ability of a system to operate continuously without failure for a long time. This is achieved through redundancy and rapid recovery (failover).

* **Failover:** The process of automatically and transparently switching to a redundant or standby system when the primary system fails or exceeds its performance threshold.
    * *Active/Standby:* The standby unit is passive, only taking over if the active unit fails.
    * *Active/Active:* Both units handle traffic simultaneously, and if one fails, the other assumes the full load.






## 🔄 Load Balancing Algorithms



| Algorithm | Description | Use Case & Characteristics |
| :--- | :--- | :--- |
| **Round Robin** | Requests are distributed sequentially to each server in the pool. Server 1 gets request 1, Server 2 gets request 2, Server 3 gets request 3, and so on. | Simple, easy to implement. **Best for homogeneous server pools** where all servers have identical processing power and connection speed. Assumes all servers handle the load equally well. |
| **Weighted Round Robin (WRR)** | Assigns a **weight** to each server based on its capacity. Servers with a higher weight receive proportionally more requests. | Excellent for **heterogeneous server pools** (servers with different CPU/RAM). A server with double the capacity of another would receive twice the traffic. |
| **IP Hash (Source IP Hashing)** | A hash (mathematical key) is calculated based on the **client's source IP address**. This hash determines which server receives the request. | Ensures a specific client is always sent to the same server, achieving **session persistence** without needing cookies or L7 inspection. Useful when maintaining state is critical but L7 stickiness isn't feasible. |
| **Least Connections** | Directs new requests to the server with the **fewest active connections**. | **Best all-around dynamic algorithm** for maintaining balanced workload distribution. Highly effective for applications where processing time per request varies. |
| **Least Response Time** | Directs traffic to the server that has the **fewest active connections** AND the **fastest average response time** (latency). | Ideal for maximizing application performance and reducing client wait times. Requires the load balancer to actively measure and track application-level metrics. |
| **Resource-Based (Adaptive)** | Directs traffic based on an agent running on the server that reports its **current resource utilization** (CPU, memory, available bandwidth). | The most sophisticated method. Excellent for environments where server load can change rapidly or services might be CPU/memory intensive. |
