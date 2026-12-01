<h1 align="center">🐹 Go Calculator: Multi-Stage Build</h1>

<p align="center">
  The same Go calculator, built in one stage and shipped from another. The final image holds <b>only the binary</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Language-Go-00ADD8?logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Build-Multi--Stage-brightgreen" alt="Multi-stage">
  <img src="https://img.shields.io/badge/Status-Learning-blue" alt="Status">
</p>

---

## 📁 Project Structure

```
golang_multistage_app/
├── Dockerfile
├── README.md
└── calculator.go
```

| File | Description |
|---|---|
| 🐳 `Dockerfile` | Stage 1 compiles the app, and stage 2 copies only the binary into an empty image |
| 🧮 `calculator.go` | The Go calculator source code |

---

## 🧠 How It Works

```
 STAGE 1: build  (ubuntu + Go compiler + calculator.go)
    │   go build  ──▶  /app  (static binary)
    │
    │   COPY --from=build /app /app
    ▼
 STAGE 2: final  (FROM scratch, an empty image)
        only /app
```

Only the **last stage** becomes the final image. Stage 1, with the compiler and the source code, is thrown away after the build.

---

## 🧱 Dockerfile

```dockerfile
#############################################
# BASE IMAGE
#############################################

FROM ubuntu AS build

RUN apt-get update && apt-get install -y golang-go

ENV GO111MODULE=off

COPY . .

RUN CGO_ENABLED=0 go build -o /app .

#############################################
# HERE STARTS THE MAGIC OF MULTI STAGE BUILD
#############################################

FROM scratch

# Copy the compiled binary from the build stage
COPY --from=build /app /app

# Set the entrypoint for the container to run the binary
ENTRYPOINT ["/app"]
```

### 🔍 Dockerfile Explained

| Instruction | What it does |
|---|---|
| `FROM ubuntu AS build` | Starts stage 1 and names it `build` |
| `RUN apt-get update && apt-get install -y golang-go` | Installs the Go compiler (stage 1 only) |
| `ENV GO111MODULE=off` | Builds in the old GOPATH mode, so no `go.mod` file is needed |
| `COPY . .` | Copies the project files, including `calculator.go`, into stage 1 |
| `RUN CGO_ENABLED=0 go build -o /app .` | Compiles a **static** binary. This is required for `scratch`, because it has no libraries |
| `FROM scratch` | Starts stage 2 from a completely **empty** image |
| `COPY --from=build /app /app` | Copies only the binary from stage 1 |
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
cd Docker/golang_multistage_app

# 2. Build the image (Give your Docker Hub username in place of <your-dockerhub-username>)
docker build -t <your-dockerhub-username>/golang-app:multistage .

# 3. Run the container
docker run --rm <your-dockerhub-username>/golang-app:multistage
```

The output is the same as the [single-stage version](../golang_without_multistage_app). Only the image is different.

---

## 📏 Compare the Image Sizes

Build both versions, then compare:

```bash
docker images <your-dockerhub-username>/golang-app
```

| Version | What the final image contains | Size |
|---|---|---|
| ❌ `no-multistage` | Ubuntu, Go compiler, apt cache, source code, binary | **Large** |
| ✅ `multistage` | Only the binary | **Tiny** |

See the layers:

```bash
docker history <your-dockerhub-username>/golang-app:multistage
```

---

## ✅ Benefits

| Benefit | Why |
|---|---|
| 📉 Much smaller image | Faster to pull, push and start |
| 🔒 Smaller attack surface | No shell, no package manager, no compiler in production |
| 🙈 Source code stays out | Only the binary is shipped |
| 📄 One Dockerfile | No separate build and run files |

---

## ⚠️ Things to Know About `scratch`

- There is **no shell**, so `docker exec -it <container> sh` fails. Use `docker logs` to debug.
- There are **no CA certificates**. If your app calls HTTPS sites, copy them in: `COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/`
- The binary **must be static**, which is why `CGO_ENABLED=0` is set.
- The container runs as root. For real projects, add a non-root user.

---

## 🧰 Useful Commands

```bash
docker images                          # compare sizes
docker history <image>                 # see layers
docker build --target build -t test .  # stop at the build stage
docker run --rm <image>                # run and auto-remove
docker rmi <image>                     # remove an image
```

---

## 🧠 What I'm Learning Here

- [x] Multi-stage builds with `FROM ... AS build`
- [x] Copying files between stages with `COPY --from`
- [x] Building a static Go binary with `CGO_ENABLED=0`
- [x] Using the empty `scratch` base image
- [x] Comparing image sizes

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
