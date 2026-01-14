# Node.js + MongoDB Docker Project

This project demonstrates how to containerize a Node.js backend application with a MongoDB database using Docker and Docker Compose.

---

## 🚀 Tech Stack
- Node.js
- MongoDB
- Docker
- Docker Compose

---

## 📦 Project Structure
node-mongo-docker-app/
├── app/
│ ├── Dockerfile
│ ├── package.json
│ └── server.js
├── docker-compose.yml
└── README.md


---

## 🧩 Architecture
- Node.js backend runs in one container  
- MongoDB runs in a separate container  
- Containers communicate using Docker Compose networking  
- MongoDB data is persisted using Docker volumes  

---

## ▶️ How to Run

```bash
docker-compose up -d

Open in browser:
http://localhost:3000

