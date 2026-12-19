# 09 – EC2 Deployment Preparation

## 1. Purpose
Prepare the single Ubuntu EC2 instance to receive deployments.

## 2. Connect and identify the host
```bash
hostname
lsb_release -a
df -h
free -h
```
Confirm this is the intended instance and check that the root filesystem has adequate free space.

## 3. Install required packages only
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg git
```
Install Docker Engine and the Compose plugin using the current official Docker Ubuntu repository instructions. Then verify:
```bash
docker --version
docker compose version
sudo systemctl status docker
```

## 4. Create application directory
```bash
sudo mkdir -p /home/ubuntu/sampleApp
sudo chown -R ubuntu:ubuntu /home/ubuntu/sampleApp
sudo chmod 755 /home/ubuntu/sampleApp
```

## 5. Create environment file
Create the production environment file using the application's actual required variable names:
```bash
sudo -u ubuntu nano /home/ubuntu/sampleApp/.env
```
Set restrictive permissions:
```bash
sudo chown ubuntu:ubuntu /home/ubuntu/sampleApp/.env
sudo chmod 600 /home/ubuntu/sampleApp/.env
```
Do not copy placeholder values into production. Populate MongoDB Atlas URI and all application secrets through the approved secure process.

## 6. Verify ECR access from EC2
```bash
aws ecr get-login-password --region ap-south-1 \
  | sudo docker login --username AWS --password-stdin \
    669337424214.dkr.ecr.ap-south-1.amazonaws.com
```
If AWS CLI is not installed, install AWS CLI v2 or use another approved ECR authentication method. The instance role must provide pull permissions.

## 7. Verify network and ports
The application should normally bind its frontend/backend ports to localhost and expose public traffic through Nginx. Confirm the real app ports before writing Compose or Nginx configuration:
```bash
sudo ss -lntp
```
Do not expose application ports publicly in the EC2 security group when Nginx is the public entry point.

## 8. Permissions for deployment script
The deployment script will be installed under `/usr/local/sbin` and run through SSM as root. The application directory and `.env` must remain accessible to Docker, while secrets should not be world-readable.
