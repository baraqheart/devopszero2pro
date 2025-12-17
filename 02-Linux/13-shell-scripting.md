Here is the breakdown of Shell Scripting. This is where you move from "Linux user" to "Linux administrator." Scripting is simply saving the commands you would type manually into a file so you can run them repeatedly and reliably.

-----

### **Writing Shell Scripts**

A shell script is just a text file containing a list of commands. However, the operating system needs to know *how* to execute it.

  * **The Shebang (`#!`)**: This **must** be the very first line of the file. It tells the kernel which interpreter to use.
      * `#!/bin/bash`: The standard for most scripts.
      * `#!/bin/sh`: Uses the strictly POSIX-compliant shell (often lighter, but fewer features).
      * `#!/usr/bin/env python3`: A portable way to write Python scripts that behave like shell scripts.
  * **Execution**: You cannot run a script until you give it permission.
      * *Command:* `chmod +x my_script.sh`
      * *Run it:* `./my_script.sh`

### **Variables**

Variables store data for later use. In Bash, the syntax is strict.

  * **Assignment**: `DB_HOST="192.168.1.50"`
      * **Critical Rule:** **No spaces** around the `=` sign. `DB_HOST = ...` will fail.
  * **Access**: Use the dollar sign `$`. `echo $DB_HOST`.
  * **Quoting**:
      * **Double Quotes (`""`)**: Allow variable expansion. `echo "Host is $DB_HOST"` prints "Host is 192.168.1.50".
      * **Single Quotes (`''`)**: Literal string. `echo 'Host is $DB_HOST'` prints "Host is $DB\_HOST". Use these for passwords or secrets to avoid accidental formatting.

### **Conditionals (Decision Making)**

You need scripts to react to the environment (e.g., "Only restart the server IF it is down").

  * **Syntax**:
    ```bash
    if [ condition ]; then
        # do something
    elif [ other_condition ]; then
        # do something else
    else
        # default action
    fi
    ```
  * **Common Tests**:
      * `[ -f "/etc/passwd" ]`: True if the **f**ile exists.
      * `[ -d "/var/log" ]`: True if it is a **d**irectory.
      * `[ -z "$VAR" ]`: True if the variable is empty (**z**ero length).
      * `[ "$A" == "$B" ]`: String comparison.

> **Pro Tip:** Prefer double brackets `[[ ... ]]` over single brackets `[ ... ]` in modern Bash. They handle spaces in filenames and logic errors much more gracefully.

### **Loops**

Loops allow you to apply one action to many items (servers, files, users).

  * **`for` loop**: Iterate over a list.
      * *Example:* Backing up multiple directories.
        ```bash
        for dir in /etc /var/www /home; do
            tar -czf "backup_$(basename $dir).tar.gz" $dir
        done
        ```
  * **`while` loop**: Keep running as long as a condition is true.
      * *Example:* Waiting for a database to come online.
        ```bash
        while ! nc -z db.local 5432; do
            echo "Waiting for DB..."
            sleep 1
        done
        ```

### **Functions**

Functions help you organize code and avoid repeating yourself (DRY principle). They must be declared *before* you call them.

  * **Declaration**:
    ```bash
    check_status() {
        local service_name=$1  # $1 is the first argument passed to the function
        systemctl is-active $service_name
    }
    ```
  * **Calling**: You call them just like a command, without parentheses.
    ```bash
    check_status nginx
    check_status docker
    ```

### **Script Debugging**

Debugging a silent script is a nightmare. Use these tools to see what is happening.

  * **`set -x` (Print commands)**: This prints every command to the terminal *before* executing it. It is incredibly useful for seeing how variables expand.
      * *Usage:* Add `set -x` at the top of your script while developing, or run the script with `bash -x ./script.sh`.
  * **`set -e` (Exit on Error)**: By default, bash continues even if a command fails. `set -e` forces the script to stop immediately if *any* command returns an error (non-zero exit code). This is critical for CI/CD pipelines to prevent "cascading failures."

**The "Safe Mode" Boilerplate:**
Most senior engineers start every script with this:

```bash
#!/bin/bash
set -euo pipefail
```

1.  **`-e`**: Exit on error.
2.  **`-u`**: Exit if you try to use an undefined variable (prevents `rm -rf /$UNSET_VAR`).
3.  **`-o pipefail`**: If a command in a pipe fails (e.g., `fail | grep foo`), the whole pipeline fails.

This concludes the standard DevOps technical roadmap topics.

**Would you like me to:**

1.  Create a comprehensive **summary/cheat sheet** of all the commands we've discussed?
2.  Generate a **practical final exam** scenario where you have to debug a broken server using these concepts?
3.  Dive into a new domain like **Git/Version Control** or **Docker/Containers**?