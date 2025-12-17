Here is a breakdown of how we handle text streams. In Linux, "everything is a file," which means almost everything is a stream of text data. Mastering these tools allows you to manipulate data on the fly without writing heavy Python or Go scripts.

-----

### **Redirection Operators (`>`, `>>`, `<`)**

Redirection is about controlling where output goes (Standard Output/stdout) and where input comes from (Standard Input/stdin).

  * **`>` (Overwrite)** redirects the output of a command into a file, replacing its current contents completely.
      * *Example:* Creating a quick status file or zeroing out a log.
        ```bash
        echo "Maintenance Mode" > /var/www/html/status.txt
        ```
  * **`>>` (Append)** adds output to the end of a file without deleting what is already there. This is safer and used frequently for logging.
      * *Example:* Adding a new environment variable to your shell configuration.
        ```bash
        echo "export JAVA_HOME=/usr/lib/jvm/java-11" >> ~/.bashrc
        ```
  * **`<` (Input Redirection)** feeds the contents of a file into a command's stdin.
      * *Example:* Importing a database dump. Instead of opening the client and pasting text, you feed the file directly.
        ```bash
        mysql -u root -p my_database < dump.sql
        ```

### **Piping (`|`)**

The pipe is the glue of the Linux philosophy: "Write programs that do one thing and do it well. Write programs to work together."

The pipe `|` takes the **stdout** (output) of the command on the left and pushes it as **stdin** (input) to the command on the right.

  * *Example:* Checking if a specific process is running. `ps aux` lists everything; `grep` filters it.
    ```bash
    ps aux | grep docker
    ```

### **Combining Commands (`tee`, `xargs`)**

Sometimes simple piping isn't enough. You might need to split streams or convert streams into arguments.

  * **`tee`** allows you to read from standard input and write to **both** standard output (your screen) and one or more files simultaneously. It’s incredibly useful for logging build scripts where you want to see the progress *and* save the logs for later.

      * *Example:* Running a script, watching it happen, and saving the log.
        ```bash
        ./deploy_script.sh | tee /var/log/deploy.log
        ```

  * **`xargs`** solves a specific problem: some commands (like `rm`, `mkdir`, or `docker rm`) do not accept input via standard input (stdin); they only accept arguments. `xargs` takes stdin and converts it into an argument list for the next command.

      * *Example:* You want to find and delete all `.tmp` files. `rm` won't accept the list directly from `find`.
        ```bash
        find /tmp -name "*.tmp" | xargs rm
        ```

### **Text Processing Tools**

These are your "Swiss Army Knives." You will use these to parse logs, check system health, and massage configuration files.

  * **`cut`** slices lines of text based on a delimiter. It’s great for CSVs or simple logs.

      * *Example:* Extracting usernames (column 1) from the `/etc/passwd` file (delimited by `:`).
        ```bash
        cut -d: -f1 /etc/passwd
        ```

  * **`tr` (Translate)** is used for character-level replacement or deletion. It's often used to sanitize input.

      * *Example:* Converting a file to all uppercase or deleting newlines.
        ```bash
        cat names.txt | tr 'a-z' 'A-Z'
        ```

  * **`sort` and `uniq`** are almost always used together. `sort` orders the data, and `uniq` filters out or counts duplicates (note: `uniq` usually requires sorted input).

      * *Example:* finding the top 5 IPs hitting your web server.
        ```bash
        # 1. Get IP field | 2. Sort them | 3. Count unique occurrences | 4. Sort by count (reverse) | 5. Top 5
        cat access.log | cut -d' ' -f1 | sort | uniq -c | sort -nr | head -5
        ```

  * **`sed` (Stream Editor)** is powerful for finding and replacing text programmatically.

      * *Example:* You need to change a configuration parameter in a file without opening it.
        ```bash
        # 's' stands for substitute. Changing 'debug=true' to 'debug=false'
        sed -i 's/debug=true/debug=false/g' config.app
        ```

  * **`awk`** is a full text-processing language. If the logic gets too complex for `cut` or `sed`, use `awk`. It processes data by columns (fields) very naturally.

      * *Example:* Checking disk usage. If you only want to see the percentage full (usually the 5th column in `df -h`) for the root partition:
        ```bash
        df -h | awk '$6 == "/" {print $5}'
        ```

Would you like to try combining `awk` and `sort` to analyze a mock server log entry?