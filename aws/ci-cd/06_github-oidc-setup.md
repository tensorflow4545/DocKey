# 06 – GitHub OIDC Provider Setup

## 1. Purpose
OIDC lets GitHub Actions assume an AWS IAM role using short-lived credentials. This avoids storing long-lived AWS access keys in GitHub.

## 2. Check whether the provider already exists
```bash
aws iam list-open-id-connect-providers
```
If the GitHub provider already exists, inspect it and do not create a duplicate.

## 3. Create provider using AWS Console
1. Open **IAM → Identity providers → Add provider**.
2. Provider type: **OpenID Connect**.
3. Provider URL: `https://token.actions.githubusercontent.com`.
4. Audience: `sts.amazonaws.com`.
5. Add the provider.

The thumbprint and provider metadata should be validated by AWS during setup.

## 4. Verify
```bash
aws iam list-open-id-connect-providers
```
The provider ARN generally resembles:
```text
arn:aws:iam::669337424214:oidc-provider/token.actions.githubusercontent.com
```

## 5. Security note
The provider alone does not grant access. Access is granted only when a role trust policy permits the appropriate GitHub OIDC token claims. Restrict the role to the exact repository and branch or GitHub Environment used for deployment.

## 6. GitHub subject claim
The common subject for a workflow running directly on the `main` branch is:
```text
repo:{organization_name}/{repo_name}:ref:refs/heads/main
```
However, GitHub organization settings, repository settings, and use of GitHub Environments can change the subject format. Confirm the actual OIDC claims and use the exact expected subject in the trust policy. If using a GitHub Environment, the subject may be environment-based rather than branch-based.
