
---

# **GitHub Actions**

## **1. Introduction to GitHub Actions**

*   Purpose of GitHub Actions  
*   Key concepts: workflows, events, jobs, steps, actions  
*   Runners: GitHub-hosted vs self-hosted  
*   Workflow YAML structure  

## **2. Workflow Configuration**

*   Workflow file structure in `.github/workflows/`  
*   Workflow triggers: push, pull_request, schedule, workflow_dispatch  
*   Defining env variables  
*   Using secrets  
*   Basic workflow creation  

## **3. Jobs**

*   Defining jobs  
*   runs-on usage  
*   Job-level environment variables  
*   Matrix builds  
*   Dependencies with `needs`  
*   Parallel vs sequential execution  

## **4. Steps and Actions**

*   Writing step commands  
*   Using marketplace actions  
*   Pinning action versions  
*   Creating composite actions  
*   Using inputs and outputs  

## **5. Runners**

*   GitHub-hosted runner capabilities  
*   Limitations and resource considerations  
*   Setting up self-hosted runners  
*   Runner labels  
*   Security concerns  

## **6. Secrets and Security**

*   Repository-level secrets  
*   Organization secrets  
*   Environment secrets  
*   Using secrets in workflows  
*   Cloud authentication with OIDC  

## **7. Artifacts and Caching**

*   Caching dependencies  
*   Uploading build artifacts  
*   Downloading artifacts  
*   Artifact retention and cleanup  

## **8. Environments**

*   Creating environments  
*   Environment variables  
*   Environment secrets  
*   Approval workflows  
*   Protection rules  

## **9. CI Workflows**

*   CI workflow for Node.js  
*   CI workflow for Python  
*   CI workflow for Go  
*   Running tests  
*   Linting and static analysis  

## **10. CD Workflows**

*   Deploying to AWS  
*   Deploying to GCP  
*   Deploying to Azure  
*   Deploying to Kubernetes  
*   Blue/green and rolling deployment patterns  

## **11. Reusable Workflows**

*   Defining reusable workflows  
*   Calling workflows with `workflow_call`  
*   Passing inputs and outputs  
*   Versioning reusable workflows  

## **12. DevOps Automation**

*   Automated labeling  
*   PR validation automation  
*   Dependency updates with Dependabot  
*   Scheduled operational tasks  
*   Automation with branch protection  

## **13. Observability and Debugging**

*   Reading workflow logs  
*   Debugging steps  
*   Using debug flags  
*   Rerunning jobs with diagnostics  
*   Common workflow errors  

## **14. Cost Optimization and Best Practices**

*   Efficient workflow design  
*   Conditional execution  
*   Matrix optimization  
*   Caching best practices  
*   Runner usage optimization  

## **15. Real-World Projects**

*   End-to-end CI/CD pipeline for a container app  
*   GitHub Actions + Terraform deployment  
*   GitHub Actions + Kubernetes pipeline  
*   Serverless deployment pipeline  
*   Enterprise-grade reusable CI/CD workflow library  

---
