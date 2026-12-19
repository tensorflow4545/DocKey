# 02 – AWS CLI Setup

## In this doc we will go through detailed steps to instance aws cli on your instance , this will be required for later on running ssm commands in the instance directly. 

## 1. Purpose
Install AWS CLI v2 on the administrator workstation. This CLI is used for initial AWS configuration and verification. GitHub Actions will use OIDC, not the administrator's local credentials.

## 2. Install on Ubuntu
```bash
sudo apt-get update
sudo apt-get install -y curl unzip
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip -q awscliv2.zip
sudo ./aws/install
aws --version
rm -rf aws awscliv2.zip
```

For Apple Silicon/macOS, use the official AWS CLI installer appropriate for the workstation architecture.

## 3. Configure an administrator profile
Use an AWS identity with only the administrative permissions needed for the setup. Prefer AWS IAM Identity Center or another federated login where available.

```bash
aws configure
```
Enter access key, secret key, default region `ap-south-1`, and output format `json` only if using an approved IAM user access-key workflow. Do not place these credentials in GitHub repository secrets.

For an IAM Identity Center profile:
```bash
aws configure sso
aws sso login --profile <profile-name>
```

## 4. Verify account and region
```bash
aws sts get-caller-identity
aws configure get region
```
Expected account in the examples: `669337424214`. Stop if the returned account is not the intended account.

## 5. Set shell variables - this setup is for github actions yml file, not on the server.
```bash
export AWS_REGION="ap-south-1"
export AWS_ACCOUNT_ID="669337424214"
export ECR_REPOSITORY="sample_registry"
export ECR_URI="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}"
```

## 6. Verify the repository and instance before changing anything
```bash
aws ecr describe-repositories \
  --region "$AWS_REGION" \
  --repository-names "$ECR_REPOSITORY"

aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --filters Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].[InstanceId,PrivateIpAddress,PublicIpAddress,State.Name]' \
  --output table
```
Identify the intended EC2 instance ID from the output. Do not copy an instance ID from an old deployment document without checking it.

## 7. Security notes
- Never commit `~/.aws/credentials`.
- Never paste access keys into workflow YAML.
- Use separate roles for the EC2 instance and GitHub Actions.
- Revoke temporary or obsolete access keys after setup.
