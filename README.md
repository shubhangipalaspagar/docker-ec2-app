# 🚀 This project was built as part of my Cloud & DevOps learning journey.


# 🐳 Dockerized Web Application Deployed on AWS EC2

This project demonstrates how to containerize a simple web application using **Docker** and deploy it on an **AWS EC2** instance.  
The Docker image is built locally, pushed to **Docker Hub**, and then pulled and run on an EC2 Ubuntu server.

---

## 📌 Project Overview

- Built a Docker image for a static web application
- Tested the container locally using Docker
- Pushed the image to Docker Hub
- Deployed and ran the container on AWS EC2
- Exposed the application via EC2 security groups

This project showcases hands-on experience with **Docker**, **Linux**, and **AWS EC2**.

---

## 🏗️ Architecture

Local Machine → Docker Image → Docker Hub → AWS EC2 → Live Application

---

## 🛠️ Tech Stack

- **Docker** – Containerization
- **Docker Hub** – Image registry
- **AWS EC2** – Compute service
- **Ubuntu Linux** – Server OS
- **Nginx** – Web server (inside container)
- **HTML** – Web application

---

## ⚙️ Deployment Steps

1. Created a simple HTML application
2. Built a Docker image using Nginx as the base image
3. Ran and tested the container locally
4. Pushed the Docker image to Docker Hub
5. Launched an Ubuntu EC2 instance
6. Installed Docker on EC2
7. Pulled the image from Docker Hub
8. Ran the container and exposed port 80

---

## 🌐 Live Demo

🔗 **Application URL:**  
http://13.232.36.245/

---

## 📸 Screenshots

### ✅ Docker Image Running Locally
![Docker Local](screenshots/live-docker-ec2-demo-app.png)

### 🌍 Application Running on AWS EC2
![EC2 Live](screenshots/docker-ec2-demo.png)


---

## 🔐 Security & Best Practices

- Used SSH key-based authentication for EC2
- Opened only required ports (22, 80)
- No secrets stored in the repository
- Followed least-privilege access principles

---

## 📚 What I Learned

- Docker image creation and container management
- Port mapping and container networking
- Pushing images to Docker Hub
- Installing and running Docker on Linux servers
- Deploying containerized applications on AWS EC2

---

## 👩‍💻 Author

**Shubhangi Palaspagar**  
Aspiring Cloud / DevOps Engineer  

- GitHub: https://github.com/shubhangipalaspagar  
- LinkedIn: https://www.linkedin.com/in/shubhangi-palaspagar-7a512a1a0/

---

⭐ Feel free to star the repository if you found this useful!
