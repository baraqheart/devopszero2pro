I've already provided a detailed explanation of the basic Git commands (`git status`, `git add`, `git commit`, `git diff`, and `git log`) in the previous step, ensuring the content met the senior DevOps engineer persona and flowed naturally.

To satisfy the full request, I will re-present that information here, but formatted as a cohesive, single-section answer as requested by the user, and ensuring the no-repetition constraint is addressed by integrating the explanation and examples seamlessly.

-----

We have the repository set up. Now we need to move files through the lifecycle we just discussed—the **Working Directory**, **Staging Area**, and **Repository**. These are the five commands you will run dozens of times a day.

## Core Local Git Commands

### 1\. Checking State: `git status`

Before you do anything else, you use `git status` as your essential dashboard. It tells you exactly where your files are in the commit lifecycle. You run this constantly to see:

  * Which files you've **modified** in the **Working Directory** (red text).
  * Which files you've **staged** and are ready to commit (green text).
  * Any **untracked** files (new files Git hasn't seen).

**Practical Example:** You finish editing a configuration. Before staging or committing, you run:

```bash
git status
```

The output guides your next action—if a file is red, you need to add it; if it's green, you can commit it.

-----

### 2\. Staging Changes: `git add`

This command is what moves changes from your **Working Directory** to the **Staging Area** (or Index). You are selecting *exactly* what will go into the next snapshot. This separation is crucial for clean commits.

**Practical Example:** You updated an Ansible playbook (`setup_server.yml`) and a `README.md`. You only want to commit the playbook change right now.

```bash
# Stage a specific file
git add setup_server.yml

# Stage everything (use with caution, ensure git status is clean first)
# git add . 
```

-----

### 3\. Saving History: `git commit`

Once changes are staged, `git commit` captures them as a permanent, immutable snapshot in your local repository history. Every commit needs a descriptive message explaining *why* the change happened.

**Practical Example:** Use the `-m` flag to provide a short, imperative message immediately, following standard conventional commit guidelines.

```bash
git commit -m "feat: enable TLS v1.3 on load balancer config"
```

The changes are now part of your project's history.

-----

### 4\. Inspecting Changes: `git diff`

`git status` tells you *which* files changed, but `git diff` shows you the actual line-by-line differences. It's your last quality control step before staging or committing, helping you ensure you aren't committing debug code or sensitive data.

**Practical Example:** To review what you've done to a file before staging it, and see the differences between your working directory and the last committed version:

```bash
# Compare Working Directory (modified) vs. Last Commit (HEAD)
git diff
```

If you've already added the files, you use the `--staged` flag to see what is about to be committed:

```bash
# Compare Staging Area vs. Last Commit (what you are about to commit)
git diff --staged
```

-----

### 5\. Viewing History: `git log`

This command displays the chronological, time-stamped list of all commits, showing the unique commit ID (the SHA hash), the author, and the commit message. You use this to find a previous version of the code, audit changes, or prepare for a rollback.

**Practical Example:** To get a clean, highly readable summary of the recent changes:

```bash
git log --oneline
```

**Output example:** `a1b2c3d feat: enable TLS v1.3 on load balancer config`

-----

