# 13 – Deployment Verification

## 1. Verify GitHub Actions
Confirm:
- OIDC credential configuration succeeded.
- ECR login succeeded.
- Both image builds succeeded.
- Both images were pushed with the expected commit SHA.
- SSM command was sent to the correct EC2 instance.
- SSM invocation status is `Success`.

A green workflow alone is not a complete application verification. Perform the host and application checks below.

## 2. Verify ECR images
```bash
aws ecr describe-images \
  --region ap-south-1 \
  --repository-name sample_registry \
  --image-ids imageTag=api-<FULL_SHA> imageTag=web-<FULL_SHA>
```

## 3. Verify containers on EC2
```bash
sudo docker ps
sudo docker compose \
  -f /home/ubuntu/Sample App/docker-compose.prod.yml \
  ps
```

## 4. Verify health endpoints
```bash
curl -i http://127.0.0.1:4000/health
curl -i http://127.0.0.1:3000/
```
Expected: backend health returns HTTP 200 and frontend returns the application's expected success response. If the frontend route is not `/`, use the correct route.

## 5. Verify Nginx
```bash
sudo nginx -t
sudo systemctl status nginx --no-pager
curl -I https://<APPLICATION_DOMAIN>
```
Check that Nginx routes to the correct local ports and that HTTPS certificate validation succeeds.

## 6. Inspect logs
```bash
sudo tail -n 150 /var/log/sample-app/deploy.log
sudo docker logs --tail=100 <BACKEND_CONTAINER_NAME>
sudo docker logs --tail=100 <FRONTEND_CONTAINER_NAME>
```

## 7. Verify disk usage
```bash
df -h
sudo docker system df
sudo du -sh /var/lib/docker 2>/dev/null
```

## 8. Release record
Record:
- Git commit SHA
- Deployment date/time
- ECR image tags
- GitHub Actions run URL
- SSM command ID
- Health-check result
- Person approving the release, if applicable
