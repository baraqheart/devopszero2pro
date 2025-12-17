

## 🐧 Linux Fundamentals



### **Linux Architecture Overview: The Core Components**

The Linux operating system is structured in layers, each with a specific function. Understanding this **method of delivery**—how system functionality is delivered to the user—is key to effective administration.

  * **1. Kernel:** This is the **core** component. It is a program that manages the system's hardware resources (CPU, memory, disk I/O, networking) and provides an interface for software (processes) to interact with them. It essentially acts as the **delivery mechanism** for resource access.

    The kernel is responsible for process management, memory management, device driver control, and system calls.

    You rarely interact directly with the kernel, but you can check its version using the `uname` command.

        ```bash
        uname -a
        ```

      * **`uname`**: Prints system information.
      * **`-a`**: (All) Prints all available information: kernel name, network node hostname, kernel release, kernel version, machine hardware name, and operating system.

  * **2. User Space:** This is where all user programs and applications run. These programs access resources **delivered** by the Kernel through system calls.

    It’s the non-privileged area where things like your web browser, text editor, and the shell operate. It relies on the kernel for core functions.

    Any application or utility you run, like the `ls` command, executes in User Space.

        ```bash
        ls -l /etc
        ```

      * **`ls`**: Lists directory contents.
          * **`-l`**: (Long format) Delivers detailed information (permissions, ownership, size, date) about the files in the directory.
          * **`/etc`**: The directory being listed (where system configuration files reside).

  * **3. Shell:** This is the command-line interpreter that acts as the primary **delivery mechanism** for user input to the operating system. It translates commands into system calls that the Kernel can execute.

    It's the environment where you type commands. The shell is itself a program running in User Space.

      * *Example (Command):* The `echo` command is a simple shell built-in command.

        ```bash
        echo "The current shell is $SHELL"
        ```

          * **`echo`**: Prints text to the terminal.
          * **`$SHELL`**: An environment variable whose value is delivered by the system, indicating the path to the current shell interpreter (e.g., `/bin/bash`).

  * **4. Filesystem:** This is the structure and **method** the OS uses to control how data is stored and retrieved. Everything in Linux is treated as a file, and it defines how data is **delivered** to applications in an organized way.

      It dictates the hierarchy (like the root directory `/`, `/home`, `/etc`, etc.) and the underlying structure (like ext4, XFS).

      * *Example (Command):* Use the `df` command to display file system disk space usage.

        ```bash
        df -hT
        ```

          * **`df`**: Reports file system disk space usage.
          * **`-h`**: (Human-readable) Delivers sizes in powers of 1024 (e.g., K, M, G).
          * **`-T`**: (Type) Displays the file system type (e.g., ext4, xfs).

-----

### **Distributions and Package Managers**

A Linux **distribution** is a full operating system **delivery** package, including the Linux kernel, a collection of GNU utilities and applications, and a 
**package management** system. 

Package managers are the primary **method** for installing, updating, configuring, and removing software.

| Distribution Family | Package Manager | **Delivery Method** Command | Example Distribution |
| :--- | :--- | :--- | :--- |
| **Debian/Ubuntu** | **APT** (Advanced Package Tool) | `apt install <package_name>` | Ubuntu, Debian, Mint |
| **Red Hat/CentOS/Fedora** | **YUM** / **DNF** (Dandified YUM) | `dnf install <package_name>` | Fedora, CentOS Stream, RHEL |
| **SUSE/openSUSE** | **Zypper** | `zypper install <package_name>` | openSUSE, SLES |

  
  Package managers work by connecting to repositories (centralized locations) to retrieve software packages and automatically handle dependencies (other software the package needs to run).

  * *Example (Command - Debian/Ubuntu):* To install the popular `vim` text editor.

    ```bash
    sudo apt update && sudo apt install vim -y
    ```

      * **`sudo`**: Executes the following command with elevated privileges (needed for system-wide changes).
      * **`apt update`**: Fetches the list of available packages and their versions from the configured repositories (updates the local package *cache*).
      * **`&&`**: A command separator; executes the next command only if the previous one was successful.
      * **`apt install vim`**: **Delivers** the `vim` package to the system, resolving and installing any necessary dependencies.
      * **`-y`**: (Yes) Assumes 'yes' to prompts, non-interactively.

-----

### **Linux Boot Process**

The boot process is the sequence of steps that **delivers** the fully operational operating system from the moment the machine powers on.

1.  **BIOS/UEFI (Firmware):** The firmware loads, performs a Power-On Self-Test (POST), and finds the bootable device. This is the **initial delivery** step.
2.  **MBR/GPT and Bootloader (GRUB):** The firmware loads the bootloader (commonly **GRUB** - Grand Unified Bootloader) from the boot device. GRUB's job is to present a menu and load the Linux Kernel and the initial RAM disk (initramfs).
3.  **Kernel Loading and Initial System:** The kernel is loaded and takes control. It executes the `/sbin/init` program, which is the parent of all processes.
4.  **Init System (Systemd/SysVinit):** The **Init system** (e.g., **systemd** on most modern distributions) is now in charge. It manages the boot process to reach the desired *target* (e.g., multi-user, graphical). This is the **final delivery** of a functional user environment.

<!-- end list -->

  * *Example (Command - Systemd):* To check the status of the boot-up **delivery** system.

    ```bash
    systemctl status
    ```

      * **`systemctl`**: The main utility for controlling the `systemd` init system and service manager.
      * **`status`**: Shows the overall state of the system and currently running services.

  * *Example (Command - GRUB):* Use this to see the currently selected kernel boot parameters.

    ```bash
    cat /proc/cmdline
    ```

      * **`cat`**: Concatenates file contents to standard output.
      * **`/proc/cmdline`**: A pseudo-file in the `/proc` virtual filesystem that holds the command line arguments **delivered** to the kernel by the bootloader (GRUB) during startup.

-----

### **Shell Environments**

A shell is the command interpreter that is the direct **method of delivery** for interacting with the system.

  * **Bash (Bourne Again SHell):** The most common and default shell on nearly all Linux distributions. Highly compatible and feature-rich.

  * **Zsh (Z Shell):** An extended version of Bash that offers numerous improvements, especially for interactive use (better tab completion, themes, plugin support).

  * **Sh (Bourne Shell):** The original shell (often symlinked to Bash in modern systems), used primarily for basic scripting due to its simplicity and ubiquity.

  * *Concept:* While they all deliver commands to the kernel, they differ in syntax, features, and configurability. The choice of shell affects the efficiency of a user's interaction.

  * *Example (Command - Switching Shells):* To change your login shell to Zsh (or any other installed shell).

    ```bash
    chsh -s /bin/zsh
    ```

      * **`chsh`**: (Change shell) Utility to change a user's login shell.
      * **`-s`**: (Shell) Specifies the path to the new shell interpreter being **delivered** as the default.
      * **`/bin/zsh`**: The absolute path to the Zsh executable. (You must log out and log back in for this change to take effect).

  * *Example (Command - Checking Current Shell):*

    ```bash
    echo $0
    ```

      * **`echo $0`**: This specifically asks the shell to output the name of the program currently being executed, which in this context is the shell itself (e.g., `bash` or `-bash`).

-----
