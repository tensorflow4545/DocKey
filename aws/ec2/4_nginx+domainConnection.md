# Step-4 Connecting your instance with domain

## In this doc we will be looking into steps to connect you instance with DNS and also create the nginx reverse proxy, and also generate ssl certificate for the domain.

### Step-1 Configure DNS

If you are setting up the base domain then use this configuration

type.                value               ttl
CNAME               ec2 public ip       1/2 hrs

On your DNS provider create and A record.This is for the subdomain configuration.

type.      Name            value               ttl
A          Appname         ec2 public ip       1/2 hrs

### Step-2 Verify dns from ec2

```bash
dig +short domain.com
```

if dig is ot installed then use

```bash
getent hosts domain.com
```

### Step-3 Create nginx configuration

```bash
sudo nano sudo nano /etc/nginx/sites-available/domain.com
```

use this configuration for nginx

```bash
server {
    listen 80;
    listen [::]:80;

    server_name domain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For
            $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_domain;
        proxy_set_header Connection "domain";

        proxy_read_timeout 300s;
        proxy_connect_timeout 60s;
        proxy_send_timeout 300s;
    }
}
```

### Step-4 Enable the nginx configuration

```bash
sudo ln -s \
/etc/nginx/sites-available/domain.com \
/etc/nginx/sites-enabled/domain.com
```

### Step-5 Remove the default nginx configuration

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

### Step-6 Validate nginx

```bash
sudo nginx -t
```

### Step-6 Reload nginx

```bash
sudo systemctl reload nginx
```

### Step-7 Verify the http

```bash
curl -I http://domain.com
```

### Step-8 Install ssl using certbot

```bash
sudo certbot --nginx -d domain.com
#this will ask for you to add email address-if you want alert in case of expiry of the ssl certificate then add email
```

ssl without email
```bash
sudo certbot --nginx \
  -d domain.com \
  --register-unsafely-without-email \
  --agree-tos
```

### Step-9 Verify SSL

```bash
sudo certbot certificate
```

### Step-10 Test HTTPS

```bash
curl -I https://domain.com
```

### Step-11 Check renewal

```bash
sudo certbot renew --dry-run
```

### Step-12 Production verfications

- Application Health

```bash
echo "===== DOCKER CONTAINERS ====="
docker ps

echo
echo "===== APPLICATION LOGS ====="
docker logs --tail 100 my-application

echo
echo "===== LOCAL APPLICATION ====="
curl -I http://127.0.0.1:3000

echo
echo "===== DOMAIN HTTP ====="
curl -I http://domain.com

echo
echo "===== DOMAIN HTTPS ====="
curl -I https://domain.com
```

- Nginx verification

```bash
sudo nginx -t

sudo systemctl status nginx --no-pager

sudo tail -n 100 /var/log/nginx/error.log

sudo tail -n 100 /var/log/nginx/access.log
```

- Server Resource verification

```bash
echo "===== DISK SPACE ====="
df -h

echo
echo "===== MEMORY ====="
free -h

echo
echo "===== SWAP ====="
swapon --show

echo
echo "===== DOCKER DISK USAGE ====="
docker system df

echo
echo "===== DOCKER CONTAINERS ====="
docker ps -a
```

