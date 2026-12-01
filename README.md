# Containerized Multi-Service Web Application — Docker & Docker Compose

## Overview
A production-ready microservice architecture containerizing a Python Flask web application integrated with an in-memory Redis key-value store. Orchestrated using a custom Dockerfile and docker-compose.yml, demonstrating isolated bridge networking and persistent storage volumes.

---

## Architecture & Services
- **Web App Service (web):** Minimal Python 3.11-slim container serving dynamic visit metrics on port 5000.
- **Cache Service (redis):** High-performance Redis container managing concurrent hit counts.
- **Custom Bridge Network (app-network):** User-defined bridge providing private service discovery and container-to-container DNS communication.
- **Persistent Volume (redis-data):** Named volume mapped to /data in Redis, ensuring cache state persists across container restarts and rebuilds.

---

## Deployment & Verification Commands

### 1. Build and Launch Application
docker compose up --build -d

### 2. Inspect Running Services
docker compose ps

### 3. Validate App & Cache Persistence
curl http://localhost:5000

---

## Verification Proofs

### 1. Containers & Services Running
![Docker Containers Running](https://raw.githubusercontent.com/dharanimahazy/devops-docker-webapp/main/screenshots/docker-containers.png)

### 2. Application Live & Cache Persistence (Redis Counter)
![Application Live Hit Counter](https://raw.githubusercontent.com/dharanimahazy/devops-docker-webapp/main/screenshots/app-live.png)