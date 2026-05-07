````md id="nexacloud-readme-docker"
# 🚀 NexaCloud

A modern DevOps & Cloud Services website built using **HTML, CSS, JavaScript, Docker, and Nginx**.

NexaCloud is a futuristic SaaS-style landing page that showcases DevOps engineering, cloud infrastructure, CI/CD automation, Kubernetes deployments, and enterprise cloud solutions.

---

# ✨ Features

✅ Modern Dark Tech UI  
✅ Glassmorphism Design  
✅ Animated Particles Background  
✅ Video Background  
✅ Typing Animation  
✅ 3D Hover Effects  
✅ Dark / Light Mode Toggle  
✅ Floating Navbar  
✅ Live Animated Counters  
✅ Pricing Calculator  
✅ AI Chatbot UI  
✅ Fully Responsive Design  
✅ Dockerized Deployment  
✅ Nginx Web Server  

---

# 🛠 Technologies Used

- HTML5
- CSS3
- JavaScript
- Docker
- Nginx

---

# 📂 Project Structure

```bash
project/
│
├── Dockerfile
├── index.html
└── README.md
````

---

# 🐳 Docker Setup

## 1️⃣ Create Project Folder

```bash id="jtxw45"
mkdir NexaCloud
cd NexaCloud
```

---

## 2️⃣ Create Files

Create:

```bash id="2i6q2n"
index.html
Dockerfile
README.md
```

---

## 3️⃣ Add Dockerfile

Create a file named:

```bash id="xq6nfe"
Dockerfile
```

Add this content:

```dockerfile id="krqrhk"
FROM nginx:latest

COPY index.html /usr/share/nginx/html/

EXPOSE 80
```

---

# 🚀 Build Docker Image

Run:

```bash id="jix3b8"
docker build -t nexacloud .
```

---

# ▶️ Run Container

Run the container:

```bash id="e6yz7i"
docker run -d -p 8080:80 nexacloud
```

---

# 🌐 Open Website

Open in browser:

```text id="vf0yfy"
http://localhost:8080
```

---

# 📦 Docker Commands

## Stop Container

```bash id="4qfxcu"
docker ps
docker stop <container-id>
```

---

## Remove Container

```bash id="p0vxck"
docker rm <container-id>
```

---

## Remove Docker Image

```bash id="l6e4c3"
docker rmi nexacloud
```

---

## Rebuild Container After Changes

```bash id="9y4x4d"
docker build -t nexacloud .
docker run -d -p 8080:80 nexacloud
```

---

# 🔍 Verify Running Containers

```bash id="j7h6tk"
docker ps
```

---

# 📱 Responsive Design

The website is optimized for:

* Desktop
* Laptop
* Tablet
* Mobile Devices

---

# ☁️ Services Included

* Cloud Engineering
* Kubernetes Deployments
* CI/CD Automation
* Infrastructure as Code
* Monitoring & Logging
* Cloud Security
* DevOps Consulting

---

# 🎨 Design Theme

| Element         | Theme       |
| --------------- | ----------- |
| Background      | Dark Navy   |
| Primary Color   | Cyan        |
| Secondary Color | Purple      |
| Accent          | Neon Green  |
| Style           | Modern SaaS |

---

# 🔮 Future Improvements

* Multi-page Architecture
* Backend Integration
* Real AI Chatbot
* Contact Form API
* Kubernetes Deployment
* CI/CD Pipeline
* Cloud Hosting

---

# 👨‍💻 Author

**Muhammad Dawood**

GitHub:
[https://github.com/mdawood28](https://github.com/mdawood28)

---

# 📜 License

This project is open-source and free to use.

---

# ⭐ Support

If you like this project:

⭐ Star the repository
🍴 Fork the repository
🚀 Share with others

---

# 💡 NexaCloud

> “Scaling Infrastructure With Modern DevOps & Cloud Engineering”

```
```
