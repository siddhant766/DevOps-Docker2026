# 🧪 Practical 8: Dockerfile Creation

## 📖 Description

Learn to write **custom Dockerfiles** to containerize your own applications. A Dockerfile is a text file with step-by-step instructions to build a Docker image.

---

## 🧠 Theory

### What is a Dockerfile?

A Dockerfile is a **blueprint** for building Docker images. Each instruction creates a new layer in the image. Docker reads instructions top-to-bottom and caches each layer for efficiency.

### Dockerfile Instruction Reference

| Instruction | Purpose | Example |
|---|---|---|
| `FROM` | Base image to build upon | `FROM node:18-alpine` |
| `WORKDIR` | Set working directory | `WORKDIR /app` |
| `COPY` | Copy files into image | `COPY . .` |
| `ADD` | Like COPY but supports URLs/tar | `ADD archive.tar.gz /app` |
| `RUN` | Execute command during build | `RUN npm install` |
| `ENV` | Set environment variable | `ENV PORT=3000` |
| `EXPOSE` | Document port (metadata) | `EXPOSE 3000` |
| `CMD` | Default command when container starts | `CMD ["node", "app.js"]` |
| `ENTRYPOINT` | Fixed command + CMD as args | `ENTRYPOINT ["node"]` |
| `ARG` | Build-time variable | `ARG VERSION=1.0` |
| `VOLUME` | Declare mount point | `VOLUME /data` |
| `LABEL` | Add metadata | `LABEL author="Siddhant"` |
| `USER` | Set runtime user | `USER appuser` |

### CMD vs ENTRYPOINT

| Feature | `CMD` | `ENTRYPOINT` |
|---|---|---|
| Override-able | Yes (at runtime) | Harder to override |
| Purpose | Default arguments | Fixed executable |
| Best for | Flexible defaults | Mandatory commands |

---

## 📁 Project Structure

```
Practical8-Dockerfile-Creation/
├── node-app/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── python-app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
└── README.md
```

---

## 🪜 Steps to Perform

### Example 1: Node.js Application

#### `node-app/app.js`

```js
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

app.get('/', (req, res) => {
  res.json({
    message: '🚀 Node.js App in Docker!',
    port: PORT,
    node: process.version
  });
});

app.listen(PORT, () => {
  console.log(`✅ Server running on port ${PORT}`);
});
```

#### `node-app/package.json`

```json
{
  "name": "docker-node-app",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

#### `node-app/Dockerfile`

```dockerfile
# Step 1: Choose base image
FROM node:18-alpine

# Step 2: Add metadata
LABEL author="Siddhant Patel"
LABEL version="1.0"
LABEL description="Node.js DevOps Practical"

# Step 3: Set working directory
WORKDIR /app

# Step 4: Copy dependency files first (for layer caching)
COPY package*.json ./

# Step 5: Install dependencies
RUN npm install --production

# Step 6: Copy application source code
COPY . .

# Step 7: Set environment variable
ENV NODE_ENV=production
ENV PORT=3000

# Step 8: Expose the port
EXPOSE 3000

# Step 9: Define startup command
CMD ["node", "app.js"]
```

---

### Example 2: Python Application

#### `python-app/app.py`

```python
from flask import Flask, jsonify
import os
import platform

app = Flask(__name__)

@app.route('/')
def home():
    return jsonify({
        "message": "🐍 Python Flask App in Docker!",
        "python": platform.python_version(),
        "os": platform.system()
    })

if __name__ == '__main__':
    port = int(os.environ.get('PORT', 5000))
    app.run(host='0.0.0.0', port=port)
```

#### `python-app/requirements.txt`

```
flask==3.0.0
```

#### `python-app/Dockerfile`

```dockerfile
FROM python:3.11-slim

LABEL author="Siddhant Patel"

WORKDIR /app

# Copy and install requirements first (caching optimization)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

ENV PORT=5000

EXPOSE 5000

CMD ["python", "app.py"]
```

---

### Step 1: Build the Node.js Image

```bash
cd node-app

# Build the image
docker build -t node-practical:v1 .

# Verify image was created
docker images node-practical
```

### Step 2: Run the Node.js Container

```bash
docker run -d -p 3000:3000 --name node-app node-practical:v1

# Test
curl http://localhost:3000
```

### Step 3: Build and Run Python App

```bash
cd ../python-app

docker build -t python-practical:v1 .
docker run -d -p 5000:5000 --name python-app python-practical:v1

# Test
curl http://localhost:5000
```

### Step 4: View Build History (Layers)

```bash
docker history node-practical:v1
```

### Step 5: Inspect the Image

```bash
docker inspect node-practical:v1
```

---

## 📊 Build Layer Visualization

```
node-practical:v1
├── FROM node:18-alpine          ← Base layer (shared)
├── LABEL ...                    ← Metadata
├── WORKDIR /app                 ← Directory setup
├── COPY package*.json ./        ← Dependency files
├── RUN npm install              ← Dependencies (cached if unchanged)
├── COPY . .                     ← Source code
├── ENV NODE_ENV=production      ← Environment
├── EXPOSE 3000                  ← Port metadata
└── CMD ["node", "app.js"]       ← Startup config
```

---

## 🎯 Outcome

- ✅ Custom Dockerfile created for Node.js and Python apps
- ✅ Images built using `docker build`
- ✅ Containers running from custom images
- ✅ Layer caching optimized with proper instruction ordering

---

## ⚠️ Dockerfile Best Practices

1. **Always use specific tags** — `node:18-alpine` not `node:latest`
2. **Copy `package.json` before source code** — benefits from caching
3. **Use `.dockerignore`** — exclude `node_modules`, `.git`, etc.
4. **Minimize layers** — chain RUN commands with `&&`
5. **Use non-root user** — for security
6. **Use `COPY` over `ADD`** — more predictable behavior

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
