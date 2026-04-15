# 🧪 Practical 12: Image Registry (Docker Hub)

## 📖 Description

Learn to **push and pull Docker images** to/from **Docker Hub** (the official public image registry). This is essential for sharing images, CI/CD pipelines, and deploying to production servers.

---

## 🧠 Theory

### What is an Image Registry?

An image registry is a **centralized storage and distribution system** for Docker images. Think of it like GitHub, but for container images instead of code.

| Registry | Type | URL |
|---|---|---|
| **Docker Hub** | Public (default) | hub.docker.com |
| **GitHub Container Registry** | Public/Private | ghcr.io |
| **AWS ECR** | Private (AWS) | *.ecr.amazonaws.com |
| **Google Artifact Registry** | Private (GCP) | *.pkg.dev |
| **Azure Container Registry** | Private (Azure) | *.azurecr.io |
| **Self-hosted** | Private | Your own server |

### Docker Hub Structure

```
docker.io / username / repository : tag
    │          │            │         │
    │          │            │         └── Version label (latest, v1.0, etc.)
    │          │            └── Image name
    │          └── Your Docker Hub username
    └── Registry (docker.io is default)

Example: docker.io/siddhant766/myapp:v1.0
```

### Image Tagging Strategy

| Tag | Usage |
|---|---|
| `latest` | Most recent version (default) |
| `v1.0.0` | Semantic versioning |
| `1.0-alpine` | Version + variant |
| `dev`, `staging`, `prod` | Environment-based |
| `git-abc1234` | Git commit SHA (for CI/CD) |

---

## 📁 Project Structure

```
Practical12-Image-Registry-DockerHub/
├── app/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
└── README.md
```

---

## 🪜 Steps to Perform

### Step 1: Create a Docker Hub Account

1. Visit **https://hub.docker.com**
2. Click **"Sign Up"**
3. Create account with username (e.g., `siddhant766`)
4. Verify email

---

### Step 2: Create Sample Application

#### `app/app.js`

```js
const http = require('http');
const os = require('os');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    app: 'DevOps Practical App',
    version: process.env.APP_VERSION || '1.0.0',
    author: 'Siddhant Patel',
    university: 'LPU',
    hostname: os.hostname(),
    timestamp: new Date().toISOString()
  }, null, 2));
});

server.listen(3000, () => {
  console.log('🚀 App v1.0.0 running on port 3000');
});
```

#### `app/Dockerfile`

```dockerfile
FROM node:18-alpine

LABEL maintainer="Siddhant Patel <siddhant@lpu.in>"
LABEL version="1.0.0"
LABEL description="DevOps Practical App - LPU INT1332"

WORKDIR /app

COPY package*.json ./
RUN npm install --production 2>/dev/null || true

COPY . .

ENV APP_VERSION=1.0.0
ENV NODE_ENV=production

EXPOSE 3000

CMD ["node", "app.js"]
```

---

### Step 3: Build the Image Locally

```bash
cd app

# Build image with your Docker Hub username
docker build -t siddhant766/devops-practical:v1.0 .

# Also tag as latest
docker tag siddhant766/devops-practical:v1.0 siddhant766/devops-practical:latest

# Verify image was created
docker images siddhant766/devops-practical
```

**Expected Output:**
```
REPOSITORY                      TAG       IMAGE ID       SIZE
siddhant766/devops-practical    v1.0      abc12345       85.3MB
siddhant766/devops-practical    latest    abc12345       85.3MB
```

---

### Step 4: Test Locally Before Pushing

```bash
# Run the image locally
docker run -d -p 3000:3000 --name test-app siddhant766/devops-practical:v1.0

# Test
curl http://localhost:3000

# Check output
docker logs test-app

# Cleanup
docker rm -f test-app
```

---

### Step 5: Login to Docker Hub

```bash
# Login via CLI
docker login

# Enter your credentials:
# Username: siddhant766
# Password: <your-password>

# Or login with token (more secure, for CI/CD)
echo $DOCKER_TOKEN | docker login -u siddhant766 --password-stdin
```

**Expected Output:**
```
Login Succeeded
```

---

### Step 6: Push Image to Docker Hub

```bash
# Push version tag
docker push siddhant766/devops-practical:v1.0

# Push latest tag
docker push siddhant766/devops-practical:latest
```

**Expected Output:**
```
The push refers to repository [docker.io/siddhant766/devops-practical]
v1.0: digest: sha256:xxxx size: 1234
latest: digest: sha256:xxxx size: 1234
```

---

### Step 7: Pull Image on Another Machine

```bash
# Remove local image first (to test pulling)
docker rmi siddhant766/devops-practical:v1.0
docker rmi siddhant766/devops-practical:latest

# Pull from Docker Hub
docker pull siddhant766/devops-practical:v1.0

# Run pulled image
docker run -d -p 3000:3000 siddhant766/devops-practical:v1.0
```

---

### Step 8: Docker Hub Automated Build (Bonus)

Add this to your GitHub Actions workflow (`.github/workflows/docker.yml`):

```yaml
name: Build and Push to Docker Hub

on:
  push:
    branches: [main]

jobs:
  build-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Build and Push
        uses: docker/build-push-action@v4
        with:
          context: ./app
          push: true
          tags: |
            siddhant766/devops-practical:latest
            siddhant766/devops-practical:${{ github.sha }}
```

---

## 🔧 Registry Commands Cheat Sheet

```bash
# Login
docker login
docker login ghcr.io          # GitHub Container Registry

# Tag image for registry
docker tag local-image:tag username/repository:tag

# Push to Docker Hub
docker push username/repository:tag

# Pull from Docker Hub
docker pull username/repository:tag

# Search Docker Hub
docker search nginx

# View image details from registry (without pulling)
docker manifest inspect nginx:alpine

# Logout
docker logout
```

---

## 📊 Push vs Pull Workflow

```
Developer Machine              Docker Hub               Production Server
      │                            │                           │
      │ docker build -t img .      │                           │
      │─────────────────────────▶  │                           │
      │                            │                           │
      │ docker push img            │                           │
      │───────────────────────────▶│                           │
      │                            │                           │
      │                            │    docker pull img        │
      │                            │◀──────────────────────────│
      │                            │                           │
      │                            │    docker run img         │
      │                            │                           │──▶ Running!
```

---

## 🎯 Outcome

- ✅ Custom Docker image built locally
- ✅ Image pushed to Docker Hub successfully
- ✅ Image pulled and run on a simulated "new machine"
- ✅ Docker Hub image sharing workflow mastered

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
