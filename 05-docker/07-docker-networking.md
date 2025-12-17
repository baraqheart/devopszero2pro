
By default, Docker containers are isolated from the network. 

Docker networking drivers allow you to control how containers talk to each other and to the outside world.

-----

## **1. Network Drivers**

Docker provides several drivers to handle different networking use cases.

### **A. Bridge Network (The Default)**

This is the default driver if you don't specify one.

 Docker creates a virtual bridge (usually `docker0`) on the host. Containers connected to this bridge get their own internal IP address (e.g., `172.17.0.2`).
  
Containers on the *default* bridge can talk to each other by IP address, but **not** by container name.

To make a container accessible from the outside, you must use **Port Mapping** (`-p 8080:80`).

### **B. Host Network Mode**

The container shares the networking namespace of the host directly. It does not get its own IP address.

This is the fastest option because there is no Network Address Translation (NAT) overhead.
Port conflicts. You cannot run two containers listening on Port 80 in host mode on the same machine.

`docker run --network host ...`



-----

## **2. User-Defined Networks (`docker network create`)**

Professional setups rarely use the default bridge. Instead, you create your own custom bridge networks.

**Why?**

1.  **Automatic DNS Resolution:** On a user-defined bridge, containers can resolve each other by **name** (e.g., `ping db`). On the default bridge, you must know the IP.

2.  **Isolation:** Containers in `network_A` cannot talk to containers in `network_B`, providing security.

**Commands:**

```bash
# Create a network
docker network create my-net

# Connect a container to it
docker run -d --name web --network my-net nginx

# Connect a running container to a network
docker network connect my-net existing-container
```

-----

## **3. Container-to-Container Communication**

When two containers are on the same User-Defined Network, they can communicate using their container names as hostnames.

**Example Scenario:**

  * **Container 1 (Web):** Named `my-web`
  * **Container 2 (Database):** Named `my-db`

If both are on `my-net`, the Web container can connect to the database using the connection string: `postgres://user:pass@my-db:5432`.

**Note:** You do **not** need to expose ports (`-p`) for container-to-container communication. Port mapping is only required if you need to access the service from the *Host* (outside Docker).

-----

## **4. DNS Resolution Inside Containers**

Docker has an embedded DNS server (always at `127.0.0.11` inside the container).

1.  When `my-web` tries to ping `my-db`, the request goes to `127.0.0.11`.
2.  Docker checks if `my-db` exists in the same network.
3.  If yes, it returns the internal IP (`172.18.0.x`).
4.  If no (e.g., you ping `google.com`), it forwards the request to the Host's configured DNS nameservers (like `8.8.8.8`).

-----

### **Summary Table**

| Network Type | Communication Method | Best For |
| :--- | :--- | :--- |
| **Default Bridge** | IP Address only | Simple, standalone containers. |
| **User-Defined Bridge** | **DNS (Container Name)** | Multi-container apps (Web + DB). |
| **Host** | Localhost | High performance / Networking tools. |
| **None** | None | Maximum security / Batch jobs without net access. |

-----

