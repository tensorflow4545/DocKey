# 10 – Docker Compose Configuration

## 1. Purpose
Docker Compose defines the frontend and backend containers on the single EC2 instance.

## 2. Confirm application details first
Before using this template, confirm:
- Actual ECR image paths and tag prefixes.
- Backend and frontend container ports.
- Required environment variables and whether the frontend needs build-time variables.
- Backend health endpoint.
- Whether frontend calls backend through Nginx, an internal Docker network, or a public API URL.

The example below assumes backend listens on container port `4000`, frontend on `3000`, and backend health is `/health`.

## 3. Create compose file
Save as `/home/ubuntu/sampleApp/docker-compose.prod.yml`:
```yaml
services:
  server:
    image: ${ECR_URI}:api-${IMAGE_TAG}
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "127.0.0.1:4000:4000"
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O- http://127.0.0.1:4000/health >/dev/null || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5
      start_period: 30s

  client:
    image: ${ECR_URI}:web-${IMAGE_TAG}
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "127.0.0.1:3000:3000"
    depends_on:
      server:
        condition: service_healthy
```
This example assumes both images use the same commit SHA suffix, for example `api-<sha>` and `web-<sha>`. If the Docker images do not contain `wget`, use an available health-check binary or perform health checks from the host instead.

## 4. Validate Compose
```bash
cd /home/ubuntu/sampleApp
sudo docker compose --env-file .env config
```
Note: `IMAGE_TAG` is supplied by the deployment script. Compose validation may require setting it:
```bash
IMAGE_TAG=<full-git-sha> \
ECR_URI=669337424214.dkr.ecr.ap-south-1.amazonaws.com/sample_registry \
sudo -E docker compose --env-file .env -f docker-compose.prod.yml config
```

## 5. Nginx routing
Nginx should proxy the public frontend domain to `http://127.0.0.1:3000`. If the backend is exposed under `/api/`, configure the appropriate location to proxy to `http://127.0.0.1:4000` and preserve the path expected by the backend.

Test after any Nginx change:
```bash
sudo nginx -t
sudo systemctl reload nginx
```
Do not replace a working production Nginx configuration without first backing it up.
