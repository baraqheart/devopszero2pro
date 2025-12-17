
---
# **Kubernetes**
## **1. Introduction to Kubernetes**

*   What Kubernetes is and why it is used  
*   Container orchestration fundamentals  
*   Kubernetes architecture overview: Control Plane, Nodes  
*   Key components: API Server, Scheduler, Controller Manager, etcd  
*   Cluster workflow: deploying, scaling, managing applications  

## **2. Kubernetes Objects**

*   Pods  
*   ReplicaSets  
*   Deployments  
*   DaemonSets  
*   StatefulSets  
*   Jobs and CronJobs  
*   Namespaces  
*   ConfigMaps and Secrets  

## **3. Kubernetes Networking**

*   Cluster networking model  
*   Pod-to-Pod communication  
*   Service networking: ClusterIP, NodePort, LoadBalancer  
*   Ingress controllers and rules  
*   NetworkPolicies  
*   DNS in Kubernetes  

## **4. Storage in Kubernetes**

*   Volumes: emptyDir, hostPath, configMap, secret  
*   Persistent Volumes and Persistent Volume Claims  
*   StorageClasses  
*   Dynamic provisioning  
*   Stateful workloads storage management  

## **5. Kubernetes Scheduling**

*   Scheduler role and decision-making  
*   Node labels and selectors  
*   Affinity and anti-affinity  
*   Taints and tolerations  
*   Resource requests and limits  

## **6. Kubernetes Services**

*   Service types: ClusterIP, NodePort, LoadBalancer, ExternalName  
*   Service discovery  
*   Headless services  
*   Endpoint management  

## **7. ConfigMaps and Secrets**

*   ConfigMaps: storing non-sensitive configuration  
*   Secrets: storing sensitive data securely  
*   Mounting and injecting into pods  
*   Environment variables and volumes  

## **8. Helm   Kubernetes Package Manager  **

*   Helm charts structure  
*   Installing charts  
*   Values.yaml customization  
*   Templating and releases  
*   Chart repositories  

## **9. Kubernetes Security**

*   RBAC: Roles, RoleBindings, ClusterRoles, ClusterRoleBindings  
*   ServiceAccounts  
*   PodSecurityPolicies / PodSecurity Standards  
*   NetworkPolicies for access control  
*   Secrets encryption and management  

## **10. Monitoring and Logging**

*   Metrics-server for resource metrics  
*   Prometheus and Grafana integration  
*   Logging options: Fluentd, Loki, Elastic Stack  
*   Health checks: liveness and readiness probes  
*   Alerting strategies  

## **11. Scaling and Auto-Scaling**

*   Horizontal Pod Autoscaler  
*   Vertical Pod Autoscaler  
*   Cluster Autoscaler  
*   Scaling deployments manually vs automatically  

## **12. Kubernetes Upgrades and Maintenance**

*   Cluster versioning and upgrade process  
*   Node upgrades  
*   Backup and restore strategies  
*   etcd backup and recovery  
*   High availability setup for control plane  

## **13. Troubleshooting**

*   Pod and container issues  
*   Node issues  
*   Networking problems  
*   Logs inspection: kubectl logs, describe  
*   Event monitoring and debugging  

## **14. CI/CD in Kubernetes**

*   Deploying with GitOps tools: Argo CD, Flux  
*   Integrating pipelines with GitHub Actions, GitLab CI  
*   Blue/Green and Canary deployments  
*   Rolling updates and rollbacks  
*   Automated environment promotion  

## **15. Real-World Projects**

*   Deploying multi-tier web application  
*   Containerized microservices deployment  
*   Helm chart creation for custom apps  
*   Kubernetes cluster setup on cloud or on-prem  
*   Monitoring and alerting setup with Prometheus/Grafana  

---

