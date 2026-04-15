# 🧪 Practical 9: Volumes in Docker

## 📖 Description

Understand and implement **Docker Volumes** to persist data beyond the lifecycle of a container. Without volumes, all data inside a container is lost when it stops or is removed.

---

## 🧠 Theory

### The Container Data Problem

Containers are **ephemeral** — when a container is removed, all its data disappears. This is a problem for:
- Databases (MySQL, MongoDB, PostgreSQL)
- File uploads
- Application logs
- Configuration files

### Types of Docker Storage

| Type | Description | Use Case |
|---|---|---|
| **Volumes** | Managed by Docker, stored in Docker area | Databases, persistent app data |
| **Bind Mounts** | Maps host directory into container | Development, config files |
| **tmpfs Mounts** | In-memory only (Linux) | Sensitive data, temp storage |

### Docker Volumes vs Bind Mounts

| Feature | Named Volume | Bind Mount |
|---|---|---|
| Location | Docker managed (`/var/lib/docker/volumes/`) | Any host path |
| Portability | ✅ High | ❌ Host-dependent |
| Performance | ✅ Better (Docker optimized) | Slightly slower |
| Backup | Easy with `docker volume` | Manual |
| Best for | Production databases | Development code sharing |

---

## 📁 Project Structure

```
Practical9-Volumes-in-Docker/
├── docker-compose.yml
├── data/
│   └── (persisted data will appear here for bind mounts)
└── README.md
```

---

## 🪜 Steps to Perform

### Part A: Named Volumes

#### Step 1: Create a Named Volume

```bash
# Create a volume
docker volume create myvolume

# List all volumes
docker volume ls

# Inspect volume details
docker volume inspect myvolume
```

**Expected Output:**
```json
[
    {
        "Name": "myvolume",
        "Driver": "local",
        "Mountpoint": "/var/lib/docker/volumes/myvolume/_data",
        "Scope": "local"
    }
]
```

#### Step 2: Use Volume in a Container

```bash
# Run Nginx and mount volume to /data
docker run -d \
  --name nginx-with-vol \
  -p 8080:80 \
  -v myvolume:/data \
  nginx:alpine

# Write data inside container
docker exec nginx-with-vol sh -c "echo 'Hello Volume!' > /data/test.txt"

# Read from volume
docker exec nginx-with-vol cat /data/test.txt
```

#### Step 3: Verify Data Persistence

```bash
# Stop and remove the container
docker stop nginx-with-vol
docker rm nginx-with-vol

# Start a NEW container with the same volume
docker run -it --rm -v myvolume:/data alpine sh

# Data still exists!
cat /data/test.txt
# Output: Hello Volume!
exit
```

---

### Part B: Bind Mounts (Development Use)

#### Step 4: Use Bind Mount for Live Reload

```bash
# Map current directory to container
docker run -d \
  --name node-dev \
  -p 3000:3000 \
  -v $(pwd)/app:/app \
  -w /app \
  node:18-alpine \
  node app.js

# Any changes to ./app/app.js reflect inside the container instantly!
```

---

### Part C: Docker Compose with Volumes

#### Step 5: Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:6
    container_name: mongodb-persistent
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db        # Named volume (persistent)
      - ./init:/docker-entrypoint-initdb.d  # Bind mount (init scripts)
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password

  postgres:
    image: postgres:15
    container_name: postgres-persistent
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: practicaldb

volumes:
  mongo-data:        # Named volume - data survives container removal
  postgres-data:     # Named volume - data survives container removal
```

#### Step 6: Run and Test Persistence

```bash
# Start services
docker-compose up -d

# Insert data into MongoDB
docker exec -it mongodb-persistent mongosh -u admin -p password \
  --eval "db.getSiblingDB('test').students.insertOne({name: 'Siddhant', grade: 'A+'})"

# Stop and REMOVE containers
docker-compose down

# Restart containers (data should still be there)
docker-compose up -d

# Verify data persisted
docker exec -it mongodb-persistent mongosh -u admin -p password \
  --eval "db.getSiblingDB('test').students.find()"
```

---

## 🔧 Volume Management Commands

```bash
# List all volumes
docker volume ls

# Create a volume
docker volume create myvolume

# Inspect a volume
docker volume inspect myvolume

# Remove a specific volume
docker volume rm myvolume

# Remove all unused volumes
docker volume prune

# Remove containers AND volumes
docker-compose down -v

# Backup a volume
docker run --rm \
  -v myvolume:/source \
  -v $(pwd):/backup \
  alpine tar czf /backup/volume-backup.tar.gz -C /source .

# Restore a volume
docker run --rm \
  -v myvolume:/target \
  -v $(pwd):/backup \
  alpine tar xzf /backup/volume-backup.tar.gz -C /target
```

---

## 📊 Volume Lifecycle

```
docker volume create myvolume
        │
        ▼
docker run -v myvolume:/data nginx    ← Container mounts volume
        │
        ▼
Container stopped / removed           ← Volume SURVIVES
        │
        ▼
docker run -v myvolume:/data alpine   ← New container reads same data
        │
        ▼
docker volume rm myvolume             ← Volume deleted, data gone
```

---

## 🎯 Outcome

- ✅ Data persists even after container is deleted
- ✅ Named volumes managed and inspected
- ✅ Bind mounts used for development workflow
- ✅ Database data survives container restarts

---

## ⚠️ Important Notes

> Always use named volumes for databases in production. Bind mounts are great during development but can cause path issues across different operating systems.

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
