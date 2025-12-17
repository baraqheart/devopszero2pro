Here is a guide to **Docker Security** 🛡️, covering essential practices for hardening your containers and the Docker host.

-----

## **1. Docker User Permissions**

A container, by default, runs its main process as `root` inside the container. If an attacker manages to escape the container (a "container breakout"), they gain **root access** on the host machine. These practices limit that risk:

### **A. Non-Root User in the Container**

The simplest defense is running the container process as a non-root user.

  * **Dockerfile Instruction:** Use the `USER` instruction in your Dockerfile.
    ```dockerfile
    # Create a non-root user and group
    RUN adduser -D appuser
    # Switch to the new user for subsequent commands
    USER appuser
    # The final CMD will run as 'appuser'
    CMD ["node", "server.js"]
    ```

### **B. Rootless Mode**

This configures the Docker daemon itself to run as a non-root user.

  * **Benefit:** Since the Docker daemon and the containers it manages are not running as the host's root, a security flaw in the daemon cannot automatically give the attacker root privileges on the host OS.

### **C. User Namespaces (Userns)**

User namespaces map the container's root user (UID 0) to an unprivileged user ID on the host (e.g., UID 100000).

  * **Benefit:** If an attacker gets root access inside the container, they only have the unprivileged host ID (100000) outside, severely limiting the damage they can do.

-----

## **2. Image Scanning**

Image scanning tools analyze the contents of your image (libraries, packages) and check them against known **CVEs (Common Vulnerabilities and Exposures)** databases.

### **A. Trivy**

Trivy is a popular open-source, easy-to-use scanner that is highly accurate.

  * **Usage:**
    ```bash
    trivy image my-app:latest
    ```
  * **What it finds:** OS package vulnerabilities (e.g., in Ubuntu), application dependency vulnerabilities (e.g., in Node or Python libraries), and configuration issues.

### **B. Docker Scan**

The Docker CLI integrates with security partners (like Snyk) to provide image scanning directly.

  * **Usage:**
    ```bash
    docker scan my-app:latest
    ```

-----

## **3. Sensitive data**

Never put sensitive data (like database passwords, API keys, or certificates) directly into:

1.  The Dockerfile (it gets baked into a layer).
2.  The `docker-compose.yml` file.
3.  Environment variables (`-e`) that can be exposed via `docker inspect`.


-----

## **4. Restricting Container Capabilities**

Linux grants processes a set of **capabilities** instead of simply giving them all-or-nothing root access. Docker runs containers with a reduced, but still powerful, set of capabilities by default.

### **A. Dropping Capabilities (`--cap-drop`)**

You can remove unnecessary privileges to tighten security.

  * **Example:** Most web apps don't need to change system file ownership.
    ```bash
    # Drop the ability to set file ownership
    docker run --cap-drop=CHOWN --cap-drop=NET_RAW my-app
    ```

### **B. Adding Capabilities (`--cap-add`)**

You can selectively add back only the necessary privileges.

  * **Example:** If you need to debug network traffic inside a container, you might temporarily need the `NET_ADMIN` capability.
    ```bash
    # Add the ability to manage network interfaces
    docker run --cap-add=NET_ADMIN my-app ip addr add 192.168.1.1/24 dev eth0
    ```
  * **`NET_RAW`** capability is often dropped by default but is required to run basic networking tools like `ping`.

-----

## **5. Using Trusted Base Images**

The base image you choose is responsible for over **90%** of your image's operating system security profile.

  * **Official Images:** Always prefer **Official Images** from Docker Hub (e.g., `python`, `node`, `alpine`) over random community images. They are better maintained and scanned.
  * **Minimalism:** Use **minimal variants** (e.g., `alpine`, `slim`). They contain fewer packages, which means a smaller attack surface and fewer vulnerabilities to patch.
  * **Pinning:** Always use a specific tag in your `FROM` line (e.g., `FROM node:18.17.0-slim`) instead of `FROM node:latest` to ensure reproducible and consistent builds.

-----
