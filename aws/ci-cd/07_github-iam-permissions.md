# 07 – GitHub Actions IAM Role and Permissions

## 1. Purpose
Create a role that GitHub Actions can assume through OIDC. It needs permission to push images to the one ECR repository and invoke SSM on the one target EC2 instance.

## 2. Create the role
In **IAM → Roles → Create role**:
1. Choose **Web identity**.
2. Select `token.actions.githubusercontent.com`.
3. Audience: `sts.amazonaws.com`.
4. Restrict the subject to the intended GitHub repository and deployment branch (or approved GitHub Environment).
5. Name the role `GitHubActions-ECRPush-sampleApp`.

If the wizard does not support the exact required restriction, create the role and edit its trust policy manually.

## 3. Example trust policy
Replace the `sub` with the exact subject claim that your GitHub workflow will use.
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GitHubActionsOIDC",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::669337424214:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:{oraganization_name@organization_id}/{repo_name@repo_id}:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

## 4. ECR push policy
Attach this inline policy to the GitHub role:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ECRAuthorization",
      "Effect": "Allow",
      "Action": ["ecr:GetAuthorizationToken"],
      "Resource": "*"
    },
    {
      "Sid": "PushSampleAppImages",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:CompleteLayerUpload",
        "ecr:InitiateLayerUpload",
        "ecr:PutImage",
        "ecr:UploadLayerPart",
        "ecr:BatchGetImage",
        "ecr:DescribeImages"
      ],
      "Resource": "arn:aws:ecr:ap-south-1:669337424214:repository/sample_registry"
    }
  ]
}
```

## 5. SSM deployment policy
Replace `<EC2_INSTANCE_ID>` with the actual instance ID:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SendDeploymentCommandToTarget",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:ap-south-1::document/AWS-RunShellScript",
        "arn:aws:ec2:ap-south-1:669337424214:instance/<EC2_INSTANCE_ID>"
      ]
    },
    {
      "Sid": "ReadCommandStatus",
      "Effect": "Allow",
      "Action": [
        "ssm:GetCommandInvocation",
        "ssm:ListCommandInvocations",
        "ssm:ListCommands",
        "ssm:DescribeInstanceInformation"
      ],
      "Resource": "*"
    }
  ]
}
```
SSM authorization can depend on the document and target resource ARNs. Test the policy with IAM Access Analyzer or the IAM policy simulator. Keep status-reading permissions scoped where AWS supports resource-level authorization; some list/describe actions require `*`.

## 6. Verify role
```bash
aws iam get-role --role-name GitHubActions-ECRPush-sampleApp
aws iam list-attached-role-policies --role-name GitHubActions-ECRPush-sampleApp
aws iam list-role-policies --role-name GitHubActions-ECRPush-sampleApp
```

## 7. Least-privilege rules
- Restrict OIDC trust to one repository and deployment branch/environment.
- Scope ECR image actions to the one repository.
- Scope SSM SendCommand to the approved document and one EC2 instance.
- Do not grant broad `AdministratorAccess`.
- Do not add EC2 terminate, modify, or reboot permissions for deployment.
