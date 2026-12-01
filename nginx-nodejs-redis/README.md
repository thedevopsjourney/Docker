<h1 align="center">🐳 Nginx + Node.js + Redis</h1>

<p align="center">
  A multi-container app with <b>Docker Compose</b>: Nginx load balances two Node.js containers that share one Redis.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Container-Docker%20Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose">
  <img src="https://img.shields.io/badge/Proxy-Nginx-009639?logo=nginx&logoColor=white" alt="Nginx">
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Database-Redis-DC382D?logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Status-Learning-blue" alt="Status">
</p>

---

## 📁 Project Structure

```
.
├── README.md
├── compose.yaml
├── nginx
│   ├── Dockerfile
│   └── nginx.conf
└── web
    ├── Dockerfile
    ├── package.json
    └── server.js
```

| File | Description |
|---|---|
| 📄 `README.md` | Project overview and usage |
| 🧩 `compose.yaml` | Defines the 4 services, ports, and start order |
| 🐳 `nginx/Dockerfile` | Builds the Nginx image and copies in the config |
| ⚙️ `nginx/nginx.conf` | `upstream` block that lists `web1` and `web2` |
| 🐳 `web/Dockerfile` | Builds the Node.js image |
| 🟢 `web/server.js` | Node.js app that counts visits in Redis |

---

## 🧠 How It Works

```
Browser ──▶ Nginx :80 ──┬──▶ web1 :5000 ──┐
                        └──▶ web2 :5000 ──┴──▶ Redis :6379
```

| Service | Role | Host port → container port |
|---|---|---|
| 🟩 `nginx` | Receives requests and balances them (round-robin) | `80 → 80` |
| 🟢 `web1` | Node.js app, copy 1 | `81 → 5000` |
| 🟢 `web2` | Node.js app, copy 2 | `82 → 5000` |
| 🟥 `redis` | Shared visit counter | `6379 → 6379` |

- Compose puts all services on one network, so they reach each other **by service name** (`web1`, `web2`, `redis`).
- Nginx sends traffic to `web1:5000` and `web2:5000` over that network. The host ports 81 and 82 are only for testing a single backend.
- `depends_on` starts `web1` and `web2` before `nginx`.
- `restart: on-failure` restarts a web container if it crashes.

---

## ⚙️ Prerequisites

- 🐧 Linux / Ubuntu / WSL / AWS EC2
- 🐳 Docker installed (see the [main README](../README.md))
- 🧩 Docker Compose
