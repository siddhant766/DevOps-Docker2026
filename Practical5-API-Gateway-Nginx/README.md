# 🧪 Practical 5: API Gateway using Nginx

## 📖 Description

Implement an **API Gateway** using **Nginx** as a reverse proxy to route client requests to appropriate backend microservices. This is a core pattern in modern microservices architecture.

---

## 🧠 Theory

### What is an API Gateway?

An API Gateway is a **single entry point** for all client requests in a microservices architecture. It acts as a reverse proxy that:

| Function | Description |
|---|---|
| **Routing** | Forwards requests to correct service |
| **Load Balancing** | Distributes traffic across service instances |
| **Authentication** | Centralized auth & authorization |
| **Rate Limiting** | Prevents service overload |
| **SSL Termination** | Handles HTTPS at one place |
| **Logging** | Centralized request logging |

### Why Nginx as API Gateway?

- 🚀 **High performance** — handles thousands of connections
- 🔧 **Flexible config** — location-based routing
- 🆓 **Open source** — free and battle-tested
- 🏢 **Industry standard** — used by Netflix, Airbnb, GitHub

---

## ⚙️ Services

| Service | Image | Port | Role |
|---|---|---|---|
| **Nginx Gateway** | `nginx:alpine` | `80:80` | API Gateway / Reverse Proxy |
| **Service 1** | `node:18-alpine` | `3001` (internal) | User Service |
| **Service 2** | `node:18-alpine` | `3002` (internal) | Product Service |

---

## 📁 Project Structure

```
Practical5-API-Gateway-Nginx/
├── nginx/
│   └── nginx.conf
├── service1/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── service2/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## 🪜 Steps to Perform

### Step 1: Create `nginx/nginx.conf`

```nginx
events {
    worker_connections 1024;
}

http {
    # Upstream definitions (load balancing)
    upstream service1 {
        server service1:3001;
    }

    upstream service2 {
        server service2:3002;
    }

    server {
        listen 80;

        # Route /users → Service 1 (User Service)
        location /users {
            proxy_pass http://service1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }

        # Route /products → Service 2 (Product Service)
        location /products {
            proxy_pass http://service2;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }

        # Gateway health check
        location /health {
            return 200 '{"status":"API Gateway Online"}';
            add_header Content-Type application/json;
        }

        # Default route
        location / {
            return 200 '{"message":"DevOps API Gateway","routes":["/users","/products","/health"]}';
            add_header Content-Type application/json;
        }
    }
}
```

### Step 2: Create `service1/app.js` (User Service)

```js
const express = require('express');
const app = express();

app.get('/users', (req, res) => {
  res.json({
    service: 'User Service',
    users: [
      { id: 1, name: 'Siddhant Patel', role: 'Student' },
      { id: 2, name: 'John Doe', role: 'Teacher' }
    ]
  });
});

app.listen(3001, () => console.log('User Service running on port 3001'));
```

### Step 3: Create `service2/app.js` (Product Service)

```js
const express = require('express');
const app = express();

app.get('/products', (req, res) => {
  res.json({
    service: 'Product Service',
    products: [
      { id: 1, name: 'Docker Handbook', price: 499 },
      { id: 2, name: 'DevOps Guide', price: 799 }
    ]
  });
});

app.listen(3002, () => console.log('Product Service running on port 3002'));
```

### Step 4: Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  nginx-gateway:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - service1
      - service2
    networks:
      - gateway-network

  service1:
    build: ./service1
    expose:
      - "3001"
    networks:
      - gateway-network

  service2:
    build: ./service2
    expose:
      - "3002"
    networks:
      - gateway-network

networks:
  gateway-network:
    driver: bridge
```

### Step 5: Create Dockerfiles for Each Service

```dockerfile
# service1/Dockerfile & service2/Dockerfile (same structure)
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
CMD ["node", "app.js"]
```

### Step 6: Build and Run

```bash
docker-compose up --build
```

### Step 7: Test All Routes

```bash
# Test API Gateway health
curl http://localhost/health

# Test User Service via Gateway
curl http://localhost/users

# Test Product Service via Gateway
curl http://localhost/products
```

---

## 🧪 Expected Responses

| Route | Response |
|---|---|
| `GET /health` | `{"status":"API Gateway Online"}` |
| `GET /users` | JSON list of users from Service 1 |
| `GET /products` | JSON list of products from Service 2 |

---

## 📊 Architecture Diagram

```
                         ┌─────────────────────────┐
                         │     CLIENT (Browser)     │
                         └──────────┬──────────────┘
                                    │ HTTP :80
                         ┌──────────▼──────────────┐
                         │   NGINX API GATEWAY      │
                         │   (Reverse Proxy)        │
                         └──────┬────────┬──────────┘
                                │        │
              /users ───────────┘        └─────── /products
                                │        │
                    ┌───────────▼┐      ┌▼───────────────┐
                    │ Service 1  │      │   Service 2     │
                    │ (User Svc) │      │ (Product Svc)   │
                    │  :3001     │      │    :3002        │
                    └────────────┘      └─────────────────┘
```

---

## 🎯 Outcome

- ✅ Single entry point for all client requests
- ✅ Nginx routing requests to correct microservices
- ✅ Internal services not exposed to outside world
- ✅ Easy to add new services by updating `nginx.conf`

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
