# 🧪 Practical 7: Docker Basics

## 📖 Description

Learn and practice the **fundamental Docker commands** — the building blocks of all container operations. This practical covers installing Docker, pulling images, running containers, and basic management commands.

---

## 🧠 Theory

### What is Docker?

Docker is an open-source **containerization platform** that allows developers to package applications and all their dependencies into portable, self-sufficient units called **containers**.

### Docker Architecture

```
┌─────────────────────────────────────────────┐
│              Docker Client (CLI)             │
└────────────────────┬────────────────────────┘
                     │ REST API
┌────────────────────▼────────────────────────┐
│              Docker Daemon (dockerd)         │
│                                              │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐ │
│  │ Container│  │  Images  │  │  Networks │ │
│  └──────────┘  └──────────┘  └───────────┘ │
└─────────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────┐
│              Docker Registry                 │
│          (Docker Hub / Private)              │
└─────────────────────────────────────────────┘
```

### Key Terms

| Term | Definition |
|---|---|
| **Image** | Read-only template used to create containers |
| **Container** | Running instance of an image |
| **Registry** | Repository to store and share images |
| **Dockerfile** | Script to build a custom image |
| **Volume** | Persistent storage for containers |
| **Network** | Virtual network connecting containers |

---

## 🪜 Steps to Perform

### Step 1: Verify Docker Installation

```bash
# Check Docker version
docker --version

# Check Docker info
docker info

# Check Docker Compose version
docker compose version
```

**Expected Output:**
```
Docker version 24.x.x, build xxxxxxx
```

### Step 2: Pull an Image

```bash
# Pull Nginx web server image
docker pull nginx

# Pull specific version
docker pull nginx:alpine

# Pull Ubuntu
docker pull ubuntu:22.04
```

### Step 3: List Available Images

```bash
# List all downloaded images
docker images

# List with filters
docker images nginx
```

**Expected Output:**
```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        latest    xxxxxxxx       2 weeks ago    142MB
nginx        alpine    xxxxxxxx       2 weeks ago    23.5MB
ubuntu       22.04     xxxxxxxx       3 weeks ago    77.8MB
```

### Step 4: Run a Container

```bash
# Run Nginx in detached mode on port 8080
docker run -d -p 8080:80 --name my-nginx nginx

# Verify it's running
curl http://localhost:8080
```

### Step 5: List Running Containers

```bash
# Show running containers
docker ps

# Show ALL containers (including stopped)
docker ps -a
```

### Step 6: View Container Logs

```bash
# View logs
docker logs my-nginx

# Follow logs in real-time
docker logs -f my-nginx
```

### Step 7: Execute Commands Inside Container

```bash
# Open bash shell inside container
docker exec -it my-nginx /bin/bash

# Run a single command
docker exec my-nginx nginx -v
```

### Step 8: Stop and Remove Container

```bash
# Stop running container
docker stop my-nginx

# Remove container
docker rm my-nginx

# Force remove running container
docker rm -f my-nginx
```

### Step 9: Remove Images

```bash
# Remove a specific image
docker rmi nginx:alpine

# Remove all unused images
docker image prune -a
```

### Step 10: Run Interactive Container

```bash
# Run Ubuntu interactively
docker run -it ubuntu:22.04 /bin/bash

# Inside container:
ls
cat /etc/os-release
exit
```

---

## 📋 Docker Command Reference Cheat Sheet

### Container Commands

| Command | Description |
|---|---|
| `docker run <image>` | Create and start a container |
| `docker run -d <image>` | Run in background (detached) |
| `docker run -it <image>` | Run interactively |
| `docker run -p 8080:80 <image>` | Map host:container port |
| `docker run --name myapp <image>` | Assign a name |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop <id/name>` | Stop a container |
| `docker start <id/name>` | Start a stopped container |
| `docker restart <id/name>` | Restart a container |
| `docker rm <id/name>` | Remove a container |
| `docker logs <id/name>` | View container logs |
| `docker exec -it <id> bash` | Shell into container |

### Image Commands

| Command | Description |
|---|---|
| `docker pull <image>` | Download image |
| `docker images` | List local images |
| `docker rmi <image>` | Remove image |
| `docker build -t name .` | Build from Dockerfile |
| `docker tag img user/img` | Tag an image |
| `docker push user/img` | Push to Docker Hub |

### System Commands

| Command | Description |
|---|---|
| `docker info` | System-wide info |
| `docker stats` | Live resource usage |
| `docker system prune` | Remove unused resources |
| `docker system df` | Show disk usage |

---

## 🎯 Outcome

- ✅ Docker installed and verified
- ✅ Images pulled from Docker Hub
- ✅ Containers running on specified ports
- ✅ Container lifecycle management mastered

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
