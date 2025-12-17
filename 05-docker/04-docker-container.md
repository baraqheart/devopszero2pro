Here is a guide to **Docker Containers**. This is where the action happens—turning a static image into a running, functional application.

-----

## **1. Running Containers (`docker run`)**

The `docker run` command creates and starts a container. It is the most frequently used command and has several critical flags that configure how the container interacts with your host system.

### **The Command Structure**

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

### **Key Options**

| Flag | Meaning | Example | Explanation |
| :--- | :--- | :--- | :--- |
| **`-d`** | **Detached** | `docker run -d nginx` | Runs the container in the background. Without this, the container effectively "hijacks" your terminal until you hit Ctrl+C. |
| **`-p`** | **Port Map** | `docker run -p 8080:80 nginx` | Maps **Host Port : Container Port**. Accessing `localhost:8080` on your machine sends traffic to port `80` inside the container. |
| **`-v`** | **Volume** | `docker run -v /host/data:/data nginx` | Mounts a directory. **Host Path : Container Path**. Changes made in `/data` inside the container persist in `/host/data` on your machine. |
| **`-e`** | **Env Var** | `docker run -e MY_VAR=hello nginx` | Sets environment variables inside the container. Essential for configuring database passwords, API keys, or debug modes. |
| **`--name`**| **Name** | `docker run --name my-web nginx` | Assigns a custom name (e.g., `my-web`) instead of a random one (like `vigorous_babbage`). |

**Full Example:**

```bash
docker run -d --name web-server -p 8080:80 -v ./html:/usr/share/nginx/html -e ENV=production nginx
```

-----

## **2. Managing Lifecycle**

Once a container is running, you often need to pause or reboot it.

  * **`docker stop <name>`**: Sends a **SIGTERM** signal. This asks the container to shut down gracefully (saving data, closing connections).
  * **`docker start <name>`**: Starts a stopped container. It retains the same ID and filesystem changes from when it was last run.
  * **`docker restart <name>`**: Combines stop and start. Useful after changing configuration files.

> **Note:** If a container is stuck, you can use `docker kill <name>` to force-stop it immediately (SIGKILL).

-----

## **3. Interacting & Debugging**

### **Container Logs (`docker logs`)**

When a container runs in detached mode (`-d`), you can't see its output. The logs command shows you the `stdout` and `stderr` streams.

  * **View logs:** `docker logs <container_name>`
  * **Follow logs (Real-time):** `docker logs -f <container_name>` (Press Ctrl+C to exit).
      * *This is similar to `tail -f` in Linux.*

### **Exec into Containers (`docker exec -it`)**

This allows you to open a shell *inside* a running container to troubleshoot, inspect files, or run database queries.

```bash
docker exec -it <container_name> /bin/bash
```

  * **`-i` (Interactive):** Keep STDIN open.
  * **`-t` (TTY):** Allocate a pseudo-terminal.
  * **`/bin/bash`:** The command to run. (Note: Alpine Linux images often only have `/bin/sh`).

-----

## **4. Inspecting & Monitoring**

### **`docker inspect`**

Returns a massive JSON object with every configuration detail of the container (IP address, volume mounts, environment variables).

  * **Tip:** Use `grep` to find what you need.
    ```bash
    docker inspect <container_name> | grep IPAddress
    ```

### **`docker stats`**

Displays a live stream of resource usage statistics for running containers.

  * **Metrics:** CPU %, Memory usage, Network I/O, and Block I/O.
  * **Usage:**
    ```bash
    docker stats
    ```

-----

## **5. Removing Containers**

Containers consume disk space. It is good practice to clean them up when they are no longer needed.

  * **Remove a specific container:**

    ```bash
    docker rm <container_name>
    ```

    *(Note: The container must be stopped first, or use `docker rm -f` to force it).*

  * **Mass Cleanup (`prune`):**

    ```bash
    docker container prune
    ```

      * Removes **all stopped** containers in one go.

-----
