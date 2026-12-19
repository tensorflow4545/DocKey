# 08 – GitHub Repository Configuration

## 1. Purpose
Configure repository variables used by the workflow. With OIDC, AWS access keys are not required.

## 2. Add GitHub repository variables
Open **GitHub repository → Settings → Secrets and variables → Actions → Variables** and add:

| Variable | Example |
|---|---|
| `AWS_REGION` | `ap-south-1` |
| `AWS_ACCOUNT_ID` | `669337424214` |
| `ECR_REPOSITORY` | `sample_registry` |
| `EC2_INSTANCE_ID` | `<actual-single-instance-id>` |
| `EC2_APP_DIR` | `/home/ubuntu/sampleApp` |
| `AWS_ROLE_TO_ASSUME` | `arn:aws:iam::669337424214:role/GitHubActions-ECRPush-sampleApp` |

Use the exact EC2 instance ID found from AWS. Do not leave the placeholder in the repository.

## 3. Secrets
Do not create `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` for this OIDC workflow.

Application secrets such as database credentials, JWT secrets, API keys, and third-party credentials should remain in the EC2 environment file or a managed secret service. Do not put them in workflow logs or image build arguments.

## 4. Repository protection
Recommended:
- Protect `main` with pull-request review and required checks.
- Restrict who can modify workflow files.
- Use GitHub Environments for production approval if appropriate.
- Require approval before production deployment where the team process requires it.

## 5. Confirm names
Check that the GitHub repository owner/name and branch exactly match the OIDC trust policy. A mismatch causes `AssumeRoleWithWebIdentity` to fail.
