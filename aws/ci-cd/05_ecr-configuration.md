# 05 – Amazon ECR Configuration

## 1. Purpose
ECR stores the Docker images built by GitHub Actions. The EC2 instance pulls the exact image tags for each deployment.

## 2. Check whether the repository exists
```bash
aws ecr describe-repositories \
  --region ap-south-1 \
  --repository-names sample_registry
```

If it does not exist, create it: I would suggest you to do this job manually as stated through ECR dashboard on aws.
```bash
aws ecr create-repository \
  --region ap-south-1 \
  --repository-name sample_registry \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true
```
Do not recreate an existing repository. Review its current settings first.

## 3. Repository URI
```text
669337424214.dkr.ecr.ap-south-1.amazonaws.com/sample_registry
```

## 4. Authenticate and test push access from an authorized build environment
```bash
aws ecr get-login-password --region ap-south-1 \
  | docker login --username AWS --password-stdin \
    669337424214.dkr.ecr.ap-south-1.amazonaws.com
```

## 5. Tagging convention
Use unique commit SHA tags, for example:
```text
web-a1b2c3...<full-sha>
api-a1b2c3...<full-sha>
```
Do not reuse a tag if repository tag immutability is enabled.

## 6. Lifecycle policy
Set a lifecycle policy to expire old untagged images and retain a sufficient number of recent tagged release images. Do not blindly apply a policy that may delete the last known-good rollback image.

Example policy to retain the most recent 20 images for each tag prefix:
```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Retain the latest 20 web images",
      "selection": {
        "tagStatus": "tagged",
        "tagPrefixList": ["web-"],
        "countType": "imageCountMoreThan",
        "countNumber": 20
      },
      "action": {"type": "expire"}
    },
    {
      "rulePriority": 2,
      "description": "Retain the latest 20 api images",
      "selection": {
        "tagStatus": "tagged",
        "tagPrefixList": ["api-"],
        "countType": "imageCountMoreThan",
        "countNumber": 20
      },
      "action": {"type": "expire"}
    },
    {
      "rulePriority": 3,
      "description": "Expire untagged images older than 7 days",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 7
      },
      "action": {"type": "expire"}
    }
  ]
}
```

Save as `ecr-lifecycle-policy.json`, then preview before applying:
```bash
aws ecr get-lifecycle-policy-preview \
  --region ap-south-1 \
  --repository-name sample_registry
```
Start a preview with the policy:
```bash
aws ecr start-lifecycle-policy-preview \
  --region ap-south-1 \
  --repository-name sample_registry \
  --lifecycle-policy-text file://ecr-lifecycle-policy.json
```
Inspect preview results before applying:
```bash
aws ecr get-lifecycle-policy-preview \
  --region ap-south-1 \
  --repository-name sample_registry \
  --query 'previewResults[].{tag: imageTags,action: action,reason: appliedRulePriority}' \
  --output table
```
Apply only after verifying the preview:
```bash
aws ecr put-lifecycle-policy \
  --region ap-south-1 \
  --repository-name sample_registry \
  --lifecycle-policy-text file://ecr-lifecycle-policy.json
```

## 7. Verify images
```bash
aws ecr list-images \
  --region ap-south-1 \
  --repository-name sample_registry \
  --filter tagStatus=TAGGED
```


Important-This job can also be done through aws ECR dashboard, will suggest you to use that process for better visibility and easiness