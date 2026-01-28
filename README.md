# Docker Compose Demo

## Project Overview
This project demonstrates how Docker Compose is used to manage multi-container applications using a single YAML configuration file.

## Tools Used
- Docker
- Docker Compose
- Nginx
- AWS EC2 (Ubuntu)

## Why Docker Compose?
Managing multiple containers with docker run commands becomes complex. Docker Compose simplifies this by defining everything in one file.

## Steps
- Created docker-compose.yml
- Defined services, ports, and volumes
- Started application using docker compose up
- Verified application in browser

## Commands Used
```bash
docker compose up -d
docker compose ps
docker compose down

