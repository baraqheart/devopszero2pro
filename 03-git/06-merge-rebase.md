Merging and rebasing are two ways to achieve the same goal: integrating changes from one branch into another. However, they create very different history graphs. Understanding the difference is what separates a junior developer from a lead engineer.

### Fast-forward vs. Non-fast-forward Merge

When you merge a branch, Git checks if the history has diverged.

  * **Fast-forward:** If no new commits have been added to the target branch (e.g., `main`) since you created your feature branch, Git doesn't need to create a new "merge commit." It simply slides the `main` pointer forward to match your feature branch. It’s clean, but you lose the information that a separate branch ever existed.
  * **Non-fast-forward (`--no-ff`):** This forces Git to create a specific merge commit, even if it could have fast-forwarded. We often use this in DevOps to preserve the "bubble" of history for a specific feature, making it easier to revert the entire feature later if needed.

**Practical Example:**

```bash
# Force a merge commit to keep history clear
git merge --no-ff feature/add-logging
```

### Merge Conflicts and Resolution

A conflict happens when two people change the *same line* of the *same file* in different ways, and Git cannot automatically decide which one is correct.

When a conflict occurs, Git pauses and marks the file. You have to open the file and look for these markers:

```text
<<<<<<< HEAD
server_port: 8080
=======
server_port: 9000
>>>>>>> feature/new-port
```

**How to Fix It:**

1.  **Decide:** Do you want 8080, 9000, or something else entirely?
2.  **Edit:** Delete the markers (`<<<<`, `====`, `>>>>`) and leave only the correct code.
3.  **Commit:** Save the file, stage it (`git add`), and run `git commit` to finalize the merge.

### Rebase Basics

Rebasing is an alternative to merging. Instead of joining two branches with a merge commit, rebase **rewrites history**. It lifts your entire branch and replants it on top of the latest `main`.

This creates a perfectly linear history, as if you started your work *today* on top of the latest code, rather than two weeks ago.

**Practical Example:**
You are working on `feature/login`. While you were working, your teammate merged changes into `main`. To update your branch:

```bash
git checkout feature/login
git rebase main
```

Git effectively un-applies your commits, pulls in the new `main` changes, and then re-applies your commits one by one on top.

### Interactive Rebase

This is your history cleanup tool. Before you push your code for review, you might have 10 messy commits ("wip", "typo", "fixing bug"). Interactive rebase lets you **squash** them into one clean, professional commit.

**Practical Example:**
To clean up the last 3 commits on your current branch:

```bash
git rebase -i HEAD~3
```

An editor opens listing your commits. You can change the command next to each commit:

  * **`pick`**: Keep the commit as is.
  * **`reword`**: Edit the commit message.
  * **`squash`**: Combine this commit with the previous one.

### When to Merge vs. When to Rebase

There is a "Golden Rule" for this decision: **Never rebase a public branch.**

  * **Use Rebase** locally on your own private feature branch *before* you push it. It keeps your history clean and makes code review easier for your team.
  * **Use Merge** when bringing changes into shared branches like `main` or `develop`. You want to preserve the true history of exactly when code was integrated.

If you rebase a branch that others have pulled, you rewrite history they rely on, causing massive synchronization headaches for the entire team.

