# Dockerized 2048 Game

This project demonstrates containerization of an open-source 2048 web game using Docker and Nginx.

## What I Did
- Wrote the Dockerfile
- Built Docker image
- Ran and exposed containerized application
- Pushed image to Docker Hub

## Note
Application source code is from an open-source GitHub repository.
Containerization and Dockerfile implementation are done by me.

## How to Run
```bash
docker build -t 2048-game .
docker run -d -p 8080:80 2048-game

# docker-2048-game
