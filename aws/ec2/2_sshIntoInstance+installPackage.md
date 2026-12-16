# Step-2 SSH Into instance

## In this doc we will go through steps to connect to your ec2 server where we use ssh to your server, at instance creation we give permission to SSH from any ip, we would use the pem file that we downloaded at the time of instance creation , open terminal and you should be in the same directory where we have kept the pem file in your local system.

### Step-1-Change file permission to restrict the pem file to access

```bash
   chmod 400 my-ec2-key.pem
```

### Step-2-Connect to your instance

```bash
   ssh -i my-ec2-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

### Step-3-Ubuntu Setup

- Installs your latest package instance for the ubuntu server

```bash
   sudo apt update && sudo apt upgrade -y
```

### Step-4-Command to setup timezone of india-not a mandatory step

```bash
   sudo timedatectl set-timezone Asia/Kolkata`
   timedatectl
```

### Step-5-Install Git on ubuntu

```bash
   sudo apt install -y git
```

### Step-6-Check version of git installation

```bash
   git --version
```

### Step-7-Configure your git credentials if you are not using fine grain token to login into the github

```bash
   git config --global user.name "Your Name"
```

```bash
   git config --global user.email "your-email@example.com"
```

### Step-8-Check Configuration

```bash
   git config --global --list
```

### Step-9-Docker Engine Installation

- Install dependencies 

```bash
   sudo apt install -y ca-certificates curl
```

- Create Docker Keyring

```bash
   sudo install -m 0755 -d /etc/apt/keyrings
```

- Download Docker's signing key

```bash
   sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
    -o /etc/apt/keyrings/docker.asc
```

- Set permissions

```bash 
   sudo chmod a+r /etc/apt/keyrings/docker.asc
```

- Add docker repository

```bash
  echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null 
```

- Install Docker and Docker compose plugin

```bash
   sudo apt update

   sudo apt install -y \
     docker-ce \
     docker-ce-cli \
     containerd.io \
     docker-buildx-plugin \
     docker-compose-plugin
```

- Start and enable docker 

```bash
   sudo systemctl enable docker
   sudo systemctl start docker
```

- Add docker to user group for ubuntu, so we do not have to always run command with sudo

```bash
   sudo usermod -aG docker ubuntu
```

- Apply group memebership

```bash
   newgrp docker
```

- Verify docker and docker compose installation

```bash
   docker --version
   docker compose version
```

- Test Docker- if you want to test the docker by pulling image, use hello world image.

```bash
   docker run hello world
```

- Configure Docker to start automatically- In case of instance shutdown/ Ubuntu bootup docker does not auto re-starts

```bash
   sudo systemctl enable docker
   sudo systemctl enable containerd
```

- Verify the docker run

```bash
   sudo systemctl status docker --no-pager
```

### Step-10-Nginx installation-For reverse proxy

- Install nginx

```bash
   sudo apt install -y nginx
```

- Enable and start nginx

```bash
   sudo systemctl enable nginx
   sudo systemctl start nginx
```

- Verify Nginx run

```bash
   sudo systemctl status nginx --no-pager
```

### Step-11-certbot installtion to generate ssl certificate

- Install certbot

```bash
   sudo apt install -y certbot python3-certbot-nginx
```

- Verify certbot installation

```bash
   certbot --version
```

