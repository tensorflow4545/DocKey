# 15 – Rollback Procedure

## 1. Purpose
Rollback redeploys the previously successful frontend/backend image pair if a new release causes application failure.

## 2. Confirm the last successful release
On EC2:
```bash
cd /home/ubuntu/Sample App
cat .last-successful-tag
```
The file contains the last tag recorded by the deployment script after successful health checks.

## 3. Manual rollback
Run the deployment script with the previous known-good full Git SHA:
```bash
sudo /usr/local/sbin/deploy-sample-app.sh <PREVIOUS_FULL_40_CHARACTER_SHA>
```
The script treats the currently recorded tag as the previous tag and attempts rollback if the requested release fails.

For a deliberate rollback, note that a successful rollback updates `.last-successful-tag` to the rollback SHA.

## 4. Verify after rollback
```bash
sudo docker compose \
  -f /home/ubuntu/Sample App/docker-compose.prod.yml ps
curl -i http://127.0.0.1:4000/health
curl -i http://127.0.0.1:3000/
sudo tail -n 100 /var/log/sample-app/deploy.log
```
Then verify the public domain through HTTPS.

## 5. If automatic rollback fails
1. Do not repeatedly redeploy without inspecting logs.
2. Check container status and logs.
3. Check whether the previous image tags still exist in ECR.
4. Check environment file changes and database compatibility.
5. Restore the previous known-good application version using the deployment script or an approved recovery procedure.

## 6. Database caution
Rolling back application containers does not roll back MongoDB schema/data changes. Use backward-compatible database migrations and a separate database backup/restore plan. Never assume application rollback reverses data changes.
