# 🧪 Practical 2: Node.js + MongoDB (Environment Variables)

## 📖 Description

Connect a **Node.js** backend to **MongoDB** using **environment variables** for secure and flexible configuration management. This practical demonstrates why hardcoding credentials is dangerous and how Docker Compose simplifies config injection.

---

## 🧠 Theory

### What are Environment Variables?

Environment variables are key-value pairs that configure an application's behavior **without modifying source code**. They are essential in modern DevOps for:

| Benefit | Explanation |
|---|---|
| **Security** | Credentials never appear in source code |
| **Flexibility** | Different values per environment (dev/staging/prod) |
| **Portability** | Same image runs anywhere with different configs |
| **12-Factor App** | Industry standard for cloud-native apps |

### How Docker Compose Passes Env Vars

```yaml
environment:
  - MONGO_URI=mongodb://mongo:27017/mydb
  - PORT=5000
  - NODE_ENV=production
```

---

## ⚙️ Services

| Service | Image | Port | Role |
|---|---|---|---|
| **Backend** | `node:18-alpine` | `5000:5000` | REST API with MongoDB |
| **MongoDB** | `mongo:6` | `27017:27017` | NoSQL Database |

---

## 📁 Project Structure

```
Practical2-NodeJS-MongoDB-EnvVars/
├── backend/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🪜 Steps to Perform

### Step 1: Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - MONGO_URI=mongodb://mongo:27017/practicaldb
      - PORT=5000
      - NODE_ENV=development
    depends_on:
      - mongo
    networks:
      - app-network

  mongo:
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

### Step 2: Create Backend `Dockerfile`

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 5000
CMD ["node", "app.js"]
```

### Step 3: Create `package.json`

```json
{
  "name": "nodejs-mongo-app",
  "version": "1.0.0",
  "main": "app.js",
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.0.0"
  }
}
```

### Step 4: Create `app.js` (Access Env Vars)

```js
const express = require('express');
const mongoose = require('mongoose');

const app = express();
app.use(express.json());

// ✅ Read MongoDB URI from environment variable
const MONGO_URI = process.env.MONGO_URI;
const PORT = process.env.PORT || 5000;

// Connect to MongoDB
mongoose.connect(MONGO_URI)
  .then(() => console.log('✅ Connected to MongoDB'))
  .catch(err => console.error('❌ MongoDB Error:', err));

// Simple route
app.get('/', (req, res) => {
  res.json({
    message: 'Node.js + MongoDB connected via Env Vars!',
    env: process.env.NODE_ENV,
    mongoUri: MONGO_URI
  });
});

// Health check
app.get('/health', (req, res) => {
  const dbStatus = mongoose.connection.readyState === 1 ? 'connected' : 'disconnected';
  res.json({ status: 'ok', database: dbStatus });
});

app.listen(PORT, () => console.log(`🚀 Server running on port ${PORT}`));
```

### Step 5: Create `.env.example`

```env
MONGO_URI=mongodb://mongo:27017/practicaldb
PORT=5000
NODE_ENV=development
```

### Step 6: Build and Run

```bash
docker-compose up --build
```

### Step 7: Test the Connection

```bash
# Check backend
curl http://localhost:5000

# Check health
curl http://localhost:5000/health
```

---

## 🧪 Expected Output

```json
{
  "message": "Node.js + MongoDB connected via Env Vars!",
  "env": "development",
  "mongoUri": "mongodb://mongo:27017/practicaldb"
}
```

---

## 🎯 Outcome

- ✅ Secure DB connection — **no hardcoded credentials**
- ✅ Environment-specific configuration
- ✅ MongoDB connected successfully via Docker network
- ✅ Easy to switch databases by changing one env variable

---

## ⚠️ Important Notes

> Never commit real `.env` files to GitHub! Always use `.env.example` as a template and add `.env` to `.gitignore`.

```bash
# .gitignore
.env
node_modules/
```

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
