# 🧪 Practical 1: Microservices using Docker Compose

## 📖 Description

Convert a monolithic application into a **microservices architecture** using Docker Compose. Each service runs in its own container and communicates over a Docker network.

---

## 🧠 Theory

### What are Microservices?

Microservices is an architectural style that structures an application as a collection of small, independently deployable services. Each service is:
- Loosely coupled
- Independently deployable
- Organized around business capabilities

### Why Docker Compose for Microservices?

Docker Compose allows you to define and run **multi-container Docker applications**. With a single `docker-compose.yml` file, you can configure all your services, networks, and volumes.

---

## ⚙️ Services

| Service | Image | Port | Role |
|---|---|---|---|
| **Frontend** | `nginx:alpine` | `3000:80` | Serves static UI |
| **Backend** | `node:18-alpine` | `5000:5000` | REST API server |
| **Database** | `mongo:6` | `27017:27017` | Data storage |

---

## 📁 Project Structure

```
Practical1-Microservices-Docker-Compose/
├── backend/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── frontend/
│   ├── index.html
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## 🪜 Steps to Perform

### Step 1: Install Prerequisites

```bash
# Verify Docker installation
docker --version
docker-compose --version
```

### Step 2: Create Project Structure

```bash
mkdir Practical1-Microservices-Docker-Compose
cd Practical1-Microservices-Docker-Compose
mkdir backend frontend
```

### Step 3: Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  frontend:
    image: nginx:alpine
    ports:
      - "3000:80"
    depends_on:
      - backend
    networks:
      - app-network

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - MONGO_URI=mongodb://database:27017/mydb
    depends_on:
      - database
    networks:
      - app-network

  database:
    image: mongo:6
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  mongo-data:
```

### Step 4: Create Backend `Dockerfile`

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 5000
CMD ["node", "app.js"]
```

### Step 5: Create Backend `app.js`

```js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.json({ message: 'Backend running!', service: 'microservice-backend' });
});

app.listen(5000, () => console.log('Backend running on port 5000'));
```

### Step 6: Build and Run

```bash
docker-compose up --build
```

### Step 7: Verify Services

```bash
# Check running containers
docker-compose ps

# View logs
docker-compose logs
```

---

## 🧪 Testing

| Endpoint | Expected Response |
|---|---|
| `http://localhost:3000` | Nginx welcome page (Frontend) |
| `http://localhost:5000` | `{"message":"Backend running!"}` |

---

## 🎯 Outcome

- ✅ Services run **independently** in isolated containers
- ✅ Services communicate via internal Docker network
- ✅ Easy horizontal **scaling** of individual services
- ✅ Single command deployment with `docker-compose up`

---

## 🔧 Useful Commands

```bash
# Start in detached mode
docker-compose up -d

# Stop all services
docker-compose down

# Scale backend to 3 instances
docker-compose up --scale backend=3

# Remove volumes too
docker-compose down -v
```

---

## 📊 Architecture Diagram

```
                    ┌─────────────────────────────────┐
                    │         Docker Network           │
                    │                                  │
  User ──────────▶  │  [Frontend:3000] ──▶ [Backend:5000] ──▶ [MongoDB:27017] │
                    │                                  │
                    └─────────────────────────────────┘
```

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
