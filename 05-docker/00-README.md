
---

# **Docker**

## **1. Docker Fundamentals**

* What is Docker (Containers, Images, Engine)
* Docker architecture (Client, Daemon, Registries)
* Containers vs Virtual Machines

---

## **2. Installing & Configuring Docker**

* Docker installation (Linux, Windows, macOS)
* Docker service management (Start, Stop, Restart)
* Docker configuration files (/etc/docker/daemon.json)
* Enabling experimental features

---

## **3. Docker Images**

* What is an image 
* Pulling images (docker pull)
* Inspecting images (docker inspect, docker history)
* Cleaning up images (docker rmi, docker rm)

---

## **4. Docker Containers**

* Running containers (docker run with options: -d, -p, -v, -e)
* Stopping and restarting containers (stop, start, restart)
* Removing containers (rm, prune)
* Container logs (docker logs)
* Exec into containers (docker exec -it)
* Inspecting containers (docker inspect, stats)

---

## **5. Dockerfile & Image Building**

* Dockerfile structure (FROM, WORKDIR, COPY, RUN, CMD, ENTRYPOINT)
* Image builds (docker build -t)
* Build context and .dockerignore
* Multi-stage builds (smaller production images)
* Best practices (Layer caching, Minimal base images)

---

## **6. Docker Storage & Volumes**

* Docker storage drivers (overlay2, btrfs)
* Volumes (docker volume create, inspect)
* Bind mounts (host path mapping)
* Volume lifecycle & backup strategies
* Using volumes in Docker Compose

---

## **7. Docker Networking**

* Bridge network (default bridge behavior)
* Host network mode
* Macvlan network
* User-defined networks (docker network create)
* Container-to-container communication
* DNS resolution inside containers

---

## **8. Docker Compose**

* docker-compose.yml structure (services, networks, volumes)
* Environment variables (.env files)
* Multi-container orchestration (docker compose up/down)
* Managing logs 
* Dependency management (depends_on)

---

## **9. Docker Registries**

* Docker Hub 
* Amazon ECR 
* Registry authentication 
* Manually pushing to dockerhub

---

## **10. Docker Security**

* Docker user permissions (rootless mode, user namespaces)
* Image scanning 
* Secrets management (Docker secrets)
* Using trusted base images

---

## **11. Docker in CI/CD**

* Building images in CI 
* Pushing images to registries
* Automated tests inside containers
* Version tagging strategy 
* Deploying Docker containers to staging/production environments

---

## **15. Hands-On Practice Blueprint**

* Build a basic Dockerfile
* Containerize a simple web application
* Create and use volumes in real-world scenarios
* Build multi-stage Docker images
* Configure a docker-compose.yml for a full stack app
* Push image to Docker Hub or ECR
* Scan and harden Docker images
* Debug a broken container using exec and logs
* Implement health checks for production images

---
