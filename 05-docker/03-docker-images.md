Here is a guide to **Docker Images**, the fundamental building blocks of the container ecosystem.

-----

## **1. What is an Image?**

A Docker image is a **read-only template** that contains everything needed to run an application: the code, runtime, libraries, environment variables, and configuration files.

Think of it like a **Class** in Object-Oriented Programming, while a Container is an **Object** (instance) of that class. You can spawn unlimited containers from a single image.

### **The Layered Architecture**

Images are not monolithic files; they are built from a series of layers.

  * Each instruction in a `Dockerfile` (like `RUN`, `COPY`, `ADD`) creates a new layer.
  * Layers are cached. If you change only the last line of your code, Docker only needs to rebuild that specific top layer, not the entire OS.
  * This makes images lightweight and fast to transfer.

-----

## **2. Pulling Images (`docker pull`)**

This command downloads an image from a registry (like Docker Hub) to your local machine.

  * **Basic Syntax:**

    ```bash
    docker pull <image_name>:<tag>
    ```

  * **The "Tag" concept:**
    The tag usually represents the version. If you omit the tag, Docker assumes you mean `:latest`.

      * `docker pull nginx`: Pulls the latest stable version of Nginx.
      * `docker pull nginx:1.23.1`: Pulls a specific, immutable version (Recommended for production to ensure consistency).
      * `docker pull python:3.9-alpine`: Pulls a minimal version of Python running on Alpine Linux (much smaller size).

-----

## **3. Inspecting Images**

Once you have images locally, you need tools to understand what is inside them.

### **List Images**

See what you have downloaded:

```bash
docker images
```

### **`docker inspect` (Deep Dive)**

This returns a JSON object containing low-level details about the image (Metadata).

```bash
docker inspect nginx
```

**What to look for:**

  * **Env:** Default environment variables set in the image.
  * **Cmd / Entrypoint:** The command that runs automatically when the container starts.
  * **Layers:** The specific SHA hashes of the filesystem layers.

### **`docker history` (Audit Trail)**

This shows the timeline of how the image was built. It lists the commands (layers) used to create the image, often revealing the original `Dockerfile` instructions.

```bash
docker history nginx
```

  * **Use case:** Debugging why an image is so large. You might see a layer where `500MB` was added unnecessarily.

-----

## **4. Cleaning Up Images**

Images take up disk space. Managing them requires knowing the difference between removing a **container** and removing an **image**.

### **Prerequisite: `docker rm`**

You cannot remove an image if a container (even a stopped one) is currently based on it. You must remove the container first.

```bash
docker stop my-container
docker rm my-container
```

### **Removing the Image: `docker rmi`**

Once no containers use the image, delete it:

```bash
# Remove by Name
docker rmi nginx

# Remove by Image ID (useful if tags are messy)
docker rmi 7f5ac123
```

### **Mass Cleanup: `docker image prune`**

This is a housekeeping command.

```bash
docker image prune
```

  * Removes **dangling images** (images that have no name and are not used by any container, usually left over from old builds).
  * **To remove ALL unused images (not just dangling ones):** `docker image prune -a` (Use with caution\!).

-----
