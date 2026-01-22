# Jenkins using Docker Compose

This project runs **Jenkins** using **Docker Compose** with persistent data stored in a Docker volume.

The setup is safe for upgrades and container recreation — Jenkins data (jobs, plugins, users, config) is not lost.

---

## Prerequisites

- Docker
- Docker Compose (Docker Desktop already includes it)

Check:

```bash
docker --version
docker compose version
```

## Project Structure

```bash
jenkins-compose/
├── docker-compose.yml
└── README.md
```

## What this setup does?

Runs Jenkins in a Docker container
Exposes Jenkins on port 8080
Persists Jenkins data using a Docker volume
Allows safe stop, start, delete, and upgrade of Jenkins

## Start Jenkins

From the project directory:

```bash
docker compose up -d
```

Open Jenkins in browser:

http://localhost:8080

## Stop Jenkins

```bash
docker compose down
```

⚠️ This stops and removes the container,
✅ but does NOT delete Jenkins data.

## Upgrade Jenkins

docker compose pull
docker compose up -d

This pulls the latest Jenkins image and recreates the container using the same data volume.

## Data Persistence (IMPORTANT)

Jenkins data is stored in a Docker volume mounted at:
/var/jenkins_home

### This includes:

Jobs,
Pipelines,
Plugins,
Users,
Configuration,

⚠️ Do NOT delete the Docker volume, or Jenkins data will be lost.

## Useful Commands

List running containers:

```bash
docker ps
```

List Docker volumes:

```bash
docker volume ls
```

View logs:

```bash
docker compose logs -f
```

### Notes

Containers are disposable
Volumes hold the real data
Docker Compose is the single source of truth

# Summary:

Docker Compose provides a reproducible, safe, and simple way to run Jenkins locally or on a server with persistent data and easy upgrades.
