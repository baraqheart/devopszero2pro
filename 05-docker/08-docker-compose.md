
While the Docker CLI (`docker run`) is great for single containers, **Docker Compose** is the standard tool for defining and running multi-container applications. It allows you to configure your entire application stack (API, Database, Cache) in a single YAML file.

-----

## **1. Structure of `docker-compose.yml`**

The Compose file is divided into three main sections: **Services**, **Volumes**, and **Networks**.


for example:

```yaml
services:

networks:

volumes:

```

### **Example: A Web Server + Database Stack**

```yaml
version: '3.8'  # Optional in newer versions, but good for compatibility

services:
  # Service 1: The Web App
  web:
    image: nginx:latest
    ports:
      - "8080:80"        # Host:Container
    volumes:
      - ./html:/usr/share/nginx/html
    networks:
      - my-app-net
    depends_on:
      - db

  # Service 2: The Database
  db:
    image: postgres:13
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}  # Uses variable from .env
    volumes:
      - db_data:/var/lib/postgresql/data # Persist data
    networks:
      - my-app-net

# Define persistent storage
volumes: 
  db_data:

# Define custom network
networks:
  my-app-net:
```


  * **Services:** The computing components (containers). `web` and `db` are now hostnames. The web container can reach the database at `postgres://db:5432`.

  * **Volumes:** Named volumes (like `db_data`) ensure your database files survive when containers are removed.

  * **Networks:** Placing both services on `my-app-net` isolates them from other containers on your system.

-----

## **2. Environment Variables (`.env`)**

Hardcoding passwords in your YAML file is a security risk. Docker Compose automatically looks for a file named **`.env`** in the same directory.

**File: `.env`**

```bash
DB_PASSWORD=secret123
DB_USER=admin
```

**File: `docker-compose.yml`**

```yaml
services:
  db:
    environment:
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
```


  * **Usage:** When you run `docker compose up`, Docker substitutes the variables.

-----

## **3. Orchestration Commands**

In modern Docker (V2), the command is `docker compose` (with a space). The older `docker-compose` (with a dash) is legacy.

| Command | Action |
| :--- | :--- |
| **`docker compose up -d`** | Builds images (if needed), creates networks/volumes, and starts containers in **Detached** mode. |
| **`docker compose down`** | Stops and **removes** containers and networks. (Data in named volumes is preserved). |
| **`docker compose down -v`**| **Destructive:** Stops everything AND deletes the named volumes (Database data is lost). |
| **`docker compose stop`** | Stops the containers but does not remove them. |
| **`docker compose ps`** | Lists the status of containers managed by this specific Compose file. |


## **4. Managing Logs**

Instead of checking each container individually, Compose aggregates logs.

  * **View all logs:**
    ```bash
    docker compose logs
    ```
  * **Follow logs (tail):**
    ```bash
    docker compose logs -f
    ```
  * **View specific service logs:**
    ```bash
    docker compose logs -f db
    ```

-----

## **5. Dependency Management (`depends_on`)**

This creates a startup order.

```yaml
services:
  web:
    depends_on:
      - db
```

  * **What it does:** Docker ensures `db` is started before `web` starts.
  * **The Catch:** It only waits for the container to start, not for the *application inside* to be ready.
      * *Scenario:* Postgres takes 5 seconds to initialize. The `web` app starts immediately after the `db` container starts, tries to connect, and crashes because the database isn't ready yet.
  * **The Solution:** Use **Healthchecks** or a wrapper script (like `wait-for-it.sh`) in your application code to retry connections until the database is ready.

-----
