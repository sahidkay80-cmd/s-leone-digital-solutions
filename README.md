# S Leone Digital Solutions

A simple static website used to demonstrate Git/GitHub, Docker and Nginx deployment.

## Run with Docker
```bash
docker build -t sleone-web .
docker run -d --name sleone-web -p 8081:80 sleone-web
```
Open http://localhost:8081

The Ubuntu host Nginx can reverse-proxy port 80 to this container on port 8081.
