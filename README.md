Enterprise Azure Kubernetes Service (AKS) Deployment via Terraform

Project Overview:
This project demonstrates the automated provisioning of a production-ready AKS Cluster using Terraform. The goal was to build a scalable container infrastructure integrated with a private registry.

Technical Architecture:
- Infrastructure: Provisioned a dedicated VNet and Subnet for cluster isolation.
- Compute: Managed AKS cluster with Standard_D2s_v3 nodes.
- Identity: Established a secure link between AKS and ACR using Azure RBAC via Terraform.

Critical Troubleshooting and Lessons Learned (The "Honest" Engineering Log):
During the final stages of the project, I encountered several issues that provided significant learning opportunities regarding the distinction between Infrastructure (IaC) and Application Management:

 1. Connection Error: "Server Not Found"
- Issue: After successfully provisioning the cluster, the command "kubectl get service" returned a "Server not found"* error.
- Root Cause Analysis: The "kubectl" context lost its authentication token. I successfully resolved this by re-authenticating via "az login" and refreshing the credentials using "az aks get-credentials".

 2. Website Accessibility Issue
- Issue: The External-IP was not assigned, and the web application failed to load in the browser.
- Detailed Investigation: I identified that while the Infrastructure (Terraform) was 100% complete, the Application Layer ("app.yaml") had not been deployed to the cluster. This explained the lack of an active Load Balancer.
- Decision: After validating that the Nodes were in a "Ready" status and the topology was correct on the Azure Portal, I made the strategic decision to run "terraform destroy" to prevent unnecessary credit consumption rather than fixing a demo application deployment.

Proof of Success and Validation:
 1. Cluster Health Check
![Cluster Nodes Ready](Screenshot_6.png)
Confirmation that the Terraform-built nodes are functional and in "Ready" status.

2. Infrastructure Fleet on Azure Portal
![Azure Portal View](Screenshot_5.png)
Evidence of the managed resources (VMSS, Load Balancer) created by the AKS engine.

3. Monitoring Insights (Warning Analysis)
![Azure Insights Screenshot](Screenshot_7.png)
Analysis of cluster events. Despite initial startup warnings the core infrastructure was validated.

 Tech Stack:
- IaC: Terraform
- Orchestration: Kubernetes (AKS), kubectl
- Cloud: Microsoft Azure (Compute, Networking, IAM)
