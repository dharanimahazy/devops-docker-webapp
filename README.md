Markdown
# Containerized Multi-Service Web Application — Docker & Docker Compose

## Overview
A production-ready microservice architecture that containerizes a Python Flask web application integrated with an in-memory Redis key-value store. Built and orchestrated using a custom `Dockerfile` and `docker-compose.yml`, demonstrating container lifecycle management, custom bridge networking, and persistent storage volumes.

---

## Architecture & Services
- **Web App Service (`web`):** Minimal Python 3.11-slim container running Flask on port 5000.
- **Cache Service (`redis`):** High-performance Redis container handling live page hits.
- **Custom Bridge Network (`app-network`):** User-defined network providing isolated service discovery and automated inter-container DNS routing.
- **Persistent Volume (`redis-data`):** Named volume mapped to `/data` in Redis, guaranteeing counter persistence across container restarts and rebuilds.

---

## Project Structure
```text
devops-docker-webapp/
│-- app/
│   │-- app.py
│   │-- requirements.txt
│   `-- templates/
│       `-- index.html
│-- screenshots/
│   │-- docker-containers.png
│   `-- app-live.png
│-- Dockerfile
│-- docker-compose.yml
│-- .dockerignore
`-- README.md
Multi-Service Orchestration
1. Custom Dockerfile
Dockerfile
FROM python:3.11-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

EXPOSE 5000

CMD ["python", "app.py"]
2. Compose Specification (docker-compose.yml)
YAML
services:
  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      - REDIS_HOST=redis
    depends_on:
      - redis
    networks:
      - app-network

  redis:
    image: "redis:alpine"
    volumes:
      - redis-data:/data
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  redis-data:
    driver: local
Deployment & Verification Commands
Build and Launch Application:

Bash
docker compose up --build -d
Inspect Running Services:

Bash
docker compose ps
Validate App & Cache Persistence:

Bash
curl http://localhost:5000

## Verification Proofs

### 1. Containers & Services Running
<img src="screenshots/docker-containers.png" alt="Docker Containers Running" width="800"/>

### 2. Application Live & Cache Persistence (Redis Counter)
<img src="screenshots/app-live.png" alt="Application Live Hit Counter" width="800"/>