# 🧪 Practical 6: Docker Image Optimization

## 📖 Description

Reduce Docker image size dramatically and improve build performance using **multi-stage builds**, **Alpine base images**, **layer caching**, and production-only dependency installation.

---

## 🧠 Theory

### Why Optimize Docker Images?

| Problem | Solution |
|---|---|
| Large image = slow push/pull | Use Alpine base images |
| Dev dependencies in prod | Install only `--production` deps |
| Slow rebuilds | Optimize Dockerfile layer order |
| Huge final image | Multi-stage builds |

### Optimization Techniques

#### 1. Multi-Stage Builds
Build the application in one stage and copy only the compiled output into a minimal runtime image.

```dockerfile
# Stage 1: Build (heavy)
FROM node:18 AS builder
# ... build steps ...

# Stage 2: Run (minimal)
FROM node:18-alpine
COPY --from=builder /app/dist ./dist
```

#### 2. Alpine Images
Alpine Linux is a minimal Linux distribution (~5MB vs ~900MB for full Ubuntu).

| Base Image | Size |
|---|---|
| `ubuntu:latest` | ~77 MB |
| `node:18` | ~950 MB |
| `node:18-slim` | ~245 MB |
| `node:18-alpine` | ~110 MB |

#### 3. `.dockerignore` File
Like `.gitignore` but for Docker — prevents unnecessary files from entering the build context.

#### 4. Layer Caching
Docker caches each instruction layer. Put frequently changing files (source code) AFTER rarely changing instructions (package installs) for faster rebuilds.

---

## 📁 Project Structure

```
Practical6-Docker-Image-Optimization/
├── app/
│   ├── app.js
│   └── package.json
├── Dockerfile.unoptimized     ← Before optimization
├── Dockerfile.optimized       ← After optimization
├── .dockerignore
├── docker-compose.yml
└── README.md
```

---

## 🪜 Steps to Perform

### Step 1: Unoptimized Dockerfile (Before)

```dockerfile
# ❌ BAD: Large base image with dev dependencies
FROM node:18

WORKDIR /app

COPY . .

RUN npm install

EXPOSE 3000

CMD ["node", "app.js"]
```

**Result:** ~950MB image

---

### Step 2: Create `.dockerignore`

```dockerignore
# Exclude these from build context
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
*.test.js
coverage/
.dockerignore
Dockerfile*
```

### Step 3: Optimized Dockerfile (After)

```dockerfile
# ✅ GOOD: Multi-stage build with Alpine

# Stage 1: Install dependencies (build stage)
FROM node:18-alpine AS dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Runtime (minimal final image)
FROM node:18-alpine AS runtime
WORKDIR /app

# Create non-root user for security
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy only what's needed
COPY --from=dependencies /app/node_modules ./node_modules
COPY app.js ./

# Switch to non-root user
USER appuser

EXPOSE 3000
CMD ["node", "app.js"]
```

**Result:** ~110MB image — **90% size reduction!**

---

### Step 4: Create Sample `app.js`

```js
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    message: '🐳 Optimized Docker Container!',
    nodeVersion: process.version,
    timestamp: new Date().toISOString()
  }));
});

server.listen(3000, () => console.log('Server running on port 3000'));
```

### Step 5: Build Both Images and Compare

```bash
# Build unoptimized image
docker build -f Dockerfile.unoptimized -t app:unoptimized .

# Build optimized image
docker build -f Dockerfile.optimized -t app:optimized .

# Compare sizes
docker images | grep "app"
```

### Step 6: Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  app-optimized:
    build:
      context: .
      dockerfile: Dockerfile.optimized
    ports:
      - "3000:3000"
```

### Step 7: Run and Test

```bash
docker-compose up --build
curl http://localhost:3000
```

---

## 📊 Results Comparison

| Metric | Unoptimized | Optimized | Improvement |
|---|---|---|---|
| **Image Size** | ~950 MB | ~85 MB | 91% smaller |
| **Build Time (cached)** | ~45s | ~8s | 82% faster |
| **Security** | Root user | Non-root user | ✅ More secure |
| **Attack Surface** | Large (full OS) | Minimal (Alpine) | ✅ Reduced |

---

## 🎯 Outcome

- ✅ **91% image size reduction** using Alpine + multi-stage builds
- ✅ **Faster CI/CD pipelines** due to smaller images
- ✅ **Security hardened** — runs as non-root user
- ✅ **Layer caching** for faster local rebuilds

---

## 🔧 Pro Tips

```bash
# Analyze image layers and sizes
docker history app:optimized

# Inspect final image
docker inspect app:optimized

# Use dive tool for layer analysis
docker run --rm -it -v /var/run/docker.sock:/var/run/docker.sock wagoodman/dive app:optimized
```

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
