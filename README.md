# MEAN Stack CRUD Application with Docker & CI/CD

A full-stack CRUD application built with **MongoDB**, **Express**, **Angular 15**, and **Node.js** (MEAN stack), fully containerized using Docker with Nginx reverse proxy and automated CI/CD pipeline.

## 📋 Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Deployment Guide](#deployment-guide)
- [CI/CD Pipeline](#cicd-pipeline)
- [Docker Configuration](#docker-configuration)
- [Nginx Setup](#nginx-setup)
- [Application Screenshots](#application-screenshots)
- [API Documentation](#api-documentation)
- [Troubleshooting](#troubleshooting)

## ✨ Features

- ✅ Full CRUD operations (Create, Read, Update, Delete) for tutorials
- ✅ RESTful API with Node.js and Express
- ✅ Angular 15 frontend with Bootstrap styling
- ✅ MongoDB database with Mongoose ODM
- ✅ Fully containerized with Docker
- ✅ Nginx reverse proxy for unified access
- ✅ Automated CI/CD with GitHub Actions
- ✅ Production-ready multi-stage Docker builds

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Browser (Port 80)                    │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│              Nginx Reverse Proxy                        │
│  - Routes /api/* → Backend                              │
│  - Routes /* → Frontend                                 │
└─────┬───────────────────────────┬───────────────────────┘
      │                           │
┌─────▼──────────────┐   ┌────────▼────────────────────┐
│  Frontend (4200)   │   │   Backend (8080)            │
│  - Angular 15      │   │   - Node.js + Express       │
│  - Nginx Server    │   │   - RESTful API             │
└────────────────────┘   └────────┬────────────────────┘
                                  │
                         ┌────────▼────────────────────┐
                         │   MongoDB (27017)           │
                         │   - Database                │
                         │   - Persistent Volume       │
                         └─────────────────────────────┘
```

### Technology Stack

**Frontend:**
- Angular 15
- TypeScript
- Bootstrap 4
- RxJS

**Backend:**
- Node.js
- Express.js
- Mongoose

**Database:**
- MongoDB 6.0

**DevOps:**
- Docker & Docker Compose
- Nginx (Reverse Proxy & Static File Server)
- GitHub Actions (CI/CD)

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Docker Desktop** (v20.10+)
- **Docker Compose** (v2.0+)
- **Git** (v2.30+)
- **Node.js** (v18+) - Only for local development
- **npm** (v9+) - Only for local development

### System Requirements

- **RAM**: 4GB minimum, 8GB recommended
- **Disk Space**: 5GB free space
- **OS**: Windows 10/11, macOS, or Linux

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/srinukongani15/crud-dd-task-mean-app.git
cd crud-dd-task-mean-app
```

### 2. Start the Application

```bash
docker-compose up --build
```

Wait for all services to build and start. You should see:

```
✔ Container mean_mongodb    Started
✔ Container mean_backend    Started  
✔ Container mean_frontend   Started
✔ Container mean_nginx      Started
mean_backend | Server is running on port 8080.
mean_backend | Connected to the database!
```

### 3. Access the Application

Open your browser and navigate to:

**🌐 http://localhost**

That's it! Your MEAN stack application is now running.

### 4. Stop the Application

```bash
# Stop containers (preserves data)
docker-compose down

# Stop and remove data volumes
docker-compose down -v
```

## 📘 Deployment Guide

### Local Deployment with Docker

#### Step-by-Step Instructions

**1. Build Docker Images**

```bash
# Build all services
docker-compose build

# Build specific service
docker-compose build backend
docker-compose build frontend
docker-compose build nginx
```

**2. Start Services**

```bash
# Start in foreground (with logs)
docker-compose up

# Start in background (detached mode)
docker-compose up -d

# Start with rebuild
docker-compose up --build
```

**3. Verify Deployment**

```bash
# Check container status
docker-compose ps

# View logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f nginx
```

**4. Test the Application**

- **Frontend**: http://localhost
- **Backend API**: http://localhost/api/tutorials
- **Health Check**: http://localhost/health

### Production Deployment

For production deployment on cloud platforms (AWS, Azure, GCP), follow these additional steps:

#### Ubuntu/Linux Server

**1. Install Docker Engine**

```bash
# Update package index
sudo apt-get update

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Install Docker Compose
sudo apt-get install docker-compose-plugin
```

**2. Clone and Deploy**

```bash
# Clone repository
git clone https://github.com/srinukongani15/crud-dd-task-mean-app.git
cd crud-dd-task-mean-app

# Start application
sudo docker-compose up -d

# Check status
sudo docker-compose ps
```

**3. Configure Firewall**

```bash
# Allow port 80
sudo ufw allow 80/tcp

# Enable firewall
sudo ufw enable
```

## 🔄 CI/CD Pipeline

This project includes a complete CI/CD pipeline using **GitHub Actions**.

### Pipeline Workflow

```mermaid
graph LR
    A[Push to Main] --> B[Build & Test]
    B --> C[Build Docker Images]
    C --> D[Push to Docker Hub]
    D --> E[Deploy]
```

### Pipeline Stages

#### 1. **Build and Test**
   - Checks out code
   - Sets up Docker Buildx
   - Builds backend Docker image
   - Builds frontend Docker image
   - Builds nginx Docker image
   - Tests Docker Compose configuration

#### 2. **Push Images**
   - Logs into Docker Hub
   - Pushes backend image with tags
   - Pushes frontend image with tags
   - Pushes nginx image with tags
   - Tags: `latest` and `<commit-sha>`

#### 3. **Deploy**
   - Deployment info and verification
   - Ready for cloud deployment

### CI/CD Configuration

**File**: `.github/workflows/ci-cd.yml`

The workflow triggers on:
- Push to `main` or `master` branch
- Pull requests to `main` or `master` branch
- Manual workflow dispatch

### Required GitHub Secrets

Configure the following secrets in your GitHub repository:

| Secret Name | Description |
|-------------|-------------|
| `DOCKER_USERNAME` | Your Docker Hub username |
| `DOCKER_PASSWORD` | Your Docker Hub password or access token |

**To add secrets:**

1. Go to your GitHub repository
2. Click **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Add `DOCKER_USERNAME` and `DOCKER_PASSWORD`

### Viewing CI/CD Execution

After pushing code to GitHub:

1. Go to **Actions** tab in your repository
2. Click on the latest workflow run
3. View build logs, test results, and deployment status

## 🐳 Docker Configuration

### Project Structure

```
crud-dd-task-mean-app/
├── backend/
│   ├── Dockerfile              # Backend container definition
│   ├── .dockerignore          # Files to exclude from build
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── Dockerfile              # Multi-stage frontend build
│   ├── .dockerignore
│   ├── nginx.conf             # Frontend nginx config
│   └── package.json
├── nginx/
│   ├── Dockerfile              # Reverse proxy container
│   └── nginx.conf             # Reverse proxy routing
└── docker-compose.yml          # Orchestration configuration
```

### Docker Images

#### Backend Image

**Base**: `node:18-alpine`  
**Size**: ~180MB  
**Exposed Port**: 8080 (internal)

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 8080
CMD ["node", "server.js"]
```

#### Frontend Image

**Base**: `node:18-alpine` (build), `nginx:alpine` (serve)  
**Size**: ~40MB (final)  
**Exposed Port**: 4200 (internal)

Multi-stage build:
1. **Build Stage**: Compiles Angular app
2. **Serve Stage**: Serves with Nginx

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Serve
FROM nginx:alpine
COPY --from=build /app/dist/angular-15-crud /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 4200
```

#### Nginx Reverse Proxy Image

**Base**: `nginx:alpine`  
**Size**: ~25MB  
**Exposed Port**: 80 (public)

```dockerfile
FROM nginx:alpine
RUN rm /etc/nginx/nginx.conf
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
```

### Docker Compose Configuration

**Services Orchestration:**

```yaml
services:
  mongodb:     # Database
  backend:     # API Server (depends on mongodb)
  frontend:    # Angular App (depends on backend)
  nginx:       # Reverse Proxy (depends on backend, frontend)
```

**Port Mapping:**

| Service | Container Port | Host Port | Access |
|---------|---------------|-----------|--------|
| nginx | 80 | 80 | Public |
| frontend | 4200 | - | Internal |
| backend | 8080 | - | Internal |
| mongodb | 27017 | 27017 | Public (for DB clients) |

**Volumes:**

- `mongodb_data:/data/db` - Persistent MongoDB storage

## 🌐 Nginx Setup

### Reverse Proxy Configuration

The Nginx reverse proxy provides:

1. **Single Entry Point**: All traffic enters through port 80
2. **Intelligent Routing**: 
   - `/api/*` → Backend API
   - `/*`  → Frontend Angular App
3. **Load Balancing Ready**: Upstream definitions for scaling
4. **Health Checks**: `/health` endpoint for monitoring

### Routing Rules

| Request Path | Proxied To | Description |
|-------------|------------|-------------|
| `/api/*` | backend:8080 | All API requests |
| `/*` | frontend:4200 | Angular SPA routes |
| `/health` | nginx | Health check endpoint |

### Key Configuration

**File**: `nginx/nginx.conf`

```nginx
upstream backend {
    server backend:8080;
}

upstream frontend {
    server frontend:4200;
}

server {
    listen 80;
    
    # API routes → backend
    location /api/ {
        proxy_pass http://backend/api/;
    }
    
    # All other routes → frontend
    location / {
        proxy_pass http://frontend/;
    }
    
    # Health check
    location /health {
        return 200 "healthy\n";
    }
}
```

## 📸 Application Screenshots

### 1. Tutorial List (Empty State)

![Tutorials List Empty](docs/screenshots/tutorials-list-empty.png)

*Initial state showing empty tutorials list with search functionality*

### 2. Tutorial Submitted Successfully

![Tutorial Submitted](docs/screenshots/tutorial-submitted-success.png)

*Success message after creating a new tutorial*

### 3. Tutorials List with Data

![Tutorials List with Data](docs/screenshots/tutorials-list-with-data.png)

*Tutorial list displaying created entries*

## 📚 API Documentation

### Base URL

```
http://localhost/api/tutorials
```

### Endpoints

#### Get All Tutorials

```http
GET /api/tutorials
```

**Response:**
```json
[
  {
    "_id": "507f1f77bcf86cd799439011",
    "title": "Tutorial Title",
    "description": "Tutorial Description",
    "published": false
  }
]
```

#### Get Tutorial by ID

```http
GET /api/tutorials/:id
```

#### Create New Tutorial

```http
POST /api/tutorials
Content-Type: application/json

{
  "title": "New Tutorial",
  "description": "Description here"
}
```

#### Update Tutorial

```http
PUT /api/tutorials/:id
Content-Type: application/json

{
  "title": "Updated Title",
  "description": "Updated Description",
  "published": true
}
```

#### Delete Tutorial

```http
DELETE /api/tutorials/:id
```

#### Delete All Tutorials

```http
DELETE /api/tutorials
```

#### Search by Title

```http
GET /api/tutorials?title=keyword
```

## 🔧 Troubleshooting

### Common Issues

#### Port Already in Use

**Problem**: Cannot start containers - port 80 is in use

**Solution**:
```bash
# Check what's using port 80
netstat -ano | findstr :80

# Stop the service or change nginx port in docker-compose.yml
```

#### Frontend Not Loading

**Problem**: Blank page or old content

**Solution**:
```bash
# Hard refresh browser
Ctrl + Shift + R

# Clear browser cache and rebuild frontend
docker-compose down
docker-compose build --no-cache frontend
docker-compose up -d
```

#### API Not Working

**Problem**: 404 or CORS errors

**Solution**:
- Verify nginx is routing correctly: `docker-compose logs nginx`
- Check backend is running: `docker-compose logs backend`
- Test API directly: `curl http://localhost/api/tutorials`

#### Database Connection Failed

**Problem**: Backend can't connect to MongoDB

**Solution**:
```bash
# Check MongoDB is running
docker-compose ps

# View MongoDB logs
docker-compose logs mongodb

# Restart services
docker-compose restart backend mongodb
```

### Useful Commands

```bash
# View all container logs
docker-compose logs -f

# Restart specific service
docker-compose restart backend

# Rebuild single service
docker-compose up -d --build frontend

# Execute command in container
docker-compose exec backend sh

# Remove all containers and volumes
docker-compose down -v --rmi all
```

## 📁 Project Structure

```
crud-dd-task-mean-app/
├── .github/
│   └── workflows/
│       └── ci-cd.yml          # GitHub Actions workflow
├── backend/
│   ├── app/
│   │   ├── config/
│   │   │   └── db.config.js   # MongoDB connection
│   │   ├── controllers/
│   │   │   └── tutorial.controller.js
│   │   ├── models/
│   │   │   └── tutorial.model.js
│   │   └── routes/
│   │       └── turorial.routes.js
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── models/
│   │   │   └── services/
│   │   │       └── tutorial.service.ts
│   │   └── index.html
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
├── nginx/
│   ├── Dockerfile
│   └── nginx.conf
├── docs/
│   └── screenshots/
│       ├── tutorials-list-empty.png
│       ├── tutorial-submitted-success.png
│       └── tutorials-list-with-data.png
├── .gitignore
├── docker-compose.yml
└── README.md
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Srinu Kongani**

- GitHub: [@srinukongani15](https://github.com/srinukongani15)
- Repository: [crud-dd-task-mean-app](https://github.com/srinukongani15/crud-dd-task-mean-app)

## 🙏 Acknowledgments

- Built with the MEAN stack
- Docker for containerization
- Nginx for reverse proxy
- GitHub Actions for CI/CD automation

---

**⭐ If you found this project helpful, please give it a star!**
