# 🧪 Practical 4: Spring Boot + PostgreSQL

## 📖 Description

Deploy a **Spring Boot** Java backend application with **PostgreSQL** as a relational database using Docker Compose. This demonstrates enterprise-level Java application containerization.

---

## 🧠 Theory

### Spring Boot

Spring Boot is a **Java-based framework** built on top of the Spring Framework. It simplifies building production-ready applications with:
- Auto-configuration
- Embedded server (Tomcat/Jetty)
- Dependency injection
- REST API support

### PostgreSQL

PostgreSQL is a powerful, open-source **object-relational database system (ORDBMS)** that supports:
- ACID compliance
- Complex queries
- JSON storage
- Full-text search

### JDBC vs Spring Data JPA

| Feature | JDBC | Spring Data JPA |
|---|---|---|
| Level | Low-level SQL | High-level ORM |
| Boilerplate | High | Low |
| Learning curve | Easy | Moderate |
| Performance | Fine-grained | Slightly overhead |

---

## ⚙️ Services

| Service | Image | Port | Role |
|---|---|---|---|
| **Spring Boot App** | Custom build | `8080:8080` | Java REST API |
| **PostgreSQL** | `postgres:15` | `5432:5432` | Relational database |

---

## 📁 Project Structure

```
Practical4-SpringBoot-PostgreSQL/
├── src/
│   └── main/
│       ├── java/com/practical/
│       │   ├── Application.java
│       │   ├── controller/UserController.java
│       │   └── model/User.java
│       └── resources/
│           └── application.properties
├── Dockerfile
├── pom.xml
├── docker-compose.yml
└── README.md
```

---

## 🪜 Steps to Perform

### Step 1: Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/practicaldb
      - SPRING_DATASOURCE_USERNAME=pguser
      - SPRING_DATASOURCE_PASSWORD=pgpassword
      - SPRING_JPA_HIBERNATE_DDL_AUTO=update
    depends_on:
      - postgres
    networks:
      - spring-network
    restart: on-failure

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: practicaldb
      POSTGRES_USER: pguser
      POSTGRES_PASSWORD: pgpassword
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - spring-network

networks:
  spring-network:
    driver: bridge

volumes:
  postgres-data:
```

### Step 2: Create `Dockerfile`

```dockerfile
# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Run
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Step 3: Create `application.properties`

```properties
# PostgreSQL Configuration (overridden by Docker env vars)
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/practicaldb}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME:pguser}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:pgpassword}
spring.datasource.driver-class-name=org.postgresql.Driver

# JPA Settings
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=${SPRING_JPA_HIBERNATE_DDL_AUTO:update}
spring.jpa.show-sql=true

# Server
server.port=8080
```

### Step 4: Create `Application.java`

```java
package com.practical;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### Step 5: Create `User.java` (Entity)

```java
package com.practical.model;

import jakarta.persistence.*;

@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;

    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

### Step 6: Build and Run

```bash
# Option 1: Let Docker build the JAR
docker-compose up --build

# Option 2: Build JAR locally first, then compose
mvn clean package -DskipTests
docker-compose up
```

### Step 7: Test API

```bash
# GET all users
curl http://localhost:8080/api/users

# POST a new user
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Siddhant","email":"siddhant@lpu.in"}'
```

---

## 🎯 Outcome

- ✅ Spring Boot app running in Docker
- ✅ PostgreSQL database with persistent volumes
- ✅ Auto table creation via JPA `ddl-auto=update`
- ✅ Multi-stage Docker build reduces image size

---

## 🔧 Useful Commands

```bash
# Check running services
docker-compose ps

# Access PostgreSQL shell
docker exec -it <postgres-container-id> psql -U pguser -d practicaldb

# View tables
\dt

# View app logs
docker-compose logs app
```

---

## 🙌 Author

**Siddhant Patel** | B.Tech CSE | LPU
