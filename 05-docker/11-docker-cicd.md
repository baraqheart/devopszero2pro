Here is a guide to **Docker in CI/CD**, focusing on how to integrate container workflows into automation pipelines (like GitHub Actions, GitLab CI, or Jenkins).

### **1. Building Images in CI**

The "Build" step in a CI pipeline replaces the manual `docker build` command. The CI runner (the server executing the pipeline) needs access to the Docker engine.

  * **The Workflow:**
    1.  **Checkout Code:** The CI runner pulls your source code.
    2.  **Lint/Test (Optional):** Run unit tests on the code *before* building the image to save time.
    3.  **Build Image:**
        ```yaml
        # Example (GitHub Actions)
        - name: Build Docker Image
          run: docker build -t my-app:${{ github.sha }} .
        ```
    <!-- end list -->
      * **Tip:** Use the Git Commit SHA (`github.sha`) as a unique tag for traceability.

### **2. Pushing Images to Registries**

Once built, the image must be stored in a registry (Docker Hub, AWS ECR, etc.) so it can be deployed.

  * **Authentication:** **Never** hardcode credentials in your CI file. Use "Secrets" or "Variables" provided by your CI platform.

      * *Example:* Store `DOCKER_USERNAME` and `DOCKER_PASSWORD` in GitHub Secrets.

  * **The Workflow:**

    ```yaml
    # Example (GitHub Actions)
    - name: Log in to Docker Hub
      uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKER_USERNAME }}
        password: ${{ secrets.DOCKER_PASSWORD }}

    - name: Push to Registry
      run: docker push my-user/my-app:${{ github.sha }}
    ```

### **3. Automated Tests Inside Containers**

You can run your integration or end-to-end tests *inside* the container to ensure the environment matches production exactly.

  * **Method A: `docker run`**
    Spin up the container and execute the test command.

    ```bash
    docker run --rm my-app:${{ github.sha }} npm test
    ```

    *(If this fails, the CI pipeline stops).*

  * **Method B: Docker Compose (for complex stacks)**
    If your tests need a database, use Compose in CI.

    ```bash
    docker compose up -d
    docker compose exec -T app npm run integration-test
    docker compose down
    ```

    *(`-T` disables TTY allocation, which is often required in CI environments).*

### **4. Version Tagging Strategy**

A robust tagging strategy is critical for rollbacks and tracking.

  * **`latest` tag:** Use this *only* for convenience. It is mutable and dangerous in production.
  * **Semantic Versioning (v1.0.2):** Best for releases. Tie this to Git Tags.
  * **Commit SHA (`a1b2c3d`):** Best for every CI build. It links the image directly to the code change.
  * **Build ID:** Useful for tracing back to the specific CI job log.

**Recommended CI Logic:**

1.  **On every commit:** Build and tag with `git-sha`.
2.  **On release (git tag):** Tag with `v1.2.3` AND `latest`.

### **5. Deploying to Staging/Production**

The "CD" (Continuous Deployment) part involves updating your infrastructure to use the new image.

  * **SSH Method (Simple):**
    The CI runner SSHs into your server and runs:

    ```bash
    docker pull my-user/my-app:new-tag
    docker stop old-container
    docker rm old-container
    docker run -d --name new-container my-user/my-app:new-tag
    ```

  * **Orchestration Method (Advanced):**

      * **Kubernetes:** The CI updates the Deployment YAML file with the new image tag (`kubectl set image ...`).
      * **Watchtower:** A tool running on your Docker host that watches for new images and auto-updates running containers (great for simple staging setups).

-----
