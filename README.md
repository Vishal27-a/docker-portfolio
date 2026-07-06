# Docker Portfolio Website

A simple static website deployed using Docker and Nginx.

## 🚀 Tech Stack

- HTML5
- CSS3
- JavaScript
- Docker
- Nginx

---

## 📂 Project Structure

```
docker-portfolio/
│
├── index.html
├── style.css
├── script.js
├── Dockerfile
├── .dockerignore
└── README.md
```

---

## 🐳 Dockerfile

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80
```

---

## ⚙️ Build Docker Image

```bash
docker build -t portfolio:v1 .
```

---

## ▶️ Run Docker Container

```bash
docker run -d -p 8090:80 --name portfolio-container portfolio:v1
```

---

## 🌐 Open in Browser

```
http://localhost:8090
```



### Home Page

Add screenshot here.

### Running Container

Add docker ps screenshot here.

---

## 📚 Docker Concepts Covered

- Docker Images
- Docker Containers
- Dockerfile
- Docker Build
- Docker Run
- Port Mapping
- Docker Logs
- Docker Exec
- Docker Volumes
- Docker Networks
- Docker Compose
- .dockerignore

---

## 📖 Useful Commands

```bash
docker build -t portfolio:v1 .

docker images

docker run -d -p 8080:80 --name portfolio-container portfolio:v1

docker ps

docker stop portfolio-container

docker start portfolio-container

docker rm portfolio-container

docker images

docker logs portfolio-container

docker exec -it portfolio-container sh
```

---

## 👨‍💻 Author

Vishal Maurya

B.Tech CSE (Cloud Computing)

Learning Docker, DevOps and Cloud Computing.