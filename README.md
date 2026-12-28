<div align="center">

# ⚙️ DevOps Notes

### My Personal DevOps Playbook: Docker · Jenkins · Kubernetes

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![AWS](https://img.shields.io/badge/AWS_EC2-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/ec2/)

**A working, hands-on reference of the commands and steps I actually use to stand up Docker, Jenkins and Kubernetes on real infrastructure — tested on AWS EC2, not copy-pasted from a tutorial.**

</div>

---

## 🎯 What Is This?

This repo is my own DevOps lab notebook: every folder is a tool I've installed and configured by hand on an EC2 instance, with the exact commands that worked, in the order I ran them. No fluff, no theory — just the steps, so I (or anyone else) can rebuild the same setup from a clean Ubuntu box in minutes.

---

## 📁 What's Inside

| Folder | Covers |
|---|---|
| 🐳 [`Docker/1.How to install Docker on AWS`](./Docker/1.How%20to%20install%20Docker%20on%20AWS) | Installing Docker on an Ubuntu EC2 instance, checking the service, managing the `docker` group, and reading container logs |
| 🤖 [`Jenkis`](./Jenkis) | Installing Java 21 + Jenkins on EC2 from the official apt repo, enabling it on boot, giving the `jenkins` user Docker access, and unlocking the web UI |
| ☸️ [`k8s/KIND Cluster`](./k8s/KIND%20Cluster) | Installing **kind** + `kubectl`, spinning up a local cluster, and running pods, namespaces and Deployments with real YAML + commands |

---

## 🐳 1. Docker on AWS (EC2 / Ubuntu)

```bash
# 1. Update the VM
sudo apt-get update

# 2. Install Docker
sudo apt-get install docker.io

# 3. Check the service is running
sudo systemctl status docker

# 4. List running containers
docker ps

# 5. Run Docker without sudo (add the user, then refresh the session)
sudo usermod -aG docker ubuntu
newgrp docker

# 6. See a container's logs
docker logs <container-id>

# 7. Stream logs live, attached to the terminal
docker attach <container-id>
```

---

## 🤖 2. Jenkins on EC2

```bash
# Step 1 — Install Java (Jenkins needs it)
sudo apt-get update
sudo apt-get install -y fontconfig openjdk-21-jre
java -version   # should print a Java 21 version

# Step 2 — Add the Jenkins repo and install
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/" | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update
sudo apt-get install -y jenkins

# Step 3 — Start Jenkins and enable it on boot
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins --no-pager   # look for "active (running)"

# Step 4 — Let Jenkins build Docker images
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins

# Step 5 — Unlock the UI
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Then open `http://<JENKINS-EC2-PUBLIC-IP>:8080`, paste the password, install the suggested plugins, and create your admin user.

---

## ☸️ 3. Kubernetes with a KIND Cluster

Covers installing **kind** and `kubectl`, creating a local cluster, and the day-to-day commands for pods, namespaces and Deployment YAML — see [`k8s/KIND Cluster`](./k8s/KIND%20Cluster) for the full steps and manifests.

---

## 🛠️ Stack Covered

Docker · Jenkins · Kubernetes (kind) · kubectl · AWS EC2 (Ubuntu)

---

## 📝 Notes

These are personal, working notes — written as I set each tool up, not polished documentation. Commands are copy-paste-ready and tested on an Ubuntu EC2 instance.
