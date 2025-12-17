We've been working locally until now. To collaborate, we need to sync our local Git history with a server like GitHub, GitLab, or Bitbucket. This is where **Remote Repositories** come in.

### Connecting to Remote Repos

A "remote" is just a URL that Git gives a nickname to. The industry standard nickname for the primary central repository is `origin`, but you could call it anything.

**How it works:**
You map a long, complex URL (like `https://github.com...`) to a short name (`origin`). When you push or pull, you just reference the short name.

**Practical Example:**
You created a local repo with `git init` and now want to upload it to a new GitHub repository you just created.

```bash
# Add the remote URL with the nickname 'origin'
git remote add origin https://github.com/mycompany/infra-scripts.git

# Verify it was added
git remote -v
```

### Fetching vs. Pulling Changes

This is the most common point of confusion. Both bring data down from the remote, but they impact your work differently.

**1. Fetching (`git fetch`)**

  * **What it is:** The "safe" download. It downloads all the new commits, branches, and tags from the server to your local `.git` folder (database), but it **does not touch your working files**.
  * **Use case:** You want to see what your teammates have been doing without risking a merge conflict in the middle of your own work.
    ```bash
    git fetch origin
    # Now you can inspect the remote changes safely
    git log origin/main
    ```

**2. Pulling (`git pull`)**

  * **What it is:** The "do it all" command. It is essentially `git fetch` followed immediately by `git merge`. It downloads changes and immediately tries to update your current files to match.
  * **Use case:** You are starting your day and want your local code to be perfectly in sync with the team.
    ```bash
    # Update your current branch with the latest from the server
    git pull origin main
    ```

### Pushing Changes

This sends your local committed snapshots up to the remote server so others can access them.

**Practical Example:**
You have committed a new Dockerfile locally.

```bash
# Push the 'main' branch to the 'origin' remote
git push origin main
```

*Note: Git will likely ask for credentials here unless you have SSH keys or a credential helper set up.*

### Tracking Branches (Upstream)

When you first push a new branch, Git doesn't automatically know that your local `feature/login` relates to the remote `feature/login`. You have to set an **upstream** link.

**How it works:**
Setting the upstream link tells Git: "When I type `git pull` with no arguments while on this branch, look at *that* specific remote branch."

**Practical Example:**
The first time you push a new branch, use the `-u` (set upstream) flag.

```bash
git push -u origin feature/login
```

After running this once, you can just type `git push` or `git pull` in the future, and Git knows exactly where to go.

### Remote Origin Management

Sometimes servers move, or you need to switch authentication methods (e.g., moving from HTTPS passwords to SSH keys for security). You don't delete the repo; you just update the remote configuration.

**Practical Example:**
You originally cloned via HTTPS, but now you want to use SSH keys to avoid typing passwords.

```bash
# 1. Check current remotes
git remote -v
# Output: origin https://github.com/user/repo.git (fetch)

# 2. Change the URL
git remote set-url origin git@github.com:user/repo.git

# 3. Verify the change
git remote -v
# Output: origin git@github.com:user/repo.git (fetch)
```

Would you like to move on to **Advanced Git Tools** like Stashing and Cherry-picking?