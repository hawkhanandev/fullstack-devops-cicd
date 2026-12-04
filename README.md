# Full-Stack DevOps CI/CD — Expense Tracker

> A MERN-style expense tracker shipped through a complete local DevOps toolchain: **Git → Jenkins → SonarQube → Docker → Docker Compose**. Jenkins and SonarQube themselves run as containers, and Jenkins drives the host's Docker engine to build and deploy the app.

[![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![SonarQube](https://img.shields.io/badge/Quality-SonarQube-4E9BCD?logo=sonarqube&logoColor=white)](https://www.sonarsource.com/products/sonarqube/)
[![Docker](https://img.shields.io/badge/Container-Docker%20Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933?logo=nodedotjs&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/DB-MongoDB-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)

---

## What this project demonstrates

- A full-stack app (React + Express + MongoDB) with a REST API and health endpoint
- **Custom Jenkins image** with Node.js 20, Docker CLI, Docker Compose and `sonar-scanner` preinstalled
- **Docker-outside-of-Docker**: Jenkins builds and runs containers through the mounted host Docker socket
- A **declarative Jenkinsfile** with timestamps, a 45-minute timeout and explicit checkout
- **Lint → build → SonarQube scan → Docker build → deploy** on every pipeline run
- **Separate Compose files** for the toolchain, the app, and production overrides (restart policies + health checks)
- A **Git feature-branch workflow** (`dev` → `main` via pull requests) with webhook-triggered builds
- Helper scripts to install Docker on Ubuntu and to deploy locally with health-check polling

---

## Architecture

```mermaid
flowchart LR
    Dev["👨‍💻 Developer"] -->|"git push (dev)"| GH["GitHub"]
    GH -->|webhook| J

    subgraph Docker["Docker host"]
        J["Jenkins<br/>:8080"]
        SQ["SonarQube<br/>:9000"]

        subgraph App["Application stack"]
            C["Client<br/>React + Nginx :3000"]
            S["Server<br/>Express :5000"]
            M[("MongoDB 7")]
        end
    end

    J -->|scan| SQ
    J -->|"docker-compose build / up"| App
    C -.->|"REST /api"| S --> M
```

## Pipeline stages

| # | Stage | What happens |
|---|---|---|
| 1 | Checkout | Pull the commit that triggered the build |
| 2 | Install dependencies | `npm install` for server and client |
| 3 | Lint and build frontend | `oxlint` + `vite build` — fails fast on lint errors |
| 4 | SonarQube Analysis | Scan `client/src` and `server`, authenticated with a Jenkins secret |
| 5 | Build Docker images | Build `server` and `client` images with Compose |
| 6 | Deploy | `docker-compose up -d` — replaces the running containers |

---

## API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `GET` | `/api/expenses` | List expenses |
| `POST` | `/api/expenses` | Create an expense |
| `PUT` | `/api/expenses/:id` | Update an expense |
| `DELETE` | `/api/expenses/:id` | Delete an expense |

---

## Repository structure

```
.
├── Jenkinsfile                      # 6-stage declarative pipeline
├── sonar-project.properties         # SonarQube project config
├── install-docker.sh                # Installs Docker Engine on Ubuntu/Debian
└── expense-tracker/
    ├── docker-compose.yml           # Full toolchain: app + Jenkins + SonarQube
    ├── docker-compose.app.yml       # App only (used by the pipeline)
    ├── docker-compose.prod.yml      # Production overrides: restart + health checks
    ├── Dockerfile.jenkins           # Jenkins + Node 20 + Docker CLI + sonar-scanner
    ├── deploy-local.sh              # Build, start and wait for /api/health
    ├── client/                      # React + Vite frontend (multi-stage → Nginx)
    └── server/                      # Express + Mongoose REST API
```

---

## Getting started

### Prerequisites
- Docker with Docker Compose (or run `./install-docker.sh` on Ubuntu)
- About 4 GB of free RAM (SonarQube needs ~2 GB)

### Run the whole toolchain

```bash
docker compose -f expense-tracker/docker-compose.yml up --build -d
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend health | http://localhost:5000/api/health |
| Jenkins | http://localhost:8080 |
| SonarQube | http://localhost:9000 |

### Set up the pipeline

1. In SonarQube, create a project `expense-tracker` and generate a token.
2. In Jenkins, store the token as a **Secret text** credential with ID `sonarqube-token`.
3. Create a **Pipeline** job using *Pipeline script from SCM*, pointing at this repo and `Jenkinsfile`.
4. Add a GitHub webhook to `http://<jenkins-host>:8080/github-webhook/` for automatic builds.

### Deploy only the app

```bash
cd expense-tracker
./deploy-local.sh
```

---

## What I'd improve next

- Add unit tests and publish coverage to SonarQube (`lcov` path is already configured)
- Add a blocking SonarQube Quality Gate stage
- Push images to a registry and deploy to a cloud host — done in [aws-devops-infrastructure](https://github.com/hawkhanandev/aws-devops-infrastructure)
