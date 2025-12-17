Here is a guide to installing and configuring **Docker**.

-----

## **1. Docker Engine Installation**

The recommended method for installing Docker is using the official repository provided by Docker, as it ensures you get the latest stable version here [docker installation guide](https://docs.docker.com/engine/install/ubuntu/)

### **A. Linux (e.g., Ubuntu/Debian)** 🐧

1.  **Uninstall old versions:**
    ```bash
    sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc podman-docker containerd runc | cut -f1)
    ```
2.  **Set up the repository:** Install necessary packages, add Docker's official GPG key, and set up the stable repository.


    ```bash
    # Add Docker's official GPG key:
    sudo apt update
    sudo apt install ca-certificates curl
    sudo install -m 0755 -d /etc/apt/keyrings
    sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
    sudo chmod a+r /etc/apt/keyrings/docker.asc

    # Add the repository to Apt sources:
    
    sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
    Types: deb
    URIs: https://download.docker.com/linux/ubuntu
    Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
    Components: stable
    Signed-By: /etc/apt/keyrings/docker.asc
    EOF

    sudo apt update
    ```

3.  **Install the Docker Engine:**


    ```bash

    sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```

4.  **Post-installation (Non-root access):** To run Docker commands without `sudo`, add your user to the `docker` group (requires log out/in):
    
    ```bash
    sudo usermod -aG docker $USER
    ```

### **B. Windows and macOS** 💻

On these operating systems, you install **Docker Desktop**. Docker Desktop includes:

  * The Docker Engine and CLI.

  


  **How to Install:** 

  Download the installer directly from the official Docker website and follow the installation wizard.

-----

## **2. Docker Service Management**

Docker runs as a background service (daemon). On modern Linux systems, this service is managed by **systemd**.

| Action | Linux Command (systemd) | Windows/macOS Command (Docker Desktop) |
| :--- | :--- | :--- |
| **Start** | `sudo systemctl start docker` | Start the Docker Desktop application. |
| **Stop** | `sudo systemctl stop docker` | Right-click the Docker tray icon and select "Quit" or "Stop." |
| **Restart** | `sudo systemctl restart docker` | Restart the service, often necessary after configuration changes. |
| **Check Status** | `sudo systemctl status docker` | Check the Docker Desktop dashboard/tray icon for a green status indicator. |

-----
