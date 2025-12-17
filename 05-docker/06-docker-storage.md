

By default, data in a container is **ephemeral**. If you delete the container, the data inside its writable layer is lost forever. 

Docker provides two primary ways to persist data: 

* **Volumes** 

* **Bind Mounts**.

-----

## **Docker Storage Drivers**

Before understanding how to save data *outside* the container, it helps to understand how data is stored *inside* it.

  * **Union Filesystems:** Docker uses storage drivers to stack image layers (read-only) and a container layer (read-write) into a single unified view.

  * **`overlay2`:** This is the default and recommended driver for most Linux distributions today. It is fast and efficient.
  * **Other drivers:** `btrfs`, `zfs`, `vfs`, `devicemapper` (mostly legacy or specialized use cases).
  * **The Rule:** Do **not** use the storage driver for heavy write workloads (like databases). Writing to the container's writable layer incurs a performance penalty. Always use Volumes for high I/O.

-----

## **Volumes vs. Bind Mounts**

### **A. Volumes (The "Docker Way")**

Volumes are file systems managed completely by Docker. They are stored in a part of the host filesystem owned by Docker (`/var/lib/docker/volumes/` on Linux).

  * **Pros:** Easy to back up, work on both Linux and Windows containers, safe from accidental deletion by the host user.
  * **Commands:**
      * **Create:** `docker volume create my-db-data`
      * **List:** `docker volume ls`
      * **Inspect:** `docker volume inspect my-db-data` (Shows the actual path on the host).
      * **Remove:** `docker volume rm my-db-data`
      * **Usage:**
        ```bash
        docker run -d -v my-db-data:/var/lib/mysql mysql
        ```

### **B. Bind Mounts (The "Direct Link")**

Bind mounts map a specific file or directory on the **Host** to a file or directory in the **Container**.

  * **Pros:** Essential for sharing configuration files or source code during development (e.g., "Live Reload").
  * **Cons:** Dependent on the host's specific file structure; potential permission issues.
  * **Usage:**
    ```bash
    # Map current folder (.) to /app inside container
    docker run -d -v $(pwd):/app node-app
    ```

-----

## ** Volume Lifecycle & Backup Strategies**

Since volumes are just directories managed by Docker, backing them up usually involves mounting them to a temporary container.

### **How to Back Up a Volume**

You cannot simply "copy" the volume file if the database is running.

1.  **Stop the container** attached to the volume (to ensure data consistency).
2.  **Run a temporary "helper" container** that mounts both the volume and a local backup folder.
3.  **Tar the contents.**

**The "One-Liner" Backup Command:**

```bash
docker run --rm \
  -v my-db-data:/data \
  -v $(pwd):/backup \
  alpine \
  tar -czvf /backup/backup.tar.gz /data
```

  * **`--rm`**: Remove the helper container immediately after it finishes.
  * **`-v my-db-data:/data`**: Mount the volume we want to save.
  * **`-v $(pwd):/backup`**: Mount our current host directory to save the file.
  * **`tar ...`**: Compress the data.

-----

## **4. Using Volumes in Docker Compose**

In `docker-compose.yml`, volumes are defined in two places: at the **service level** (to map them) and at the **top level** (to define them).

```yaml
version: '3.8'

services:
  db:
    image: postgres:13
    volumes:
      - db_data:/var/lib/postgresql/data  # Named Volume
      - ./config:/etc/postgresql          # Bind Mount

  web:
    image: nginx
    volumes:
      - ./html:/usr/share/nginx/html      # Bind Mount

# Top-level definition is required for Named Volumes
volumes:
  db_data:
```

-----

