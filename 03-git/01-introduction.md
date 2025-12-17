Git is the absolute standard for version control in modern DevOps. At its core, Git is a **distributed version control system (VCS)** designed to track changes in source code during software development.

Unlike older centralized systems where you had to lock files to edit them, Git is distributed. This means every developer has a full copy of the codebase and its entire history on their machine. We use it to coordinate work among programmers, but in DevOps, it’s also crucial for "Infrastructure as Code." We track our Terraform configs, Kubernetes manifests, and Ansible playbooks exactly the same way developers track application code. This gives us an audit trail: we know exactly who changed a server configuration, when they did it, and why.

### Version Control Basics & Snapshots
When you save a file in a standard editor, you overwrite the previous version. Git works differently by taking **snapshots** of your entire project at specific points in time. We call these snapshots **commits**.

A commit doesn't just save the file; it saves the *difference* (or "diff") between the current state and the previous state, along with a unique ID (a SHA-1 hash) and a commit message explaining the change.

For example, if you are updating a Dockerfile, you might change the base image from `ubuntu:20.04` to `ubuntu:22.04`.
* **Without Git:** You just change the text. If it breaks, you have to remember what it was before.
* **With Git:** You make the change and commit it with a message like `chore: upgrade base image to ubuntu:22.04`. If the build fails later, you can instantly revert to the specific commit hash before that change.



### Local vs. Remote Repositories
Because Git is distributed, we distinguish between **Local** and **Remote** repositories.

* **Local Repository:** This resides on your actual machine (your laptop or a build server). It contains your working files and the hidden `.git` folder that tracks your history. You can commit changes, create branches, and view history here without any internet connection.
* **Remote Repository:** This is the version hosted on a server, commonly using platforms like GitHub, GitLab, or Bitbucket. It acts as the "source of truth."

In a typical workflow, you do all your work locally. You might spend all day writing a Python script to automate backups, committing your progress locally as you go. Once the script is working, you **push** those commits to the Remote repository so your team can see them or so a CI/CD pipeline can pick them up. Conversely, if a colleague updates the codebase, you **pull** those changes from the Remote to your Local machine to stay up to date.



### Core Git Workflow Concepts
The Git workflow revolves around three main states (or "trees") where your files reside:

1.  **Working Directory:** The actual files you are currently editing on your disk.
2.  **Staging Area (Index):** A holding area where you prepare changes for the next commit. This lets you selectively choose which changes to include.
3.  **Repository (HEAD):** The committed history.

Here is how this looks in practice when you are fixing a bug:

1.  **Modify:** You edit `server_config.yaml` in your **Working Directory**.
2.  **Stage:** You run `git add server_config.yaml`. This moves the change to the **Staging Area**. You are essentially saying, "I want this specific change to be part of the next snapshot."
3.  **Commit:** You run `git commit -m "fix: increase memory limit"`. Git takes whatever is in the Staging Area and permanently saves it to your **Local Repository** history.
4.  **Push:** Finally, you run `git push origin main` to send that commit to the **Remote Repository**.

This separation of "staging" and "committing" is powerful. If you edit three files but only want to save changes for two of them, you just `git add` those two. The third file remains modified in your working directory but won't be part of the commit history yet.

