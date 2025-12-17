Getting Git set up correctly is the first step to avoiding "it works on my machine" issues. Here is how we install it and configure the essential settings you need before writing code.

### 1\. Installation

We need the Git binary installed on your operating system so you can run `git` commands in your terminal.

**Linux (Debian/Ubuntu)**
Standard for most CI/CD runners and dev environments.

```bash
sudo apt update
sudo apt install git
```

**Linux (RHEL/CentOS/Fedora)**
Common in enterprise server environments.

```bash
sudo dnf install git
```

**macOS**
If you have Homebrew (standard for Mac devs), use it. It keeps Git more up-to-date than the default Apple version.

```bash
brew install git
```

**Windows**
Download the installer from [git-scm.com](https://git-scm.com/).

  * **Pro Tip:** During installation, choose "Git Bash" as your terminal emulator. It gives you a Linux-like command line on Windows, which makes running standard DevOps scripts much easier.

-----

### 2\. Git Configuration Basics

Once installed, Git needs to know *who* you are. We use the `git config` command to set persistent settings. These settings control everything from your identity to line-ending behavior.

**User Identity (The "Must-Do" Step)**
Every commit you make is stamped with a name and email. If you don't set this, your commits will look anonymous or use your system hostname, which looks unprofessional in a team history.

```bash
# Set your name (appears in log history)
git config --global user.name "Jane Doe"

# Set your email (linked to GitHub/GitLab profile)
git config --global user.email "jane@example.com"
```

-----

### 3\. Global vs. Local Configuration

Git settings operate in a hierarchy. Understanding this is crucial when you work on both personal and professional projects on the same machine.

  * **Global (`--global`):** Settings apply to **all** repositories on your system for your user. Stored in `~/.gitconfig`.
  * **Local (`--local`):** Settings apply **only** to the specific repository you are currently in. Stored in `.git/config`.

**The Golden Rule:** Local overrides Global.

**Practical Example: The "Work vs. Personal" Setup**
Imagine you use your personal laptop for open source (personal email) and company work (work email).

1.  **Set Global Default (Personal):**
    First, set your global config to your personal email so you don't accidentally commit to open source using your corporate ID.

    ```bash
    git config --global user.email "me@personal.com"
    ```

2.  **Override for Work Project (Local):**
    When you clone your company's repo, go into that directory and set a *local* config. This ensures commits in *this specific folder* use your work email.

    ```bash
    cd company-backend-api
    git config --local user.email "jane@company.com"
    ```

Now, if you run `git config user.email` inside `company-backend-api`, it returns `jane@company.com`. Anywhere else, it returns `me@personal.com`.

**Verification**
To see all your active settings and where they come from:

```bash
git config --list --show-origin
```