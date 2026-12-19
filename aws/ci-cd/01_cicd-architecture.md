# 01 – CI/CD Architecture

## in this doc we will just go through brief architecture of what we will be implementing in ci/cd flow for the deployment.This is more of a CD implementation than CI, we will also covering extensive CI integration with your repo.In this complete flow we are only deploying one instance attached to one repo.There will be commands that you need to run from awd cloudsheel, do not run those commands on ec2 instances.
 
## 1. Objective
Automate the build and deployment of Sample App whenever approved code is pushed to the configured GitHub branch.

## 2. Architecture flow
1. Developer pushes code to the configured GitHub branch.
2. GitHub Actions checks out the repository and builds frontend/backend Docker images.
3. GitHub Actions authenticates to AWS using GitHub OIDC.
4. Workflow pushes uniquely tagged images to Amazon ECR.
5. Workflow invokes AWS Systems Manager Run Command for the one EC2 instance.
6. EC2 deployment script logs in to ECR, pulls the requested image tags, and runs Docker Compose.
7. Script checks application health and reports success or failure to SSM.
8. GitHub Actions checks the SSM command result and fails the workflow if deployment failed.

## 3. Components
| Component | Responsibility |
|---|---|
| GitHub repository | Application source and workflow |
| GitHub Actions | Build, tag, push and trigger deployment |
| GitHub OIDC provider | Short-lived AWS role authentication |
| GitHub deployment IAM role | ECR push and SSM invocation permissions |
| EC2 instance profile | ECR pull and SSM managed-instance permissions |
| ECR | Stores versioned images |
| SSM | Executes deployment remotely |
| Docker Compose | Runs application services |
| Nginx | Routes public HTTP/HTTPS traffic to local app ports |

## 4. Image tagging
Use immutable commit-based tags. Example:
- `web-<full-git-sha>`
- `api-<full-git-sha>`

Do not deploy `latest` as the only reference. A commit tag makes deployments traceable and supports rollback.

## 5. Single-instance deployment implications
This design is simpler and cheaper than deploying to two application instances, but:
- The EC2 instance is a single point of failure.
- Container recreation can cause a short interruption.
- A failed instance or host-level maintenance takes the application offline.
- Rollback must be tested and the previous images must remain available.

## 6. Pre-deployment checklist
- Confirm the single EC2 instance is the intended production target.
- Confirm the application starts successfully with Docker Compose manually.
- Confirm the backend health endpoint and frontend response.
- Confirm Nginx routes to the correct local ports.
- Confirm SSM shows the instance as Online.
- Confirm the instance can pull from ECR.
- Confirm secrets are stored on EC2 or in a managed secret store, not committed to Git.
