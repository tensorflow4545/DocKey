# 11 – Deployment Script

## 1. Purpose
The script runs on EC2 through SSM. It pulls the two images for a commit, recreates the Compose services, verifies health, and rolls back to the previous image tag if the new release fails.

## 2. Create the script
Create `/usr/local/sbin/deploy-sample-app.sh`:
```bash
sudo nano /usr/local/sbin/deploy-sample-app.sh
```

Paste and review:
```bash
#!/usr/bin/env bash
set -Eeuo pipefail

APP_DIR="/home/ubuntu/sampleApp"
COMPOSE_FILE="docker-compose.prod.yml"
AWS_REGION="ap-south-1"
AWS_ACCOUNT_ID="669337424214"
ECR_REPOSITORY="sample_registry"
ECR_URI="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}"
LOG_DIR="/var/log/sample-app"
LOG_FILE="${LOG_DIR}/deploy.log"
LOCK_FILE="/var/lock/sample-app-deploy.lock"
MIN_FREE_MB=2048

IMAGE_TAG="${1:-}"
if [[ ! "$IMAGE_TAG" =~ ^[a-f0-9]{40}$ ]]; then
  echo "Usage: $0 <full-40-character-git-sha>" >&2
  exit 2
fi

mkdir -p "$LOG_DIR"
touch "$LOG_FILE"
exec > >(tee -a "$LOG_FILE") 2>&1

exec 9>"$LOCK_FILE"
if ! flock -n 9; then
  echo "Another deployment is already running."
  exit 1
fi

cd "$APP_DIR"
test -f "$COMPOSE_FILE"
test -f ".env"

free_mb=$(df -Pm "$APP_DIR" | awk 'NR==2 {print $4}')
if (( free_mb < MIN_FREE_MB )); then
  echo "Insufficient free disk: ${free_mb} MB; minimum ${MIN_FREE_MB} MB."
  exit 1
fi

echo "Deployment started for ${IMAGE_TAG}"
echo "Logging in to ECR"
aws ecr get-login-password --region "$AWS_REGION" \
  | docker login --username AWS --password-stdin \
    "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

previous_tag=""
if [[ -f ".last-successful-tag" ]]; then
  previous_tag=$(cat ".last-successful-tag")
fi

export ECR_URI IMAGE_TAG
echo "Pulling images for ${IMAGE_TAG}"
docker compose --env-file .env -f "$COMPOSE_FILE" pull

deploy_tag() {
  local tag="$1"
  export IMAGE_TAG="$tag"
  docker compose --env-file .env -f "$COMPOSE_FILE" up -d --remove-orphans
}

check_health() {
  local attempt
  for attempt in $(seq 1 30); do
    if curl --fail --silent --show-error http://127.0.0.1:4000/health >/dev/null \
      && curl --fail --silent http://127.0.0.1:3000/ >/dev/null; then
      return 0
    fi
    sleep 5
  done
  return 1
}

echo "Starting new release"
if deploy_tag "$IMAGE_TAG" && check_health; then
  printf '%s' "$IMAGE_TAG" > ".last-successful-tag"
  echo
  echo "Deployment successful: ${IMAGE_TAG}"
else
  echo "New release failed health checks."
  if [[ -n "$previous_tag" ]]; then
    echo "Rolling back to ${previous_tag}"
    deploy_tag "$previous_tag"
    if check_health; then
      echo "Rollback completed successfully."
    else
      echo "CRITICAL: rollback health check failed."
    fi
  else
    echo "No previous successful tag is recorded; automatic rollback is unavailable."
  fi
  exit 1
fi

echo "Removing dangling images only"
docker image prune -f
echo "Deployment finished."
```

## 3. Review important assumptions
- The SHA must be exactly 40 lowercase hexadecimal characters.
- Both ECR tags must exist: `api-<sha>` and `web-<sha>`.
- Compose must use `${IMAGE_TAG}` in both image references.
- `curl` must be installed on EC2.
- Backend and frontend health URLs must match the real application.
- The first deployment has no recorded previous tag, so automatic rollback is unavailable.
- The script performs a controlled Compose recreate and may cause brief downtime.

## 4. Install permissions
```bash
sudo chmod 750 /usr/local/sbin/deploy-sample-app.sh
sudo chown root:root /usr/local/sbin/deploy-sample-app.sh
sudo mkdir -p /var/log/sample-app
sudo touch /var/log/sample-app/deploy.log
sudo chmod 640 /var/log/sample-app/deploy.log
```

## 5. Manual test
Only after images for a real commit SHA have been pushed:
```bash
sudo /usr/local/sbin/deploy-sample-app.sh <FULL_40_CHARACTER_GIT_SHA>
```
Then inspect:
```bash
sudo docker compose -f /home/ubuntu/sampleApp/docker-compose.prod.yml ps
sudo tail -n 100 /var/log/sample-app/deploy.log
```

## 6. Note on deployment robustness
This script records the previous successful tag, but it should be tested with the application's actual startup and health behavior before production use. Consider adding an explicit deployment timeout, image existence check, and a tested first-deployment recovery process.
