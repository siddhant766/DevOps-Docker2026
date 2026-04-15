# 🧪 Practical 11: Container Scaling

## 📖 Description

Learn to **scale Docker services** horizontally using Docker Compose's `--scale` flag. This practical demonstrates how to run multiple instances of a service to handle higher traffic loads.

---

## 🧠 Theory

### What is Container Scaling?

Scaling is the process of increasing (or decreasing) the number of container instances for a service to handle load:

| Type | Description |
|---|---|
| **Horizontal Scaling** | Add more container instances (scale out) |
| **Vertical Scaling** | Give more CPU/RAM to existing container (scale up) |

Docker Compose supports **horizontal scaling** natively.

### Why Scale Containers?

- 🚀 **High Availability** — if one instance crashes, others serve traffic
- ⚡ **Performance** — distribute requests across multiple instances
- 📈 **Elasticity** — scale up during peak load, down during off-peak
- 💰 **Cost Efficiency** — use resources efficiently

### How Nginx Load Balances

```
Client Request
      │
      ▼
  Nginx (port 80)
      │
  ┌───┴───────────────────────┐
  │      Load Balancer        │
  │  Round Robin Distribution │
  └───┬───────────┬───────────┘
      │           │           │
      ▼           ▼           ▼
  backend:1   backend:2   backend:3
```

---

## 📁 Project Structure

```
Practical11-Container-Scaling/
├── backend/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

---

## 🪜 Steps to Perform

### Step 1: Create Backend Service

#### `backend/app.js`

```js
const express = require('express');
const os = require('os');
const app = express();

app.get('/', (req, res) => {
  res.json({
    message: '✅ Request handled!',
    hostname: os.hostname(),      // Shows which container responded
    pid: process.pid,
    timestamp: new Date().toISOString()
  });
});

app.get('/health', (req, res) => {
  res.json({ status: 'healthy', hostname: os.hostname() });
});

app.listen(5000, () => {
  console.log(`🚀 Backend running on port 5000 (${os.hostname()})`);
});
```

#### `backend/package.json`

```json
{
  "name": "scalable-backend",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

#### `backend/Dockerfile`

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 5000
CMD ["node", "app.js"]
```

---

### Step 2: Configure Nginx Load Balancer

#### `nginx/nginx.conf`

```nginx
events {
    worker_connections 1024;
}

http {
    upstream backend_cluster {
        # Docker Compose service name resolves to ALL instances
        server backend:5000;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend_cluster;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            # Add header to see which upstream served the request
            add_header X-Served-By $upstream_addr;
        }
    }
}
```

---

### Step 3: Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - backend
    networks:
      - app-network

  backend:
    build: ./backend
    expose:
      - "5000"      # Internal only — Nginx routes traffic
    networks:
      - app-network
    # NOTE: No static port mapping here (allows multiple instances!)

networks:
  app-network:
    driver: bridge
```

---

### Step 4: Start with a Single Instance

```bash
docker-compose up -d

# Test
curl http://localhost
```

---

### Step 5: Scale Backend to 3 Instances

```bash
# Scale backend service to 3 replicas
docker-compose up -d --scale backend=3

# Verify 3 backend containers are running
docker-compose ps
```

**Expected output:**
```
NAME                         IMAGE     STATUS
practical11-backend-1        custom    Up
practical11-backend-2        custom    Up
practical11-backend-3        custom    Up
practical11-nginx-1          nginx     Up
```

---

### Step 6: Test Load Balancing

```bash
# Run multiple requests and observe different hostnames
for i in {1..9}; do curl -s http://localhost | python -m json.tool; done
```

**Expected — each request served by different instance:**
```json
{"hostname": "practical11-backend-1", ...}
{"hostname": "practical11-backend-2", ...}
{"hostname": "practical11-backend-3", ...}
{"hostname": "practical11-backend-1", ...}  ← Round robin repeats
```

---

### Step 7: Scale Down

```bash
# Reduce to 1 instance
docker-compose up -d --scale backend=1

docker-compose ps
```

---

## 🔧 Scaling Commands Reference

```bash
# Scale a specific service
docker-compose up -d --scale backend=3

# Scale multiple services
docker-compose up -d --scale backend=3 --scale worker=2

# Scale down
docker-compose up -d --scale backend=1

# View resource usage per container
docker stats

# View logs from all backend instances
docker-compose logs backend

# View logs from specific instance
docker-compose logs practical11-backend-2
```

---

## 📊 Horizontal Scaling Results

| Instances | Throughput | Fault Tolerance |
|---|---|---|
| 1 | 100% | No redundancy |
| 2 | ~200% | Survives 1 failure |
| 3 | ~300% | Survives 2 failures |
| N | ~N×100% | Survives N-1 failures |

---

## 🎯 Outcome

- ✅ Backend scaled to 3 replicas with one command
- ✅ Nginx distributes traffic via round-robin
- ✅ Each request handled by a different container instance
- ✅ Fault tolerance — if one container fails, others continue

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
