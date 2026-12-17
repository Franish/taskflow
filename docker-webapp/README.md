# Docker Web App

A small Flask web app packaged for Docker.

## Run with Docker Compose

```bash
docker compose up --build
```

Open http://localhost:5000 in your browser.

Health endpoint: http://localhost:5000/health

## Run with Docker commands

```bash
docker build -t docker-webapp .
docker run -d --name docker-webapp -p 5000:5000 docker-webapp
```

Stop and remove the container:

```bash
docker stop docker-webapp
docker rm docker-webapp
```
