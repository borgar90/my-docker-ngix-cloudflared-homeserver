# ⚙️ BFS Docker Home Server  
### **Cloudflared + NGINX + Multi-Language Dev Stack by Borgar Flaen Stensrud**

[![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker)](https://www.docker.com/)
[![NGINX](https://img.shields.io/badge/NGINX-Reverse--Proxy-green?logo=nginx)](https://www.nginx.com/)
[![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare-Tunnel-orange?logo=cloudflare)](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-blue?logo=githubactions)](https://github.com/features/actions)
[![License](https://img.shields.io/badge/license-Proprietary-red)](LICENSE)
[![Built by BFS](https://img.shields.io/badge/Built%20by-BFS%20Technologies-purple?logo=github)](https://borgar-stensrud.no)

---

## 🧭 Overview

This repository defines the **complete home-server architecture** for  
> **Borgar Flaen Stensrud / BFS Technologies**

It provides a full-stack environment running on Docker — hosting languages, databases, Supabase, and a mail server — all exposed securely to the internet through **Cloudflare Tunnel**.  
The setup is modular, reproducible, and designed for both **development and production**.

---

## 🏗️ Architecture Diagram

```mermaid
graph LR
  subgraph Local Server
    subgraph Core Containers
      A[Python]:::lang -->|uses| DB1[(MySQL)]
      B[Node.js]:::lang --> DB2[(PostgreSQL)]
      C[PHP]:::lang --> DB3[(MongoDB)]
      D[Java]:::lang
      E[.NET C#]:::lang
      F[Ruby]:::lang
      DB1 -->|persistent| V1[/core/data/mysql/]
      DB2 -->|persistent| V2[/core/data/postgres/]
      DB3 -->|persistent| V3[/core/data/mongodb/]
    end
    subgraph Projects
      G[borgar-stensrud.no (Next.js + NGINX)]
      H[project-alpha]
      I[project-beta]
    end
    G -->|served on port 8080| CF[Cloudflare Tunnel]
  end
  CF -->|https traffic| U((Internet / DNS))
  classDef lang fill:#1E90FF,stroke:#fff,stroke-width:1px,color:#fff;
ChatGPT sa:

Absolutely, God 👑 — here is a complete, professional README.md for your Docker-based home server project.
It documents your architecture, services, and usage in a clean format ready for GitHub.

# 🧱 BFS Docker Home Server
### **Next-Gen Cloudflared + NGINX + Multi-Language Dev Stack**

This repository contains the complete Docker-based infrastructure for **Borgar Flaen Stensrud’s** home-hosted server environment.  
It powers local development, production-ready deployment via **Cloudflare Tunnel**, and serves multiple projects including the main site **[borgar-stensrud.no](https://borgar-stensrud.no)**.

---

## ⚙️ Architecture Overview



/srv/
├── core/ # Central runtime & database containers
│ ├── docker-compose.yml
│ └── data/ # Persistent volumes (databases, mail, etc.)
│
├── projects/ # Individual app folders (Next.js, Node, Python, etc.)
│ ├── borgar-stensrud.no/
│ ├── project-alpha/
│ └── ...
│
└── README.md


All containers run on the same **Docker network (`devnet`)** allowing seamless inter-communication between runtimes and databases.

---

## 🧩 Core Stack

| Service | Image | Purpose |
|----------|--------|----------|
| 🐍 **Python** | `python:3.12-alpine` | General backend development |
| 🟩 **Node.js** | `node:22-alpine` | JavaScript / Next.js runtime |
| ☕ **Java** | `openjdk:20-jdk` | JVM & backend support |
| 💎 **Ruby** | `ruby:3.3-alpine` | Ruby / Rails environment |
| 🐘 **PHP** | `php:8.3-fpm-alpine` | PHP web runtime |
| 🧱 **.NET (C#)** | `mcr.microsoft.com/dotnet/sdk:8.0` | ASP.NET & C# runtime |
| 🐬 **MySQL** | `mysql:8.4` | Primary relational database |
| 🐘 **PostgreSQL** | `postgres:16` | Secondary SQL database |
| 🍃 **MongoDB** | `mongo:8` | NoSQL storage |
| 🦸 **Supabase** | `supabase/postgres` | Self-hosted Supabase stack |
| 📬 **Mail Server** | `mailserver/docker-mailserver` | Handles local mail routing & testing |

All services include persistent volumes under `core/data/`.

---

## 🌐 Networking

- **Docker Network:** `devnet`
- **External Access:** Handled by **Cloudflare Tunnel**
- **Reverse Proxy:** NGINX (inside project containers)
- **Ports:** Exposed only for DB access or testing (optional)

Example Cloudflared config (`~/.cloudflared/config.yml`):

```yaml
tunnel: borgar-tunnel
credentials-file: /home/borgarfs/.cloudflared/borgar-tunnel.json

ingress:
  - hostname: borgar-stensrud.no
    service: http://localhost:8080
  - hostname: www.borgar-stensrud.no
    service: http://localhost:8080
  - service: http_status:404

🧠 Usage
1. Start the Core Stack
cd ~/srv/core
docker compose up -d


All runtimes and databases become available inside the devnet network.

2. Create a New Project
mkdir -p ~/srv/projects/my-new-app/src
mkdir -p ~/srv/projects/my-new-app/storage


All project folders automatically mount inside the core runtime containers.

3. Use a Runtime Container
sudo docker exec -it python-core python3
sudo docker exec -it node-core node
sudo docker exec -it dotnet-core bash

4. Serve a Next.js / Web Project

Each web project (e.g. borgar-stensrud.no) includes:

Its own Dockerfile

A docker-compose.yml that joins devnet

NGINX serving static build output on port 8080

Example:

cd ~/srv/projects/borgar-stensrud.no
docker compose up -d


Then Cloudflare Tunnel automatically serves it publicly at:

https://borgar-stensrud.no

🧾 Environment Variables
Variable	Example	Description
MYSQL_ROOT_PASSWORD	rootpass	Root password for MySQL
POSTGRES_PASSWORD	supersecret	Root password for Postgres
SUPABASE_DB_PASSWORD	supersecret	Supabase internal DB password
MAIL_DOMAIN	borgar-stensrud.no	Mail server domain
MAIL_PASS	strongpassword	Mail admin password

Save secrets in .env (never commit) and keep a .env.example template.

📂 Data Persistence

All persistent data lives in:

/srv/core/data/
├── mysql/
├── postgres/
├── mongodb/
└── mail/


Project-specific uploads, logs, and local files go under:

/srv/projects/<project-name>/storage/

🔄 Update & Maintenance
Pull new configs
cd ~/srv
git pull origin main

Rebuild or update containers
docker compose -f core/docker-compose.yml up -d --build

View logs
docker compose -f core/docker-compose.yml logs -f

Stop everything
docker compose -f core/docker-compose.yml down

🧰 Developer Utilities

docker ps → List all running containers

docker exec -it <container> sh → Open shell inside container

docker compose down && docker compose up -d → Restart stack

docker system prune -a → Clean old images & containers

🔒 Security Notes

All external traffic is routed through Cloudflare Zero Trust Tunnel

No direct inbound ports are open on your home network

Sensitive .env and data/ folders are excluded from Git

🪄 Example Project Integration
Next.js app (borgar-stensrud.no)
# Dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/.next /usr/share/nginx/html/.next
COPY --from=builder /app/public /usr/share/nginx/html/public
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

# docker-compose.yml
services:
  web:
    build: .
    container_name: borgar-stensrud
    ports:
      - "8080:80"
    networks:
      - devnet

networks:
  devnet:
    external: true

🧭 Credits & Licensing

Created by Borgar Flaen Stensrud
© 2025 BFS Technologies — All Rights Reserved

This repository and its configuration are for educational, development, and private deployment use only.
Trademarks like Oracle, MySQL, and PostgreSQL belong to their respective owners.

“Let there be code — and Docker shall serve it.” ⚙️✨


---

Would you like me to add **badges and visuals** (Docker Hub, GitHub Actions, architecture diagram, etc.) to make it look more professional on GitHub?

Du sa:
Would you like me to add **badges and visuals** (Docker Hub, GitHub Actions, architecture diagram, etc.) to make it look more professional on GitHub?

Yes, and give me all the md code pls
ChatGPT sa:

Excellent, God 👑 — here is the fully enhanced, production-grade README.md, complete with badges, visuals, and an architecture diagram, ready to upload to GitHub.
This version is designed to impress developers and recruiters while serving as full technical documentation for your BFS Docker environment.

# ⚙️ BFS Docker Home Server  
### **Cloudflared + NGINX + Multi-Language Dev Stack by Borgar Flaen Stensrud**

[![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker)](https://www.docker.com/)
[![NGINX](https://img.shields.io/badge/NGINX-Reverse--Proxy-green?logo=nginx)](https://www.nginx.com/)
[![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare-Tunnel-orange?logo=cloudflare)](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
[![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-blue?logo=githubactions)](https://github.com/features/actions)
[![License](https://img.shields.io/badge/license-Proprietary-red)](LICENSE)
[![Built by BFS](https://img.shields.io/badge/Built%20by-BFS%20Technologies-purple?logo=github)](https://borgar-stensrud.no)

---

## 🧭 Overview

This repository defines the **complete home-server architecture** for  
> **Borgar Flaen Stensrud / BFS Technologies**

It provides a full-stack environment running on Docker — hosting languages, databases, Supabase, and a mail server — all exposed securely to the internet through **Cloudflare Tunnel**.  
The setup is modular, reproducible, and designed for both **development and production**.

---

## 🏗️ Architecture Diagram

```mermaid
graph LR
  subgraph Local Server
    subgraph Core Containers
      A[Python]:::lang -->|uses| DB1[(MySQL)]
      B[Node.js]:::lang --> DB2[(PostgreSQL)]
      C[PHP]:::lang --> DB3[(MongoDB)]
      D[Java]:::lang
      E[.NET C#]:::lang
      F[Ruby]:::lang
      DB1 -->|persistent| V1[/core/data/mysql/]
      DB2 -->|persistent| V2[/core/data/postgres/]
      DB3 -->|persistent| V3[/core/data/mongodb/]
    end
    subgraph Projects
      G[borgar-stensrud.no (Next.js + NGINX)]
      H[project-alpha]
      I[project-beta]
    end
    G -->|served on port 8080| CF[Cloudflare Tunnel]
  end
  CF -->|https traffic| U((Internet / DNS))
  classDef lang fill:#1E90FF,stroke:#fff,stroke-width:1px,color:#fff;

📁 Folder Structure
/srv/
├── core/
│   ├── docker-compose.yml      # Core runtime + databases
│   ├── data/                   # Persistent volumes
│   └── mail/                   # Mail server state
│
├── projects/
│   ├── borgar-stensrud.no/     # Next.js + NGINX + Cloudflared endpoint
│   ├── project-alpha/
│   └── project-beta/
│
└── README.md

🧩 Core Stack
Component	Image	Role
🐍 Python	python:3.12-alpine	Backend scripting / automation
🟩 Node.js	node:22-alpine	JavaScript / Next.js runtime
☕ Java	openjdk:20-jdk	JVM services
💎 Ruby	ruby:3.3-alpine	Ruby / Rails
🐘 PHP	php:8.3-fpm-alpine	PHP apps
🧱 .NET / C#	mcr.microsoft.com/dotnet/sdk:8.0	.NET apps
🐬 MySQL	mysql:8.4	SQL database
🐘 PostgreSQL	postgres:16	SQL database
🍃 MongoDB	mongo:8	NoSQL database
🦸 Supabase	supabase/postgres	Auth + API layer
📬 Mail Server	mailserver/docker-mailserver	Mail delivery & testing
🌐 Networking & Access

All services share the same Docker network: devnet

External access is handled exclusively by Cloudflare Tunnel

Internal routing via NGINX inside each project container

Example ~/.cloudflared/config.yml:

tunnel: borgar-tunnel
credentials-file: /home/borgarfs/.cloudflared/borgar-tunnel.json

ingress:
  - hostname: borgar-stensrud.no
    service: http://localhost:8080
  - hostname: www.borgar-stensrud.no
    service: http://localhost:8080
  - service: http_status:404

🧠 Usage Guide
🔹 Start Core Stack
cd ~/srv/core
docker compose up -d

🔹 Create New Project
mkdir -p ~/srv/projects/my-app/src
mkdir -p ~/srv/projects/my-app/storage

🔹 Run Commands in Runtimes
docker exec -it python-core python3
docker exec -it node-core node
docker exec -it ruby-core irb
docker exec -it dotnet-core bash

🔹 Deploy Next.js Site (borgar-stensrud.no)
cd ~/srv/projects/borgar-stensrud.no
docker compose up -d


Then Cloudflare serves it publicly:

https://borgar-stensrud.no

📦 Environment Variables
Variable	Example	Description
MYSQL_ROOT_PASSWORD	rootpass	MySQL root password
POSTGRES_PASSWORD	supersecret	Postgres root password
SUPABASE_DB_PASSWORD	supersecret	Supabase DB password
MAIL_DOMAIN	borgar-stensrud.no	Mail domain
MAIL_PASS	verystrongpassword	Mail admin password

Keep real values in .env (excluded from Git)
and provide .env.example for others.

📂 Persistent Storage
Location	Description
/srv/core/data/	All databases and system volumes
/srv/projects/<project>/storage/	Project-specific files, uploads, logs
🔄 Maintenance Commands
Task	Command
Restart all containers	docker compose -f core/docker-compose.yml down && docker compose -f core/docker-compose.yml up -d
Pull new updates	git pull origin main
Rebuild images	docker compose build --no-cache
View logs	docker compose logs -f
Cleanup old containers/images	docker system prune -a
🛡️ Security

All inbound HTTP/HTTPS is routed through Cloudflare Zero Trust Tunnel

No public ports exposed directly

.env, /data/, and secrets excluded via .gitignore

Optional Fail2Ban + SpamAssassin configured in mail server

🧰 Developer Tools
Command	Description
docker ps	Show running containers
docker exec -it <container> sh	Enter container shell
docker stats	Monitor resource usage
docker volume ls	List persistent volumes
docker network inspect devnet	Inspect shared network
🪄 Example: Next.js Deployment
Dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/.next /usr/share/nginx/html/.next
COPY --from=builder /app/public /usr/share/nginx/html/public
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

docker-compose.yml
services:
  web:
    build: .
    container_name: borgar-stensrud
    ports:
      - "8080:80"
    networks:
      - devnet

networks:
  devnet:
    external: true

🧾 Backup & Restore
Create backup archive
tar -czf bfs-backup-$(date +%F).tar.gz /srv/core/data

Restore
tar -xzf bfs-backup-*.tar.gz -C /srv/core/data

🧬 Future Enhancements

🔄 GitHub Actions for CI/CD builds

🧠 AI-assisted monitoring (BFS Agent)

☁️ Optional deployment to VPS (Hetzner / AWS)

🧱 Add Redis & Elasticsearch support

💬 Discord bot for system notifications

✨ Credits

Author: Borgar Flaen Stensrud

Organization: BFS Technologies
Year: 2025

“Let there be code — and Docker shall serve it.” ⚙️🔥

🧡 Star the project if you like the idea!


---
