# vProfile Multi-Tier Java Application - Dockerized 🚀

This repository contains the professional migration of the **vProfile** application from a VM-based architecture (Vagrant) to a fully containerized microservices stack. I have manually dockerized the core services and orchestrated them using Docker Compose.

## 🏗️ Architecture & Services
The stack is composed of the following core services that I built:

1. **vprodb**: MySQL 8.0 database holding the application schema and data.
2. **vproapp**: Java Spring application running on Tomcat 10 (Artifact built via Maven multi-stage build).
3. **vproweb**: Nginx 1.27 serving as a reverse proxy for the application.

*Additionally, the stack uses official images for Memcached (`vprocache01`) and RabbitMQ (`vprormq01`) to handle caching and messaging.*



---

## 🛠️ How I Built This
- **Custom Dockerfiles**: Wrote specialized Dockerfiles for the Web, App, and Database tiers.
- **Multi-Stage Build**: Optimized the `vproapp` image to ensure a small footprint by separating the Maven build environment from the Tomcat runtime.
- **Port Mapping**: Configured the stack to be accessible via `http://localhost` by mapping port 80 of the Nginx container to the host.
- **Docker Hub**: Published the custom images to Docker Hub for easy deployment.

---

## 🚀 Getting Started

### Prerequisites
- **Docker** & **Docker Compose** installed on your machine.

### 📥 Installation & Setup
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/SalmaEasa/vprofile-Dockerized.git](https://github.com/SalmaEasa/vprofile-Dockerized.git)
   cd vprofile-Dockerized

2. **Run the Application:**
Since the images are already built and pushed, you can simply run:

Bash
docker compose up -d
If you want to build the images locally from the Dockerfiles: docker compose up -d --build

3. **Verify the Status:**
Bash
docker compose ps
Access the Application: Open your browser and navigate to: http://localhost

📂 Project Structure
Dockerfile: Multi-stage build for the Java application.

docker-compose.yml: Orchestration of the 5 services (Web, App, DB, MQ, MC).

Dockerfile/web/nginxvproapp.conf: Nginx configuration to route traffic to the Tomcat service.

src/: Java source code for the vProfile project.

🧹 Cleanup
To stop and remove all containers, networks, and images:

Bash
docker compose down

Developed by Salma Easa