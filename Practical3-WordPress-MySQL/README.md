# 🧪 Practical 3: WordPress + MySQL Deployment

## 📖 Description

Deploy a fully functional **blogging platform** using Docker Compose with **WordPress (CMS)** as the frontend and **MySQL** as the database backend.

---

## 🧠 Theory

### WordPress

WordPress is a free, open-source **Content Management System (CMS)** that powers over 40% of websites worldwide. It requires:
- PHP runtime
- MySQL / MariaDB database
- Web server (Apache/Nginx)

### MySQL

MySQL is a popular **relational database management system (RDBMS)** that stores all WordPress content including posts, users, settings, and media metadata.

### Why Containerize WordPress?

| Benefit | Explanation |
|---|---|
| **Portability** | Runs the same on any machine |
| **No XAMPP needed** | Self-contained environment |
| **Easy reset** | Remove volumes to start fresh |
| **Multi-instance** | Run multiple blogs simultaneously |

---

## ⚙️ Services

| Service | Image | Port | Role |
|---|---|---|---|
| **WordPress** | `wordpress:latest` | `8080:80` | CMS / Blog frontend |
| **MySQL** | `mysql:8.0` | `3306:3306` | Relational database |

---

## 📁 Project Structure

```
Practical3-WordPress-MySQL/
├── docker-compose.yml
└── README.md
```

---

## 🪜 Steps to Perform

### Step 1: Pull Required Images

```bash
docker pull wordpress
docker pull mysql:8.0
```

### Step 2: Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  wordpress:
    image: wordpress:latest
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: mysql:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wordpressdb
    depends_on:
      - mysql
    volumes:
      - wordpress-data:/var/www/html
    networks:
      - wp-network
    restart: always

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpressdb
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppassword
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - wp-network
    restart: always

networks:
  wp-network:
    driver: bridge

volumes:
  wordpress-data:
  mysql-data:
```

### Step 3: Start the Stack

```bash
docker-compose up -d
```

### Step 4: Verify Containers Are Running

```bash
docker-compose ps
```

Expected output:
```
NAME                IMAGE               STATUS
wordpress           wordpress:latest    Up
mysql               mysql:8.0           Up
```

### Step 5: Access WordPress

Open your browser and navigate to:

```
http://localhost:8080
```

You will see the **WordPress installation wizard**.

### Step 6: Complete WordPress Setup

1. Select your language
2. Enter site title, admin username, and password
3. Click **Install WordPress**
4. Login at `http://localhost:8080/wp-admin`

---

## 🧪 Environment Variables Reference

| Variable | Value | Description |
|---|---|---|
| `WORDPRESS_DB_HOST` | `mysql:3306` | MySQL service name + port |
| `WORDPRESS_DB_USER` | `wpuser` | DB username |
| `WORDPRESS_DB_PASSWORD` | `wppassword` | DB password |
| `WORDPRESS_DB_NAME` | `wordpressdb` | Database name |
| `MYSQL_ROOT_PASSWORD` | `rootpassword` | MySQL root password |

---

## 🔧 Useful Commands

```bash
# Start in background
docker-compose up -d

# Stop without deleting data
docker-compose stop

# Stop and remove containers + networks
docker-compose down

# Stop and remove ALL data (fresh start)
docker-compose down -v

# View WordPress logs
docker-compose logs wordpress

# Access MySQL shell
docker exec -it <mysql-container-id> mysql -u wpuser -pwppassword wordpressdb
```

---

## 🎯 Outcome

- ✅ Fully working WordPress blog at `http://localhost:8080`
- ✅ WordPress data persisted in Docker volumes
- ✅ MySQL database running in isolated container
- ✅ Services auto-restart on failure (`restart: always`)

---

## ⚠️ Troubleshooting

| Issue | Solution |
|---|---|
| `Connection refused` | Wait 30 seconds for MySQL to initialize |
| `Error establishing DB connection` | Check env variable spelling |
| Port 8080 in use | Change `"8080:80"` to `"8081:80"` |

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
