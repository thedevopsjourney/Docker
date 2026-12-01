<h1 align="center">🐳 Docker</h1>

<p align="center">
  Docker projects I build while learning <b>containers</b> and <b>DevOps</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Compose-Multi--container-2496ED?logo=docker&logoColor=white" alt="Docker Compose">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Language-Go-00ADD8?logo=go&logoColor=white" alt="Go">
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
├── golang_without_multistage_app/
│   ├── Dockerfile
│   ├── README.md
│   └── calculator.go
├── golang_multistage_app/
│   ├── Dockerfile
│   ├── README.md
│   └── calculator.go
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
| 🧮 [`golang_without_multistage_app`](./golang_without_multistage_app) | Go calculator built and run in a single stage (large image) | Single-stage build, `CGO_ENABLED=0`, `ENTRYPOINT` |
| 🧮 [`golang_multistage_app`](./golang_multistage_app) | The same Go calculator with a multi-stage build (tiny image) | Multi-stage build, `COPY --from`, `scratch` |
| 🔁 [`nginx-nodejs-redis`](./nginx-nodejs-redis) | Nginx load balances two Node.js containers that share one Redis | Docker Compose, networking, port mapping, `depends_on`, restart policy |

Each project folder has its own Dockerfile or `compose.yaml`. The Go projects and `nginx-nodejs-redis` also have their own README with full steps.

---

## 📏 Single-Stage vs Multi-Stage (Go)

| | `golang_without_multistage_app` | `golang_multistage_app` |
|---|---|---|
| Final image contains | Ubuntu, Go compiler, source, binary | Only the binary |
| Image size | Large | Tiny |
| Attack surface | Large | Very small |
| Source code in the image | Yes | No |

Compare them yourself:

```bash
docker images <your-dockerhub-username>/golang-app
```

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

### 1️⃣ hello_world_app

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

### 2️⃣ Go calculator (single-stage and multi-stage)

```bash
cd Docker/golang_without_multistage_app
docker build -t <your-dockerhub-username>/golang-app:no-multistage .

cd ../golang_multistage_app
docker build -t <your-dockerhub-username>/golang-app:multistage .

# Compare the sizes
docker images <your-dockerhub-username>/golang-app

# Run one
docker run --rm <your-dockerhub-username>/golang-app:multistage
```

### 3️⃣ nginx-nodejs-redis

```bash
cd Docker/nginx-nodejs-redis

# Build and start all 4 services in the background
docker compose up -d --build

# Check that they are running
docker compose ps

# Test it (the visit count keeps rising, and web1 / web2 answer in turn)
curl localhost:80

# Stop and remove everything
docker compose down
```

See each project's README for the full steps.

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
docker history <image>        # see the layers and sizes of an image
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
- [x] Writing a Dockerfile
- [x] Building and tagging images
- [x] Running containers and auto-removing them with `--rm`
- [x] Multi-stage builds and the `scratch` image
- [x] Port mapping (host port vs container port)
- [x] Multi-container apps with Docker Compose
- [x] Load balancing with Nginx `upstream`
- [x] Troubleshooting a full disk on EC2

---

## 🔐 Security Notes

- ❌ Never commit Docker Hub passwords, access tokens, `.env` files or `.pem` keys to this repo.
- Don't open database ports (like Redis `6379`) to the internet.
- Prefer small final images (multi-stage builds) and a non-root user (`USER` instruction) in real projects.

---

## 🙏 Credits

`nginx-nodejs-redis` is based on the sample from [docker/awesome-compose](https://github.com/docker/awesome-compose).

---

## 👨‍💻 Author

**Suganthavanan**  
🔗 GitHub: [@im-suganthavanan](https://github.com/im-suganthavanan)  
🐳 Docker Hub: [suganthavanan](https://hub.docker.com/u/suganthavanan)

<p align="center">⭐ If this helped you, give the repo a star!</p>
