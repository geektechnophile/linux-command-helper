# DOCKER — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **docker** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `docker` — Description

Docker is a platform to build, run, and manage containerized applications. It supports images, containers, volumes, networks, and orchestration.

---

## 2) Global Flags Examples & Explanation

* `-D`, `--debug` : Enable debug mode

```bash
docker -D info
# Displays detailed debugging information
```

* `--config` : Specify client config directory

```bash
docker --config /home/user/.docker info
# Uses alternative config directory
```

* `-H`, `--host` : Daemon socket to connect to

```bash
docker -H unix:///var/run/docker.sock info
# Connect to specific docker host
```

* `-v`, `--version` : Show version info

```bash
docker -v
# Shows docker client version
```

* `-l`, `--log-level` : Set log level (debug, info, warn, error)

```bash
docker --log-level debug info
# Sets debug logging
```

* `--tls`, `--tlsverify` : Enable TLS and verify

```bash
docker --tlsverify --tlscacert=ca.pem info
# Connect securely to daemon
```

---

## 3) Subcommands Examples & Explanation

### Image Management

* `docker build`

```bash
docker build -t myapp:latest ./myapp
# Builds Docker image with tag myapp:latest
```

* `docker pull`

```bash
docker pull ubuntu:22.04
# Downloads image from Docker Hub
```

* `docker push`

```bash
docker push myrepo/myapp:latest
# Uploads image to registry
```

* `docker images`

```bash
docker images
# Lists local images
```

* `docker rmi`

```bash
docker rmi myapp:latest
# Removes image from local system
```

### Container Management

* `docker run`

```bash
docker run -d --name webserver -p 8080:80 nginx
# Runs container in detached mode with port mapping
```

* `docker ps`

```bash
docker ps
# Lists running containers
```

* `docker ps -a`

```bash
docker ps -a
# Lists all containers including stopped
```

* `docker stop`

```bash
docker stop webserver
# Stops a running container
```

* `docker start`

```bash
docker start webserver
# Starts a stopped container
```

* `docker restart`

```bash
docker restart webserver
# Restarts a container
```

* `docker rm`

```bash
docker rm webserver
# Removes a stopped container
```

* `docker exec`

```bash
docker exec -it webserver bash
# Runs bash inside running container
```

* `docker logs`

```bash
docker logs -f webserver
# Follows logs of a container
```

### Volume & Network

* `docker volume create`

```bash
docker volume create data_vol
# Creates named volume
```

* `docker volume ls`

```bash
docker volume ls
# Lists volumes
```

* `docker volume rm`

```bash
docker volume rm data_vol
# Removes volume
```

* `docker network create`

```bash
docker network create mynet
# Creates user-defined bridge network
```

* `docker network ls`

```bash
docker network ls
# Lists networks
```

* `docker network rm`

```bash
docker network rm mynet
# Deletes network
```

### System Commands

* `docker info`

```bash
docker info
# Displays Docker daemon info
```

* `docker version`

```bash
docker version
# Shows client and server versions
```

* `docker system df`

```bash
docker system df
# Shows disk usage of Docker
```

* `docker system prune`

```bash
docker system prune -a -f
# Cleans unused images, containers, networks
```

### Compose (if installed)

* `docker compose up`

```bash
docker compose up -d
# Starts services defined in docker-compose.yml
```

* `docker compose down`

```bash
docker compose down
# Stops and removes containers and networks
```

---

## Notes & Best Practices

* Use `--name` to assign container names.
* Map host ports to container ports carefully (`-p host:container`).
* Always remove unused images and containers with `docker system prune`.
* Use volumes for persistent data.
* Use networks for multi-container communication.
* Check logs with `docker logs -f <container>` for debugging.
* Combine `-it` for interactive terminal sessions inside containers.

---

## Sources & Verification

Derived from `docker --help` and `man docker` on Ubuntu 22.04.
