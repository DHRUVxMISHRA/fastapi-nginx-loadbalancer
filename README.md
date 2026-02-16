# 🚀 FastAPI + NGINX Load Balancer using Docker Compose

> Production-style microservices deployment using FastAPI, NGINX, Docker & AWS EC2.

---

## 📌 Project Overview

This project demonstrates how to:

- Deploy **two FastAPI application containers**
- Configure **NGINX as a reverse proxy**
- Implement **load balancing (Round Robin)**
- Orchestrate services using **Docker Compose**
- Deploy on **AWS EC2 (RedHat Linux)**

This architecture simulates a real-world microservices environment.

---

## 🏗 Architecture

                    Internet
                ↓
    EC2 Public IP (Port 80 Open)
                ↓
     NGINX (Reverse Proxy Container)
                ↓
        Docker Internal Network
          ↓               ↓
    FastAPI App 1     FastAPI App 2
      (Port 8000)       (Port 8000)



### Key Points

- Only **NGINX is exposed** to the host.
- FastAPI containers are internal services.
- Load balancing uses **Round Robin algorithm (default in NGINX)**.
- Hostname returned in response helps verify traffic distribution.

---

## 📂 Project Structure

assignment3/
│
├── app.py
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
└── README.md


---

## 🐳 Technologies Used

- FastAPI
- Uvicorn
- NGINX
- Docker
- Docker Compose
- AWS EC2 (RedHat)
- Git & GitHub

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

git clone https://github.com/YOUR_USERNAME/fastapi-nginx-loadbalancer.git
cd fastapi-nginx-loadbalancer

2️⃣ Build and Run Services
docker compose up --build


This will:

Build FastAPI image

Create app1 and app2 containers

Create nginx container

Create Docker network automatically

3️⃣ Open in Browser
http://<EC2-PUBLIC-IP>


Make sure port 80 is open in AWS Security Group.

🔐 AWS Security Group Configuration

Inbound Rules Required:

Type	Port	Source
SSH	22	Your IP
HTTP	80	0.0.0.0/0

Without opening port 80, the application will not be accessible.

🔁 Load Balancing Verification

Each FastAPI container returns its hostname:

{
  "message": "Hello from FastAPI",
  "hostname": "container-id"
}


Refresh the browser multiple times.

If hostname alternates between two values:

✅ Load balancing is working
✅ Traffic is distributed between containers

🧠 How Load Balancing Works

NGINX configuration:

upstream fastapi_servers {
    server app1:8000;
    server app2:8000;
}


NGINX forwards incoming requests to the upstream group using:

➡ Round Robin algorithm (default)

This ensures equal distribution of traffic.

🐳 Important Docker Concepts Used
Port Mapping
HOST_PORT:CONTAINER_PORT


Example:

80:80

expose vs ports

expose → Internal Docker communication only

ports → Exposes service to host machine

🛠 Common Errors & Solutions
❌ Site can't be reached

✔ Open port 80 in AWS Security Group

❌ 502 Bad Gateway

✔ Ensure service names in nginx.conf match docker-compose.yml

❌ YAML error

✔ Check indentation (2 spaces required)

🎯 What This Project Demonstrates

Microservices architecture

Container isolation

Reverse proxy configuration

Load balancing

Docker networking

Cloud deployment

Infrastructure as Code mindset


👨‍💻 Author

Dhruv Mishra
