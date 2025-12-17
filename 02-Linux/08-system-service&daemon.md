Here is the breakdown of how Linux manages background applications. In the server world, we don't click icons to open apps; we manage "services" (or daemons) that start automatically and stay running.

-----

### **Init Systems (systemd vs. SysVinit)**

The "Init" system is the very first process started by the kernel (PID 1). It is responsible for initializing the system and starting all other services.

  * **`systemd`**: This is the modern standard used by almost every major distro (Ubuntu, CentOS, RHEL, Debian). It is complex but powerful. It starts services in parallel (faster boot times) and handles dependencies intelligently (e.g., "Don't start the Web Server until the Network is up").
  * **SysVinit (System V)**: The "Old School" method. It used simple shell scripts in `/etc/init.d/` that ran one by one in a specific order. You will still see this on legacy systems, but for modern DevOps, you are living in a `systemd` world.

### **Managing Services (`systemctl`)**

`systemctl` is the command you will use 90% of the time to interact with `systemd`.

  * **`systemctl status <service>`**: Always run this first. It tells you if a service is active, failed, or dead. It also prints the last few lines of logs, which often contains the error message preventing startup.
      * *Example:* `systemctl status nginx`
  * **`systemctl start <service>`**: Boots up a service immediately.
  * **`systemctl stop <service>`**: Halts the service immediately.
  * **`systemctl restart <service>`**: Stops and then starts the service. This kills the process ID (PID) and starts a new one.
  * **`systemctl reload <service>`**: This is **preferred** for configuration changes. It sends a signal to the process to re-read its config file *without* killing the connection.
      * *Real World:* If you edit `nginx.conf` and run `restart`, you drop all current users. If you run `reload`, users stay connected while the server updates the settings.

### **Enabling Services on Boot**

Starting a service and enabling it are two different actions in Linux.

  * **`systemctl enable <service>`**: This creates a symbolic link that tells the system: "When you reboot next time, start this automatically."
      * *Example:* You install Docker. You must run `systemctl enable docker` so it survives a server restart.
  * **`systemctl disable <service>`**: Removes the autostart link. The service won't start on the next boot, though it might still be running right now.
  * **`systemctl is-enabled <service>`**: A quick check to see if a service is set to auto-start. Useful for auditing servers.

### **Unit Files**

Unit files are the configuration files that tell `systemd` *how* to run your application. They typically live in `/etc/systemd/system/`.

If you write a custom application (like a Python API) and want it to run as a service, you need to write a `.service` file.

**Anatomy of a Service Unit (`myapp.service`):**

```ini
[Unit]
Description=My Python API
After=network.target  # Dependency: Wait for network before starting

[Service]
User=app_user         # Security: Run as a specific user, NOT root
ExecStart=/usr/bin/python3 /opt/myapp/main.py
Restart=always        # Resilience: If it crashes, restart it automatically
RestartSec=5          # Wait 5 seconds before restarting

[Install]
WantedBy=multi-user.target # Defines the "runlevel" (standard multi-user mode)
```

  * **Service Units (`.service`)**: The standard application definition (as seen above).
  * **Timer Units (`.timer`)**: These replace `cron` jobs. They allow you to schedule tasks with more precision and better logging than standard cron.
  * **Target Units (`.target`)**: These are groups of units. `multi-user.target` is roughly equivalent to the old "Runlevel 3" (Text mode with networking).

**Pro Tip:** After you edit or create a unit file, you **must** run `systemctl daemon-reload`. This tells systemd to scan the disk and pick up your changes. If you forget this, it will keep running the old configuration.

Would you like to move on to **SSH & Remote Access** or **Package Management**?