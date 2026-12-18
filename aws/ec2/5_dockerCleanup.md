# Step-5 Docker clean up

## This doc will cover commands to cleanup the docker in case of disk issue, this is not mandatory step in every deployment, but we should perform this cleanup after regular interval of time if it is manual deployment, and in case of ci/cd it should contain provision of dics cleanup. All cleanup commands mentioned are attached with filters so that active and under use data is not getting cleaned up.

### Step-1 Check docker disk usage command

```bash
docker system df
```

```bash
docker system df -v
```

### Step-2 Remove unused resources

- Remove unused containers

```bash
docker container prune -f
```

- Remove unused network

```bash
docker network prune -f
```

- Remove build cache

```bash
docker builder prune -af
```

- Remove all unused images

```bash
docker image prune -f
```

- Full environment reset

```bash
docker system prune -a --volumes
```

- Remove a particular container

```bash
sudo docker rm CONTAINER_ID
```

- Force remove a running container

```bash
sudo docker rm -f CONTAINER_ID
```

- Remove particular image

```bash
sudo socker rmi IMAGE_ID
```

- Force remove an image

```bash
sudo docker rmi -f IMAGE_ID
```

## Filters for cleanup commands

- Select resources created before a specific duration/time

```bash
until
# until=24h - resourced created before 24 hrs
```

- Select resources with certain labels

```bash
label
# label=environment=staging - resource with environment label as staging
```

- Select resource not with that label
```bash
lable!=
# label!=keep - resource not with label keep
```

- Select dangling image - a dangling image just means that you've created the new build of the image, but it wasn't given a new name. So the old images you have becomes the "dangling image". Those old image are the ones that are untagged and displays "<none>" on its name when you run docker images.

```bash
dangling
# dangling = true
```

- Select images matching a name/tag pattern

```bash
reference
# reference = nginx:*
```

- Select images created before another image

```bash
before
# before=nginx:latest
```

- Select images created after another image

```bash
since
# since=nginx:latest
```

- Select containers matching a name pattern

```bash
name
# name=assessment
```

- Select containers by status

```bash
status
# status=exited
```

- Select containers associated with a volume

```bash
volume
# volume=redis-data
```

- Select containers associated with a network

```bash
network
# network=app-network
```