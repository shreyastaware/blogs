---
title: "Docker Commands to make your LIFE a BREEZE!"
datePublished: Sat Nov 01 2025 16:23:47 GMT+0000 (Coordinated Universal Time)
cuid: cmhghryym000002lb6g6ngrc0
slug: docker-commands-to-make-your-life-a-breeze
cover: https://cdn.hashnode.com/res/hashnode/image/stock/unsplash/jLwVAUtLOAQ/upload/307520018209f8ba45986a69445bac4a.jpeg
tags: docker, cheatsheet, containers

---

Often times as a developer, you need to wrap your code in an isolated environment, so that you can test it on someone else’s computer or deploy it on cloud.

That is when you need [Docker](https://www.docker.com/).

In this article, you’ll find common commands you would need while testing and deploying applications.

Refer to this article as a quick reference guide for commands you'll need to look up regularly.

### Build a docker container

```bash
docker build -t <image_name> .
```

Key thing to note here is that a docker container runs in isolation to the rest of the operating system it is built on, but, it does need the same architecture in the operating system as a base to be rebuilt on.

So, for example, if a docker container was built on the x86 architecture pc, it would need any computer with a variant of this architecture to rebuild it. It would not work on the ***AArch64 architecture*** in the macOS mX series***.***

You can also specify the operating system corresponding to how the image should be built:

```bash
docker build --platform=linux/amd64 -t <image_name> .
```

### Running the docker container

```bash
docker run --name <container_name> <image_name>
```

In the above command, **slt-container** is the name of the docker container which contains the docker image **slc-vnc-test**.

### Checking running containers

```bash
docker ps
```

### Checking stopped containers or container ID or name

```bash
docker ps -a
```

### Checking Logs using Container Name or ID

```bash
docker logs <container_name>
```

### Stopping a Docker Container

```bash
docker stop <container_name>
```

### Deleting a Docker Container

```bash
docker rm <container_name>
```

### Remove Unnecessary Space occupied by the container (Cache) after deleting the Docker Container

```bash
docker system prune -a
docker builder prune --all
```

### List Docker Images

```bash
docker images
```

### Delete a Docker Image

```bash
docker rmi <image_name>
```

### Remove all unused images

```bash
docker image prune
```

And that is it, you can now deploy your application which contains the DockerFile and your application code to any cloud provider.

Also, if you need more commands, feel free to refer to the official docker documentation [here](https://docs.docker.com/), or the CLI CheatSheet linked [here](https://docs.docker.com/get-started/docker_cheatsheet.pdf).

Happy Deployment!

Until next time,

Shreyas