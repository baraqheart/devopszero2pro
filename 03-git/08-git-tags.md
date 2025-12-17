Tags are essentially permanent bookmarks in your commit history. While branches are meant to move forward as you add code, tags are meant to be frozen in time. In DevOps, we use them strictly for **releases** and **versioning**. When a deployment works perfectly, we tag it (e.g., `v1.0.0`) so we can easily roll back to that exact state if the next version breaks.

### Lightweight vs. Annotated Tags

Git offers two ways to create a tag, and the difference matters for your release pipeline.

**1. Lightweight Tags**
This is just a name pointing to a specific commit. It contains no metadata, no author info, and no date. Think of it like a quick sticky note on a specific page of a book.

  * **Use case:** Private or temporary markers for your own local reference.
    ```bash
    # Create a quick tag at current commit
    git tag v1.0-wip
    ```

**2. Annotated Tags (`-a`)**
This is a full object in the Git database. It includes the tagger's name, email, date, and a tagging message. It is checksummed and can even be GPG signed.

  * **Use case:** Public releases. This is the industry standard for marking version `v1.0`. You want a record of *who* cut the release and *when*.
    ```bash
    # Create an annotated tag with a message
    git tag -a v1.0.0 -m "release: production version 1.0.0"
    ```

### Tagging Releases (The Workflow)

In a typical CI/CD workflow, creating a tag often triggers a deployment pipeline. For example, pushing a tag starting with `v*` might tell GitHub Actions or Jenkins to build a Docker image and push it to production.

**Practical Example:**
You just merged a big feature into `main` and verified it on staging. It's time to cut the release.

1.  **Check out the branch you want to tag:**
    ```bash
    git checkout main
    git pull origin main
    ```
2.  **Create the annotated tag:**
    ```bash
    git tag -a v2.1.0 -m "release: add payment gateway support"
    ```
3.  **Verify the tag:**
    ```bash
    git show v2.1.0
    ```
    This shows the tagger info, the message, and the commit diff it points to.

### Pushing and Removing Tags

This catches almost everyone off guard: **`git push` does not transfer tags automatically.** You have to push them explicitly.

**Pushing Tags**
If you just run `git push`, your code goes to the server, but your new `v2.1.0` tag stays on your laptop.

```bash
# Push a specific tag
git push origin v2.1.0

# OR Push ALL tags at once (careful with this)
git push origin --tags
```

**Removing Tags**
Sometimes you tag the wrong commit or find a bug immediately after tagging. You need to delete it locally and remotely.

```bash
# 1. Delete the tag locally
git tag -d v2.1.0

# 2. Delete the tag from the remote server
git push origin --delete v2.1.0
```

*Note: If you delete a tag that has already been picked up by other developers, it can cause sync issues. Communicate with your team before deleting remote tags.*

