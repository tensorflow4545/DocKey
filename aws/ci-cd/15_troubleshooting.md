# 16 – Troubleshooting

## 1. GitHub OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity
**Likely causes**
- OIDC provider missing or incorrect.
- `aud` does not equal `sts.amazonaws.com`.
- `sub` does not match repository, branch, or GitHub Environment.
- Workflow lacks `id-token: write`.

**Checks**
```bash
aws iam get-role --role-name GitHubActions-ECRPush-Sample-App
```
Compare the trust policy with the actual GitHub repository and workflow trigger.

## 2. ECR push: AccessDenied
Check that the GitHub role has `ecr:GetAuthorizationToken` on `*` and the required upload actions scoped to the correct repository ARN.

## 3. EC2 ECR pull: AccessDenied
Check:
- The EC2 instance profile is attached.
- The role has `ecr:GetAuthorizationToken`.
- Pull actions are scoped to the correct repository.
- The image tag exists in ECR.
- The region and account ID are correct.

## 4. SSM instance is not Online
Check:
```bash
snap services amazon-ssm-agent
sudo systemctl status amazon-ssm-agent
```
Only one of these service-management methods may apply. Also check instance profile permissions, outbound HTTPS, DNS, NAT/VPC endpoints, and SSM Agent logs.

## 5. SSM SendCommand AccessDenied
Check:
- GitHub role trust policy and attached SSM policy.
- Exact instance ID and region.
- `AWS-RunShellScript` document access.
- `ssm:DescribeInstanceInformation` permission if workflow or preflight uses it.
- `ssm:GetCommandInvocation` and related status-read permissions.

## 6. SSM command failed
Get command output:
```bash
aws ssm get-command-invocation \
  --region ap-south-1 \
  --command-id <COMMAND_ID> \
  --instance-id <EC2_INSTANCE_ID>
```
On EC2 inspect:
```bash
sudo tail -n 200 /var/log/sample-app/deploy.log
```

## 7. Docker Compose cannot pull image
Check:
```bash
sudo docker login 669337424214.dkr.ecr.ap-south-1.amazonaws.com
sudo docker compose -f /home/ubuntu/Sample App/docker-compose.prod.yml config
```
Confirm image tag names and `${IMAGE_TAG}` substitution.

## 8. Backend health check fails
Check:
```bash
sudo docker ps -a
sudo docker logs --tail=200 <BACKEND_CONTAINER_NAME>
curl -i http://127.0.0.1:4000/health
```
Confirm the backend actually listens on port 4000 and exposes `/health`.

## 9. Frontend health check fails
Check:
```bash
sudo docker logs --tail=200 <FRONTEND_CONTAINER_NAME>
curl -i http://127.0.0.1:3000/
```
Check runtime environment, build-time `NEXT_PUBLIC_*` variables, API URL, and frontend startup command.

## 10. Nginx returns 502 or 404
Check:
```bash
sudo nginx -t
sudo systemctl status nginx --no-pager
sudo tail -n 100 /var/log/nginx/error.log
sudo ss -lntp
```
A 502 commonly indicates the upstream is unavailable or the proxy port is wrong. A 404 may mean the request path is not routed to the intended upstream.

## 11. Disk full
Check:
```bash
df -h
sudo docker system df
sudo du -xhd1 /var/lib/docker 2>/dev/null | sort -h
```
Use document 14. Do not prune volumes blindly.

## 12. Deployment succeeds but application is broken
A successful SSM status only proves the script exited successfully. Confirm application endpoints, logs, Nginx, and a real user flow. Improve health checks if they do not detect the failure mode.
