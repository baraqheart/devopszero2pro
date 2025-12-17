

## **Registry**

A **Registry** is a storage and distribution system for named Docker images. If Dockerfile is the "source code," the Registry is "GitHub." It is where you store your compiled images so others (or your servers) can download and run them.

-----

## **Docker Hub**

**Docker Hub** is the default public registry. When you type `docker pull nginx`, Docker automatically looks here.

  * **Public Repositories:** Free for everyone. Anyone can pull your images.
  * **Private Repositories:** Restricted access (requires a paid plan for more than one private repo usually).
  * **Official Images:** Maintained by the software authors (e.g., `python`, `node`, `ubuntu`). These have no username prefix.
  * **Community Images:** Uploaded by users. These always follow the format `username/image-name`.

-----

## **Registry Authentication (`docker login`)**

Before you can upload (push) images—or download (pull) from a private repository—you must authenticate your Docker client.

### **Logging In**

```bash
docker login
```

  * **Interactive:** It will prompt you for your username and password (or access token).
  * **Storage:** Once logged in, your credentials are saved locally (usually in `~/.docker/config.json`), so you don't need to login for every command.

### **Logging Out**

```bash
docker logout
```

  * Always logout on shared machines to remove your credentials.

-----

## **Manually Pushing to Docker Hub**

This is the most common point of confusion for beginners. You cannot simply push an image named `my-app`. It **must** be tagged with your Docker Hub username so Docker knows where to send it.

### **The Workflow**

**1. Create/Build the Image**

```bash
docker build -t my-app:v1 .
```

**2. Tag the Image**
You must create an "alias" of the image that includes your Hub username.

  * **Format:** `docker tag <local-image> <username>/<repository>:<tag>`

<!-- end list -->

```bash
# Assuming your Docker Hub username is "johndoe"
docker tag my-app:v1 johndoe/my-app:v1
```

**3. Push the Image**

```bash
docker push johndoe/my-app:v1
```

*Verify**
Check your Docker Hub profile in the browser. You should see the new repository `johndoe/my-app`.

-----

## **Amazon Elastic Container Registry (ECR)**

AWS ECR is a secure, private registry commonly used in enterprise environments. It integrates tightly with IAM (Identity and Access Management).

### **Key Differences from Docker Hub**

1.  **URL Structure:** The image names are long and include the AWS region/account ID.
      * *Example:* `123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:v1`
2.  **Login Method:** You cannot just type `docker login`. You must use the AWS CLI to generate a temporary password.

### **Pushing to ECR**

**1. Authenticate (The "Magic" Command)**
You pipe the AWS password output directly into docker login.

```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
```

**2. Tag and Push**

```bash
# Tag local image to match ECR URI
docker tag my-app:v1 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:v1

# Push
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:v1
```

-----

### **Summary Checklist**

  * [ ] Do you have a Docker Hub account?
  * [ ] Is your image tagged with your namespace (`user/repo`)?
  * [ ] Did you run `docker login`?
  * [ ] Did you run `docker push user/repo:tag`?

