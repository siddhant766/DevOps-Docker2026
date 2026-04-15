# 🧪 Practical 10: Docker Networking

## 📖 Description

Understand and implement **Docker Networking** to enable or restrict communication between containers. Docker provides multiple network drivers for different use cases.

---

## 🧠 Theory

### Why Networking Matters in Docker

Without proper networking:
- Containers cannot talk to each other
- Services cannot be exposed to the host
- Microservices cannot function

### Docker Network Types

| Network Driver | Description | Use Case |
|---|---|---|
| **Bridge** | Default. Containers communicate on same host | Single-host microservices |
| **Host** | Container shares host's network stack | High-performance apps |
| **Overlay** | Multi-host networking | Docker Swarm, Kubernetes |
| **None** | No networking (fully isolated) | Security-sensitive workloads |
| **Macvlan** | Container gets own MAC address | Legacy apps needing direct network access |

---

## 📊 Network Architecture Diagrams

### Bridge Network (Default)

```
Host Machine
├── eth0 (host interface)
│
└── docker0 (bridge interface: 172.17.0.1)
    ├── Container A (172.17.0.2)
    ├── Container B (172.17.0.3)
    └── Container C (172.17.0.4)
```

### Custom Bridge Network

```
Host Machine
│
├── network: app-network (172.20.0.0/16)
│   ├── frontend (172.20.0.2) ← Can reach backend by NAME
│   ├── backend  (172.20.0.3) ← Can reach database by NAME
│   └── database (172.20.0.4)
│
└── network: monitoring-network (separate)
    └── grafana, prometheus (isolated)
```

---

## 📁 Project Structure

```
Practical10-Docker-Networking/
├── docker-compose.yml
└── README.md
```

---

## 🪜 Steps to Perform

### Part A: Explore Default Bridge Network

#### Step 1: Check Default Networks

```bash
# List all networks
docker network ls

# Expected output:
# NETWORK ID   NAME      DRIVER    SCOPE
# xxxx         bridge    bridge    local
# xxxx         host      host      local
# xxxx         none      null      local
```

#### Step 2: Inspect Bridge Network

```bash
docker network inspect bridge
```

#### Step 3: Run Containers on Default Bridge

```bash
# Run two containers
docker run -d --name container1 alpine sleep 3600
docker run -d --name container2 alpine sleep 3600

# Find container IPs
docker inspect container1 | grep IPAddress
docker inspect container2 | grep IPAddress

# Test connectivity (using IPs)
docker exec container1 ping 172.17.0.3

# NOTE: Name resolution does NOT work on default bridge
docker exec container1 ping container2  # ❌ FAILS

# Cleanup
docker rm -f container1 container2
```

---

### Part B: Custom Bridge Network

#### Step 4: Create a Custom Network

```bash
# Create custom bridge network
docker network create \
  --driver bridge \
  --subnet 172.20.0.0/16 \
  --gateway 172.20.0.1 \
  app-network

# Verify
docker network ls
docker network inspect app-network
```

#### Step 5: Run Containers on Custom Network

```bash
# Run containers on custom network
docker run -d --name frontend --network app-network nginx:alpine
docker run -d --name backend --network app-network node:18-alpine sleep 3600

# Test name-based resolution (works on custom networks!)
docker exec backend ping frontend  # ✅ WORKS by name!

# Cleanup
docker rm -f frontend backend
docker network rm app-network
```

---

### Part C: Network Isolation with Docker Compose

#### Step 6: Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    networks:
      - frontend-net    # Only on frontend network
    depends_on:
      - api

  api:
    image: node:18-alpine
    command: sh -c "npm install express && node -e \"require('express')().get('/', (r,s) => s.json({api:'running'})).listen(3000)\""
    networks:
      - frontend-net    # Accessible from nginx
      - backend-net     # Can access database
    depends_on:
      - database

  database:
    image: mongo:6
    networks:
      - backend-net     # ONLY on backend network (not exposed to nginx)

networks:
  frontend-net:
    driver: bridge
  backend-net:
    driver: bridge      # Isolated from frontend!
```

**Network Isolation Achieved:**
```
nginx ──── frontend-net ──── api ──── backend-net ──── database
                                              
nginx ✗ cannot reach database directly (security benefit!)
```

#### Step 7: Run and Verify

```bash
docker-compose up -d

# Verify isolation: nginx should NOT reach database
docker exec <nginx-container-id> ping database
# ❌ Should fail — different network!

# API can reach both nginx and database
docker exec <api-container-id> ping database
# ✅ Should succeed!
```

---

## 🔧 Network Management Commands

```bash
# Create a network
docker network create mynetwork

# Create with custom subnet
docker network create --subnet 192.168.1.0/24 mynetwork

# List networks
docker network ls

# Inspect a network
docker network inspect mynetwork

# Connect a running container to a network
docker network connect mynetwork container1

# Disconnect a container from a network
docker network disconnect mynetwork container1

# Remove a network
docker network rm mynetwork

# Remove all unused networks
docker network prune
```

---

## 🧪 Host Network (Advanced)

```bash
# Container uses host's network directly (Linux only)
docker run --rm --network host nginx:alpine

# No port mapping needed
# Access via http://localhost:80 directly
```

---

## 🎯 Outcome

- ✅ Default bridge vs custom network — name resolution difference understood
- ✅ Custom network created with custom subnet
- ✅ Network isolation implemented between frontend and database
- ✅ Multi-network setup with Docker Compose mastered

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
