# Docker Task: Install Docker and Explore Commands

Done on an Ubuntu 24.04 VM (Oracle VirtualBox).

## Install
Docker Engine was installed from Docker's official apt repository (`install-docker.sh`). It was verified with `docker run hello-world`.

![hello-world](screenshots/01-hello-world.png)

## Images
`docker pull nginx`, `docker pull alpine`, `docker images`, `docker history alpine`

![images](screenshots/02-images.png)

## Containers
`docker run -d --name web -p 8085:80 nginx`, `docker ps`, `docker logs`, `docker exec`, `docker stop`, `docker ps -a`

![containers](screenshots/03-containers.png)

## Volumes
`docker volume create/ls/inspect`. Data written by one container was read by another, so it persists.

![volumes](screenshots/04-volumes.png)

## Networks
`docker network create/ls/inspect`. A container on the user-defined network `mynet` was pinged by name.

![networks](screenshots/05-networks.png)

## Cleanup
`docker rm -f web app1`, `docker network rm mynet`, `docker volume rm mydata`
