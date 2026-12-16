# Step-3 Cloning the repo and creating docker build

### In this doc we will see how we can clone a repo into ec2 instance and write docker file.We are taking nextjs application into account for this application, where we will be writing docker file for it,we will also cover commands for image build,container , and testing the container health.

### Step-1 Create directory for the repo

```bash
mkdir -p /{folder_name}
```

```bash
cd {folder_name}
```

### Step-2 Clone git hub repository

```bash
git clone {github_link-you can use https/ssh as per the git configuration on your ec2 instance}
```

### Step-3 Check branch details

```bash
git branch
git status
ls -la
#to switch to your branch use:
git checkout <branch_name>
```

### Step-4 Create environment variable

```bash
nano .env.production
#the name of the env file will depend on the docker file configuration for env that you have set, for production try setting .env.production
#After writing the environment variable to save it click 
# ctrl+o
# ctrl+x
```

### Step-5 Make sure we have added .env to the gitignore - if this check fails then you doomed, at this point should you question your life choices? No No No, you should question your iq.

```bash
grep -qxF '.env' .gitignore || echo '.env' >> .gitignore
```


### Step-8 Configure Next.js

In next.config.ts or next.config.js, configure:

```typescript
const nextConfig = {
  output: "standalone",
};

export default nextConfig;
```

### Step-7 Dockerfile configuration

- Create docker file- this should be done in your application root, now application root is the root of your repo, not root of your ec2 instance root.Check your directory before writing this

```bash
nano Dockerfile
```

- Use this configuration - this configuration supports one port listening only, our old lord , port:3000

```bash

# ======================================
# STAGE 1: Dependencies
# ======================================
FROM node:22-alpine AS deps

WORKDIR /app

COPY package*.json ./

RUN npm ci


# ======================================
# STAGE 2: Build Application
# ======================================
FROM node:22-alpine AS builder

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules

COPY . .

ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build


# ======================================
# STAGE 3: Production Runtime
# ======================================
FROM node:22-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

RUN addgroup --system --gid 1001 nodejs \
    && adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public

COPY --from=builder --chown=nextjs:nodejs \
    /app/.next/standalone ./

COPY --from=builder --chown=nextjs:nodejs \
    /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

CMD ["node", "server.js"]
```

- Create dockerignore

```bash
   nano .dockerignore
```

- Use this configuration for docker ignore

```bash
node_modules
.next
.git
.github
.env
.env.*
!.env.example
npm-debug.log
Dockerfile*
docker-compose*
README.md
coverage
dist
```

- Forgot how to save and close file after write?

```bash 
ctrl+o
ctrl+x
```

- Write docker-compose.yml

```bash
nano docker-compose.yml
```

- Use this configuration for docker-compose.yml

```yaml

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile

    container_name: my-application

    restart: unless-stopped

    env_file:
      - .env

    environment:
      NODE_ENV: production
      PORT: 3000
      HOSTNAME: 0.0.0.0

    ports:
      - "127.0.0.1:3000:3000"

    init: true

    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

- Validate docker

```bash
docker compose config
```

- Build image

```bash
docker compose build
```

- Start the container

```bash
docker compose up -d
```

- Check running container

```bash
docker ps
```

- Check logs of the container

```bash
docker logs --tail 100 my-application
### so you application name would not be my-application , so please replace the name here in the command, and stop copying the commands blindly.
```

- Check application locally

```bash
curl -I http://127.0.0.1:3000
```

This is end of docs for creating docker container, if you reached till this point, then great, before moving forward what are the steps to write a file and save+close it?
 


