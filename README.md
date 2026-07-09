# 🚀 Flask MySQL Docker App

A simple **two-tier web application** built using **Flask**, **MySQL**, and **Docker**. Users can submit messages through the web interface, and the messages are stored in a MySQL database.

---

## ✨ Features

- 🐍 Flask backend
- 🗄️ MySQL database integration
- 🐳 Docker & Docker Compose support
- ⚡ Automatic database table creation
- 💬 Simple message submission interface

---

## 🛠️ Tech Stack

- 🐍 Python (Flask)
- 🗄️ MySQL
- 🐳 Docker
- 📦 Docker Compose

---

## 📂 Project Structure

```text
.
├── app.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── templates/
└── README.md
```

---

## ⚙️ Getting Started

### 📥 Clone the Repository

```bash
git clone https://github.com/ibrahimirshad163/two-tier-flask-app.git
cd two-tier-flask-app
```

### 📝 Create a `.env` File

```env
MYSQL_HOST=mysql
MYSQL_USER=root
MYSQL_PASSWORD=admin
MYSQL_DB=mydb
```

---

## ▶️ Run with Docker Compose

```bash
docker-compose up --build
```

---

## 🌐 Access the Application

- 💻 Frontend: http://localhost
- ⚙️ Backend: http://localhost:5000

---

## 🐳 Run Without Docker Compose

### 1️⃣ Build the Docker Image

```bash
docker build -t flaskapp .
```

### 2️⃣ Create a Docker Network

```bash
docker network create twotier
```

### 3️⃣ Start MySQL Container

```bash
docker run -d --name mysql \
-v mysql-data:/var/lib/mysql \
--network=twotier \
-e MYSQL_DATABASE=mydb \
-e MYSQL_ROOT_PASSWORD=admin \
-p 3306:3306 \
mysql:5.7
```

### 4️⃣ Start Flask Container

```bash
docker run -d --name flaskapp \
--network=twotier \
-e MYSQL_HOST=mysql \
-e MYSQL_USER=root \
-e MYSQL_PASSWORD=admin \
-e MYSQL_DB=mydb \
-p 5000:5000 \
flaskapp:latest
```

---

## 🛑 Stop the Application

```bash
docker-compose down
```

---

## 👨‍💻 Author

**Ibrahim Irshad**

🔗 GitHub: https://github.com/ibrahimirshad163

---
