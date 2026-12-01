<h1 align="center">🐳 Docker</h1>

<p align="center">
  Docker projects I build while learning <b>containers</b> and <b>DevOps</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Compose-Multi--container-2496ED?logo=docker&logoColor=white" alt="Docker Compose">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Proxy-Nginx-009639?logo=nginx&logoColor=white" alt="Nginx">
  <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20AWS%20EC2-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Status-Learning-blue" alt="Status">
</p>

---

## 📁 Repo Structure

```
Docker/
├── README.md
├── hello_world_app/
│   ├── Dockerfile
│   └── app.py
├── python-web-app/
│   ├── Dockerfile
│   ├── manage.py
│   └── ...
├── portfolio-app/
│   ├── Dockerfile
│   ├── index.html
│   └── assets/
└── nginx-nodejs-redis/
    ├── README.md
    ├── compose.yaml
    ├── nginx/
    └── web/
```

---

## 🧩 Projects

| Project | What it does | Concepts |
|---|---|---|
| 🐍 [`hello_world_app`](./hello_world_app) | Python script that prints `Hello World` in an Ubuntu-based image | Dockerfile, build, run, `--rm` |
| 🌐 [`python-web-app`](./python-web-app) | Django web app running in a container on port 8000 | Port mapping (`-p`), `ALLOWED_HOSTS`, bind mounts, volumes |
| 🎨 [`portfolio-app`](./portfolio-app) | Static HTML/CSS portfolio site served by Nginx | `COPY`, Nginx web root, static sites |
| 🔁 [`nginx-nodejs-redis`](./nginx-nodejs-redis) | Nginx load balances two Node.js containers that share one Redis | Docker Compose, networking, `depends_on`, restart policy |

Each project folder has its own Dockerfile or `compose.yaml`. See the folder for run steps.

---

## ⚙️ Prerequisites

- 🐧 Linux / Ubuntu / WSL / AWS EC2
- 🔑 Docker Hub account (only needed to push images)

### 🐳 Install Docker (Ubuntu)

```bash
# 1. Update package list
sudo apt update

# 2. Install Docker
sudo apt install docker.io -y

# 3. Start Docker and enable it on boot
sudo systemctl enable --now docker

# 4. Run docker without sudo (log out and log in again after this)
sudo usermod -aG docker $USER

# 5. Verify
docker --version
docker run --rm hello-world
```

### 🧩 Install Docker Compose (needed for `nginx-nodejs-redis`)

```bash
sudo apt install -y docker-compose-v2
docker compose version
```

> Use only one Docker installation method on a machine. Mixing `apt` and `snap` Docker creates two separate daemons and hides your images.

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/im-suganthavanan/Docker.git
cd Docker/hello_world_app

# 2. Build the image (Give your Docker Hub username in place of <your-dockerhub-username>)
docker build -t <your-dockerhub-username>/hello-world:v1 .

# 3. Run the container (--rm deletes it after it exits)
docker run --rm <your-dockerhub-username>/hello-world:v1
```

✅ Expected output:

```
Hello World
```

### Run the other projects

```bash
# Static portfolio site (Nginx listens on port 80 inside the container)
cd Docker/portfolio-app
docker build -t <your-dockerhub-username>/my-website:v2 .
docker run -d --name my-website -p 8001:80 <your-dockerhub-username>/my-website:v2

# Multi-container app with Docker Compose
cd Docker/nginx-nodejs-redis
docker compose up -d --build
```

---

## 🧱 Dockerfile Explained (hello_world_app)

| Instruction | What it does |
|---|---|
| `FROM ubuntu:latest` | Uses Ubuntu as the base image |
| `WORKDIR /app` | Sets `/app` as the working directory inside the image |
| `COPY . /app` | Copies project files from the host into the image |
| `RUN apt-get update && apt-get install -y python3 python3-pip` | Installs Python 3 and pip |
| `ENV NAME World` | Sets an environment variable |
| `CMD ["python3", "app.py"]` | Default command that runs when the container starts |

---

## 🧰 Useful Commands

```bash
docker images                 # list local images
docker ps -a                  # list all containers
docker logs <container>       # show a container's output
docker rm <container_id>      # remove a container
docker rmi <image_id>         # remove an image
docker container prune        # remove all stopped containers
docker compose down           # stop a Compose project
```

---

## 🧠 What I'm Learning Here

- [x] What Docker is and how containers differ from VMs
- [x] Installing Docker on Ubuntu
- [x] Fixing the docker socket permission denied error
- [x] Writing a Dockerfile (`COPY`, `CMD`, `ENTRYPOINT`)
- [x] Building and tagging images
- [x] Running containers, port mapping and `--rm`
- [x] Bind mounts and volumes
- [x] Docker networking
- [x] Hosting a static site with Nginx
- [x] Multi-container apps with Docker Compose
- [x] Troubleshooting a full disk on EC2

---

## 🔐 Security Notes

- ❌ Never commit Docker Hub passwords, access tokens, `.env` files or `.pem` keys to this repo.
- Don't open database ports (like Redis `6379`) to the internet.
- Prefer running apps as a non-root user (`USER` instruction) in real projects.

---

## 🙏 Credits

- `nginx-nodejs-redis` is based on the sample from [docker/awesome-compose](https://github.com/docker/awesome-compose).
- `portfolio-app` uses an open-source portfolio template. Add the template author's link here.

---

## 👨‍💻 Author

**Suganthavanan**  
🔗 GitHub: [@im-suganthavanan](https://github.com/im-suganthavanan)  
🐳 Docker Hub: [suganthavanan](https://hub.docker.com/u/suganthavanan)

<p align="center">⭐ If this helped you, give the repo a star!</p>
