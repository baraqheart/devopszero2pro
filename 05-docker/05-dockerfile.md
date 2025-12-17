

-----

## **1. Dockerfile Structure**

A `Dockerfile` is a text document containing all the commands a user could call on the command line to assemble an image or your own custom image.

Here are the essential instructions:

| Instruction | Purpose | Example |
| :--- | :--- | :--- |
| **`FROM`** | **The Base:** Defines the starting image (OS or runtime). Must be the first line. | `FROM python:3.9-slim` |
| **`WORKDIR`** | **The Directory:** Sets the working directory inside the container. Future commands happen here. | `WORKDIR /app` |
| **`COPY`** | **The Transfer:** Copies files from your local machine (host) to the container image. | `COPY . .` (Copy current folder to workdir) |
| **`RUN`** | **The Build:** Executes commands *during the build process*. Used to install packages. | `RUN pip install -r requirements.txt` |
| **`CMD`** | **The Default:** The command that runs when the *container starts*. Can be overridden by the user. | `CMD ["python", "app.py"]` |
| **`ENTRYPOINT`**| **The Executable:** Configures the container to run as an executable. Harder to override than CMD. | `ENTRYPOINT ["python", "main.py"]` |

### **Example: Simple Python App**

```dockerfile
# Start with a lightweight Python image
FROM python:3.9-slim

# Set the working directory inside the container
WORKDIR /app

# Copy dependency file first (for caching optimization)
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application code
COPY . .

# Command to run the app
CMD ["python", "app.py"]
```

-----

## **2. Image Builds (`docker build`)**

Once you have a Dockerfile, you need to "build" it into an image.

  * **Basic Command:**
    ```bash
    docker build -t my-app:v1 .
    ```
      * **`-t my-app:v1`**: Tags the image with a name (`my-app`) and version (`v1`).
      * **`.`**: The **Build Context**. This tells Docker, "Look for the Dockerfile and source files in the *current directory*."

-----

## **3. Build Context & `.dockerignore`**

When you run `docker build .`, the Docker client sends **everything** in the current directory to the Docker daemon.

  * **The Problem:** If you have a 2GB `.git` folder or a huge `node_modules` folder locally, Docker sends all that data to the daemon before the build even starts. This is slow.
  * **The Solution: `.dockerignore`**: This file works exactly like `.gitignore`. It lists files to exclude from the build context.

**Example `.dockerignore`:**

```text
.git
node_modules
*.log
Dockerfile
```

-----

## **4. Multi-Stage Builds**

This is an advanced technique to create tiny production images.

  * **Concept:** You use one image to *compile/build* your app (which needs heavy tools like Maven, GCC, or Go), and a second, separate image to *run* the app (which only needs the binary).
  * **Benefit:** You discard the heavy build tools in the final image.

**Example (Go Application):**

```dockerfile
# Stage 1: Build the binary
FROM golang:1.19 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp main.go

# Stage 2: Create the runtime image
FROM alpine:latest
WORKDIR /root/
# Copy ONLY the binary from the previous stage
COPY --from=builder /app/myapp .
CMD ["./myapp"]
```

*Result: The final image is \~10MB (Alpine + Binary), instead of \~800MB (Golang image).*

-----

## **5. Best Practices**

### **A. Layer Caching (The Order Matters)**

Docker caches layers. If a layer hasn't changed, Docker reuses it.

  * **Bad:** Copying source code *before* installing dependencies. If you change one line of code, Docker invalidates the cache and re-installs all dependencies.
  * **Good:** Copy `package.json` (or `requirements.txt`), run the install, *then* copy the source code.

### **B. Minimal Base Images**

Avoid generic OS images like `ubuntu:latest` (approx. 70MB+ and full of vulnerabilities).

  * **Use:** `alpine` (approx. 5MB) or `slim` variants (e.g., `python:3.9-slim`).
  * **Why:** Smaller download size, faster boot, and smaller attack surface for hackers.

### **C. Chaining RUN Commands**

Each `RUN` instruction creates a new layer.

  * **Inefficient:**
    ```dockerfile
    RUN apt-get update
    RUN apt-get install -y git
    ```
  * **Efficient:** (Combines into one layer)
    ```dockerfile
    RUN apt-get update && apt-get install -y git
    ```

-----
