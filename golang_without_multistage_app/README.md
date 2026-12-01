<h1 align="center">🐹 Go Calculator: Without Multi-Stage Build</h1>

<p align="center">
  A Go calculator built and run in <b>one stage</b>. The final image keeps the whole build environment.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Language-Go-00ADD8?logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Build-Single%20Stage-orange" alt="Single stage">
  <img src="https://img.shields.io/badge/Status-Learning-blue" alt="Status">
</p>

---

## 📁 Project Structure

```
golang_without_multistage_app/
├── Dockerfile
├── README.md
└── calculator.go
```

| File | Description |
|---|---|
| 🐳 `Dockerfile` | Installs Go on Ubuntu, compiles the app, and runs it, all in one stage |
| 🧮 `calculator.go` | The Go calculator source code |

---

## 🧱 Dockerfile

```dockerfile
FROM ubuntu AS build

RUN apt-get update && apt-get install -y golang-go

ENV GO111MODULE=off

COPY . .

RUN CGO_ENABLED=0 go build -o /app .

ENTRYPOINT ["/app"]
```

### 🔍 Dockerfile Explained

| Instruction | What it does |
|---|---|
| `FROM ubuntu AS build` | Uses Ubuntu as the base image. The name `build` is not needed here, since there is only one stage |
| `RUN apt-get update && apt-get install -y golang-go` | Installs the Go compiler inside the image |
| `ENV GO111MODULE=off` | Builds in the old GOPATH mode, so no `go.mod` file is needed |
| `COPY . .` | Copies the project files into the image |
| `RUN CGO_ENABLED=0 go build -o /app .` | Compiles `calculator.go` into a static binary at `/app` |
| `ENTRYPOINT ["/app"]` | Runs the binary when the container starts |

---

## ⚙️ Prerequisites

- 🐧 Linux / Ubuntu / WSL / AWS EC2
- 🐳 Docker installed (see the [main README](../README.md))

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/im-suganthavanan/Docker.git
cd Docker/golang_without_multistage_app

# 2. Build the image (Give your Docker Hub username in place of <your-dockerhub-username>)
docker build -t <your-dockerhub-username>/golang-app:no-multistage .

# 3. Run the container
docker run --rm <your-dockerhub-username>/golang-app:no-multistage
```

---

## 📏 Check the Image Size

```bash
docker images <your-dockerhub-username>/golang-app
```

This image is **large**, because it contains Ubuntu, the Go compiler, the apt cache and your source code, even though only the compiled binary is needed to run the app. Compare it with the [multi-stage version](../golang_multistage_app).

---

## ⚠️ Problems With This Approach

| Problem | Why it matters |
|---|---|
| 🐘 Big image | Slower to pull, push and start |
| 🔓 Bigger attack surface | A compiler, shell and many packages are shipped to production |
| 📄 Source code in the image | Anyone who can pull the image can read your code |
| 🧹 Build tools not needed at run time | They only waste space |

The fix is a **multi-stage build**. See [`golang_multistage_app`](../golang_multistage_app).

---

## 🧰 Useful Commands

```bash
docker images                 # list local images
docker history <image>        # see the size of each layer
docker run --rm <image>       # run and auto-remove
docker rmi <image>            # remove an image
```

---

## 🧠 What I'm Learning Here

- [x] Building a Go app inside a Docker image
- [x] Static builds with `CGO_ENABLED=0`
- [x] Why a single-stage image is large
- [x] Using `ENTRYPOINT` to run a binary

---

## 🔐 Security Notes

- ❌ Never commit Docker Hub passwords, access tokens, or `.env` files to this repo.
- Pin a version, like `ubuntu:24.04`, instead of using the default tag in real projects.

---

## 👨‍💻 Author

**Suganthavanan**  
🔗 GitHub: [@im-suganthavanan](https://github.com/im-suganthavanan)  
🐳 Docker Hub: [suganthavanan](https://hub.docker.com/u/suganthavanan)

<p align="center">⭐ If this helped you, give the repo a star!</p>
