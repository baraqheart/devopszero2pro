Here is the breakdown of how to monitor and manage what is actually running on your servers.

---

### **Process Management**

Managing processes is about visibility: knowing what is running, who started it, and how much CPU/RAM it's eating.

* **`ps` (Process Status)** gives you a static snapshot of current processes. It doesn't update; it just prints the state at that moment.
    * *Example:* The standard "show me everything" command is `ps aux`.
        * `a` = all users
        * `u` = display the user/owner
        * `x` = also show processes not attached to a terminal (daemons).
* **`top`** is the classic real-time task manager. It updates every few seconds. It’s installed on virtually every Linux system, so you must know how to read it. It shows system load average, CPU usage, and memory usage.
* **`htop`** is the modern, colorful, interactive cousin of `top`. It allows you to scroll vertically and horizontally and supports mouse clicks. If you have the choice, install and use `htop` for easier debugging.
* **`pgrep`** searches for process IDs (PIDs) by name.
    * *Example:* If you need the PID of Nginx to use in a script: `pgrep nginx`.

### **Killing and Controlling Processes**

Sometimes a service hangs, or a script goes rogue. You need to know how to stop them safely.

* **`kill`** sends a specific signal to a Process ID (PID).
    * *The Gentle Stop (`kill -15` or SIGTERM):* This asks the process to stop nicely (finish writing to DB, close files). It is the default.
    * *The Hard Stop (`kill -9` or SIGKILL):* This is the nuclear option. The kernel rips the process out of memory immediately. Use this only if the process is stuck.
    * *Example:* `kill 1234` (sends SIGTERM to PID 1234).
* **`pkill` / `killall`** allows you to kill by *name* rather than ID.
    * *Example:* `pkill -9 python` will force-kill *every* Python process owned by you. Be very careful with this.
* **`nice`** and **`renice`** control process priority (niceness). The scale goes from -20 (highest priority) to 19 (lowest priority).
    * *Example:* You are running a heavy backup script but don't want it to slow down the web server. Run it with low priority: `nice -n 19 ./backup.sh`.

### **System Resource Monitoring**



When a server is "slow," these are the tools you use to find the bottleneck (CPU, RAM, or Disk I/O).

* **`free`** shows memory status. Always use `free -h` for human-readable numbers (GB/MB).
    * *Key Metric:* Look at "Available," not just "Free." Linux caches frequently accessed files in RAM to speed things up (buffers/cache). "Available" is the true amount of RAM left for new applications.
* **`df` (Disk Free)** shows disk space usage.
    * *Example:* `df -h`. If your root partition (`/`) is 100% full, services will crash because they can't write logs or temp files.
* **`du` (Disk Usage)** shows how big a specific directory is.
    * *Example:* You found the disk is full using `df`. Now use `du -sh /var/log/*` to find which specific folder is hogging the space.
* **`vmstat`** gives a high-level view of system performance (memory, swap, cpu). It's great for spotting "thrashing" (when the server runs out of RAM and swaps heavily to disk).
* **`iostat`** focuses specifically on storage Input/Output. If your CPU is low but the server feels slow, checking `iostat` usually reveals that the disk is saturated (waiting for read/write operations).

### **Background Jobs**

Sometimes you run a long script and realize you need your terminal back, or your SSH session might disconnect.

* **`&`** puts a command in the background immediately.
    * *Example:* `python long_script.py &`. It runs, and you get your prompt back.
* **`jobs`** lists the jobs currently running in the background of your current shell session.
* **`bg`** and **`fg`**:
    * If you started a command normally and it's taking too long, hit `Ctrl+Z` to "pause" it.
    * Type `bg` to resume it in the background.
    * Type `fg` to bring a background job back to the foreground (so you can `Ctrl+C` it or see the output).

**Pro Tip:** If you are running a critical task (like a database migration) over SSH, do **not** just rely on background jobs. If your internet disconnects, the job dies. Use a terminal multiplexer like `tmux` or `screen` to keep the session alive even if you disconnect.

Would you like to look at the next set of topics, perhaps covering Networking or User Management?