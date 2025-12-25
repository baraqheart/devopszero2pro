
---
# Terraform
## **1. Introduction to Terraform**

* What Terraform is and why it is used  
*   Infrastructure as Code fundamentals  
*   Declarative vs imperative concepts  
*   Providers and plugins  
*   Execution workflow overview: init, plan, apply, destroy  

## **2. Terraform Configuration Basics**

*   Terraform file structure: .tf files  
*   Resources  
*   Data sources  
*   Arguments and attributes  
*   Terraform variables  
*   Outputs  

## **3. Providers**

*   Provider configuration  
*   Authentication methods  
*   Version constraints  
*   Working with multiple providers  

## **4. Variables and Data Types**

*   Defining variables  
*   Variable types: string, number, bool, list, map, object  
*   Variable validation  
*   Default values  
*   Passing variables via CLI/environment/TFVARS  

## **5. State Management**

*   terraform.tfstate file  
*   State locking  
*   Remote state backends  
*   Using S3/GCS/Azure for remote state  
*   State security considerations  
*   State commands: state list, state rm, state mv  

## **6. Terraform Commands**

*   init  
*   validate  
*   plan  
*   apply  
*   destroy  
*   fmt  
*   show  
*   import  

## **7. Terraform Modules**

*   What modules are  
*   Creating modules  
*   Input and output variables in modules  
*   Calling modules  
*   Module versioning  
*   Public modules from Terraform Registry  

## **8. Expressions and Functions**

*   Conditionals  
*   For_each and count  
*   Dynamic blocks  
*   Terraform functions: join, format, lookup, etc.  
*   Local values  

## **9. Workspaces**

*   What workspaces are  
*   Managing multiple environments  
*   Workspace commands  
*   When to use and when not to use workspaces  

## **10. Provisioners**

*   local-exec  
*   remote-exec  
*   Use cases and limitations  
*   Why provisioners should be avoided  

## **11. Terraform Cloud and Terraform Enterprise**

*   Remote operations  
*   Workspaces in Terraform Cloud  
*   Variable sets  
*   Sentinel policies  
*   State management in Terraform Cloud  

## **12. Infrastructure Patterns**

*   Networking infrastructure with Terraform  
*   Compute resources  
*   IAM resources  
*   Storage resources  
*   Load balancers  
*   Serverless resources  

## **13. Testing Terraform**

*   tflint for linting  
*   terraform validate  
*   Terratest overview  
*   Automated testing strategies  

## **14. CI/CD with Terraform**

*   Using Terraform in GitHub Actions  
*   Using Terraform with GitLab CI  
*   Using Terraform with Jenkins  
*   Running terraform fmt, validate, plan as pipeline steps  
*   Policy enforcement before apply  

## **15. Security Best Practices**

*   Managing secrets securely  
*   Least privilege for provider authentication  
*   Remote state encryption  
*   Using OPA/Sentinel for policy  
*   Static analysis tools  

## **16. Advanced Terraform Concepts**

*   Terraform graph and dependency visualization  
*   Custom providers  
*   Working with lifecycle rules  
*   Managing large-scale infrastructure  
*   DRY strategies for large codebases  

## **17. Real-World Projects**

*   Full VPC network deployment  
*   AWS infrastructure for containerized workloads  
*   Kubernetes cluster provisioning with Terraform  
*   Serverless application infrastructure  
*   CI/CD integrated Terraform environment with approvals  

---


