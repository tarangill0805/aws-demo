# FRAME — Mini HTML/CSS Website

A small responsive landing page built with plain HTML and CSS and served by Nginx in Docker.

## Run without Docker
Open `index.html` in your browser.

## Build Docker image
```bash
docker build -t frame-website .
```

## Run container
```bash
docker run -d --name frame-site -p 8080:80 frame-website
```

Open: http://localhost:8080

## Useful Docker commands
```bash
docker ps
docker logs frame-site
docker stop frame-site
docker rm frame-site
```
