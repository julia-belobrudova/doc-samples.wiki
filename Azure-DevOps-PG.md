## Deployment Plans
- Deployment Plans
- Workflow Overview

## Governance and Change Management


## Introduction
Azure DevOps is a powerful platform that streamlines software development and deployment processes. This guide provides programmers with an overview of processes and workflows, focusing on deployment, CI/CD practices, branching strategies, and environment management.

For further details on using Azure DevOps at XXXX, the user is advised to refer to the following documents:
- **Application SDLC**: Provides a comprehensive overview of XXXX’s SDLC procedures.
- **Basic Release Functions and Processes**: Outlines Git Flow commands and processes for release management.
- **Azure CD Pipelines Deployment Workflow**: Details deployment steps and approvals using Azure Pipelines.
- **Board Utilization Process**: Explains backlog management, tagging, and delivery plans.

For official Azure DevOps documentation, the user is advised to visit:
- [Azure DevOps Documentation](https://learn.microsoft.com/en-us/azure/devops)

## Azure DevOps at XXXX
At XXXX, Azure DevOps manages the entire Software Development Lifecycle (SDLC), from planning and development to testing and deployment. The platform supports agile methodologies, ensuring incremental and precise delivery of business value.

### Key practices include:
#### Project Structure:
- **Epics** represent overarching projects.
- **Features** denote phases or significant deliverables.
- **User Stories** break down tasks into manageable increments.
- **Tags and statuses** are applied to track work progress and priorities.

#### Environment Management:
- Changes are developed in the **DEV1** environment.
- Testing occurs in **QA1** and **UAT** environments.
- Approved code is deployed to **Production** by Deployment Engineers.

## Access to Azure US
To access the Azure US environment and manage resources associated with XXXX applications, users must navigate to `https://xxxx.visualstudio.com/`.

Proper credentials and `xxxx-dev` account setup are required to ensure seamless access and functionality.

## Account Types for Azure DevOps Access
Access to production and non-production environments requires different types of accounts:

### **Production Environment Account**
- Used to access corporate systems such as Azure DevOps, laptops, MS Teams, SNOW, SharePoint, VPN, and other production tools.
- These accounts and systems are usually located under the following domains:
  - `xxxxdomain`, e.g., `xxxxdomain\JDoe`
  - `http://xxxxcm.com/`, e.g., `John_Doe@xxxxcm.com`

### **Non-Production Environment Account**
- Used for accessing lower environments, including SB, DEV, QA, and UAT systems.
- These accounts and systems are located under the following domains:
  - `xxxx-dev`, e.g., `xxxx-dev\JDoe`
  - `http://xxxxxdev.com/`, e.g., `John_Doe@xxxx-dev.com`

**Note:** Some production systems require separate registrations independent of the XXXX Active Directory. In such cases, the production email address, e.g., `John_Doe@xxxxx.com`, should be used for registration.

## Login Name Formats
Different XXXX systems use varying login formats, depending on the environment and system requirements:
- `<user name> = <first letter of the first name> + <last name>`
  - Example: John Doe = `JDoe`
- `<user name>@xxxxxcm.com`
  - Example: John Doe = `John_Doe@xxxxcm.com`
- `xxxdomain\<user name>`
  - Example: John Doe = `xxxxdomain\JDoe`

## Azure DevOps Onboarding Requests
The following requests must be initiated by the Product Owner or Manager as the first step of the onboarding process:

### 1. Account Creation
- Creation of both production and non-production accounts, including access to Azure DevOps, ServiceNow, MS Teams, Office 365 Email, and Cisco AnyConnect VPN in production.

### 2. Azure DevOps Access
- A ServiceNow request must be submitted to grant access to a specific Azure DevOps project.

### 3. Application Access
- A ServiceNow request must be submitted to provide access to specific applications in both production and non-production environments.

### 4. Internal IT Role Assignment
- The internal IT role can be assigned by a Development Team member using the User Maintenance functionality in the Administration module.

## Branching Strategy
XXXX uses a modified Trunk-Based Development (TBD) model to ensure stable and efficient workflows:

### **Develop Branch**
- Serves as the main development branch.
- Deployments to the DEV environment are triggered automatically upon merge.

### **Release Branch**
- Prepares production releases and supports deployments to UAT and production environments.

### **Support Branch**
- Manages emergency hotfixes for production, ensuring rapid deployment.

### **Feature Branches**
- Short-lived branches created for specific user stories, features, or bug fixes.

## CI/CD Pipelines
XXXX uses Azure DevOps pipelines for continuous integration and delivery:

### 1. Pipeline Configuration
- YAML-based templates stored in a shared repository are used for consistency.

### 2. Triggering Pipelines
- Automatic triggers are configured for protected branches (develop, release, support).

### 3. Environment Checks and Approvals
- Approvals are required for deployments to QA, UAT, and production environments.

### 4. Artifact Management
- Pipelines generate build artifacts, which are stored and reused across environments.

## Deployment Workflow
XXXX uses Azure DevOps to manage the entire deployment lifecycle, ensuring transparency, traceability, and efficiency.

### **Deployment Plans**
Deployment plans are documented in the Azure DevOps Wiki to ensure consistent tracking of all steps and dependencies.

### **Workflow Overview**
1. **Sprint Planning**
2. **Development Verification**
3. **QA Approval**
4. **UAT Deployment**
5. **Production Release**
6. **Post-Deployment Verification**
7. **Post-Deployment Review**

### **Automated Notifications**
- Azure DevOps sends automated emails for pending approvals and deployment status updates.

### **Manual Emails**
- The development team sends manual emails for all approval requests.

## Governance and Change Management
XXXX employs Azure DevOps governance tools to maintain security and compliance:

### **Role-Based Access Control (RBAC)**
- Ensures access is granted based on user roles.
- Restricts critical branch modifications to authorized personnel.

### **Branch Policies**
- Protected branches require pull requests for all changes.
- Policies enforce mandatory code reviews, build validations, and linked work items.

### **Pull Request Workflow**
- Structured pull requests ensure all changes are reviewed and approved.

## Tips
- **Traceability**: The user can link all deployment activities to Azure DevOps work items for comprehensive tracking.
- **Pipeline Automation**: The user can utilize deployment tags and pipelines to reduce manual intervention.
- **Documentation**: The user can maintain up-to-date Deployment Plans in the Azure DevOps Wiki to align with organizational processes.

![just an example](https://github.com/julia-belobrudova/doc-samples/blob/main/Dashboards.png)

[Email Me](mailto:email@example.com)


![another example](https://github.com/julia-belobrudova/doc-samples/blob/main/Untitled%202.png)


