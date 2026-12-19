# 03 – EC2 IAM Role and Instance Profile

## 1. Purpose
The EC2 instance needs an instance profile so that:
- SSM Agent can register the instance with Systems Manager.
- Docker can authenticate to ECR and pull application images.

Do not attach the GitHub deployment role to EC2. The EC2 role and GitHub role serve different purposes.

## 2. Create the EC2 role in the AWS Console
1. Open **IAM → Roles → Create role**.
2. Select **AWS service** as the trusted entity.
3. Select **EC2** as the use case.
4. Attach the AWS managed policy `AmazonSSMManagedInstanceCore`.
5. Name the role, for example `sampleAppEC2Role`.
6. Create the role.

## 3. Add a least-privilege ECR pull policy
Create an inline policy on the role. Replace the repository ARN if the actual repository differs.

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
      "Sid": "PullsampleAppImages",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer"
      ],
      "Resource": "arn:aws:ecr:ap-south-1:669337424214:repository/sample_registry"
    }
  ]
}
```

`ecr:GetAuthorizationToken` requires `Resource: "*"`. The image download actions are scoped to the repository.

## 4. Attach role to the single EC2 instance-In case if you are using same ci/cd method for multiple instance then you can attach it to all those instances, as this is generic role for pulling images from ecr.
1. Open **EC2 → Instances**.
2. Select the intended application instance.
3. Choose **Actions → Security → Modify IAM role**.
4. Select `sampleAppEC2Role`.
5. Save.

If the instance already has a suitable role, inspect it before replacing it. Preserve any other permissions the application legitimately requires.

## 5. Verify attachment
From the EC2 instance:
```bash
aws sts get-caller-identity
```
If AWS CLI is not installed on EC2, use the instance metadata credentials indirectly through a test ECR login in document 09. Do not retrieve or print credential values.

From the administrator workstation:
```bash
aws ec2 describe-instances \
  --region ap-south-1 \
  --instance-ids <EC2_INSTANCE_ID> \
  --query 'Reservations[0].Instances[0].IamInstanceProfile'
```

## 6. Important
The EC2 instance role should not have ECR push permissions unless a separate operational requirement exists. The GitHub Actions role performs image pushes.
