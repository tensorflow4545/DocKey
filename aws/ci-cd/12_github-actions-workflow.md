# 12 – GitHub Actions Workflow

## 1. Purpose
The workflow builds both Docker images, pushes them to ECR with the commit SHA tag, triggers SSM deployment on one EC2 instance, and verifies the command result.

## 2. Workflow file
Create `.github/workflows/build-and-deploy.yml`:
```yaml
name: Build and Deploy Sample App

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 45

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Configure AWS credentials using OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_TO_ASSUME }}
          aws-region: ${{ vars.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Set image variables
        id: image
        shell: bash
        run: |
          echo "tag=${GITHUB_SHA}" >> "$GITHUB_OUTPUT"
          echo "registry=${{ vars.AWS_ACCOUNT_ID }}.dkr.ecr.${{ vars.AWS_REGION }}.amazonaws.com" >> "$GITHUB_OUTPUT"
          echo "repository=${{ vars.ECR_REPOSITORY }}" >> "$GITHUB_OUTPUT"

      - name: Build and push backend image
        uses: docker/build-push-action@v6
        with:
          context: ./server
          push: true
          tags: |
            ${{ steps.image.outputs.registry }}/${{ steps.image.outputs.repository }}:api-${{ steps.image.outputs.tag }}

      - name: Build and push frontend image
        uses: docker/build-push-action@v6
        with:
          context: ./client
          push: true
          tags: |
            ${{ steps.image.outputs.registry }}/${{ steps.image.outputs.repository }}:web-${{ steps.image.outputs.tag }}

      - name: Trigger deployment through SSM
        id: deploy
        shell: bash
        run: |
          COMMAND_ID=$(aws ssm send-command \
            --region "${{ vars.AWS_REGION }}" \
            --instance-ids "${{ vars.EC2_INSTANCE_ID }}" \
            --document-name "AWS-RunShellScript" \
            --comment "Sample App deployment ${GITHUB_SHA}" \
            --parameters "commands=[\"/usr/local/sbin/deploy-sample-app.sh ${GITHUB_SHA}\"]" \
            --query 'Command.CommandId' \
            --output text)
          echo "command_id=${COMMAND_ID}" >> "$GITHUB_OUTPUT"

      - name: Wait for SSM deployment and verify result
        shell: bash
        run: |
          COMMAND_ID="${{ steps.deploy.outputs.command_id }}"
          INSTANCE_ID="${{ vars.EC2_INSTANCE_ID }}"
          for attempt in $(seq 1 60); do
            STATUS=$(aws ssm get-command-invocation \
              --region "${{ vars.AWS_REGION }}" \
              --command-id "$COMMAND_ID" \
              --instance-id "$INSTANCE_ID" \
              --query 'Status' \
              --output text 2>/dev/null || true)

            echo "SSM status: ${STATUS:-Pending}"

            case "$STATUS" in
              Success)
                aws ssm get-command-invocation \
                  --region "${{ vars.AWS_REGION }}" \
                  --command-id "$COMMAND_ID" \
                  --instance-id "$INSTANCE_ID" \
                  --query '{Status:Status,Stdout:StandardOutputContent,Stderr:StandardErrorContent}' \
                  --output json
                exit 0
                ;;
              Failed|TimedOut|Cancelled|DeliveryTimedOut|ExecutionTimedOut)
                aws ssm get-command-invocation \
                  --region "${{ vars.AWS_REGION }}" \
                  --command-id "$COMMAND_ID" \
                  --instance-id "$INSTANCE_ID" \
                  --output json || true
                exit 1
                ;;
            esac
            sleep 10
          done
          echo "Timed out waiting for SSM command result."
          exit 1
```

## 3. Important repository-specific changes
The workflow assumes:
- Backend Docker build context is `./server`.
- Frontend Docker build context is `./client`.
- Each context contains a valid Dockerfile.
- Both images are built from the same Git commit.
- Dockerfiles do not require unprovided build secrets.
- The EC2 deployment script and Compose file are installed at the documented paths.

If the repository uses different folders (for example `./backend` and `./frontend`), update the contexts. Confirm frontend build-time variables: `NEXT_PUBLIC_*` values are often embedded during the image build and cannot be supplied only at container runtime.

## 4. Action pinning
The version tags above are readable examples. For a production supply-chain posture, pin third-party GitHub Actions to reviewed full commit SHAs and update them through a controlled process.

## 5. First run
1. Commit the workflow only after the script and manual deployment have been tested.
2. Push to `main` or use **Actions → Run workflow**.
3. Watch each step.
4. Confirm the final SSM status is `Success`.
5. Verify the application using document 13.
