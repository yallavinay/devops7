# 🧠 TASK 7 – Deploy and Monitor EC2 Instance using Netdata

## 📋 Objective
This project demonstrates how to **launch an AWS EC2 instance**, install **Docker**, and deploy **Netdata** for real-time monitoring of system and container performance.

---

## ☁️ AWS Setup

### Step 1: Launch EC2 Instance
1. Sign in to the **AWS Management Console** → Navigate to **EC2** → **Launch Instances**.
2. Choose **Ubuntu Server 22.04 LTS (64-bit x86)** as the AMI.
3. Select instance type **t2.micro** (free tier eligible).
4. Create or choose an existing **key pair** (e.g., `netdata-key.pem`).
5. Configure security group:
   - **SSH (TCP 22)** — allow from your IP.
   - **Custom TCP 19999** — allow from your IP (Netdata dashboard port).
6. Click **Launch Instance**.

---

### Step 2: Connect to EC2
```bash
chmod 400 netdata-key.pem
ssh -i netdata-key.pem ubuntu@<PUBLIC_IP>
sudo apt update && sudo apt upgrade -y
sudo apt install -y ca-certificates curl gnupg lsb-release

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Allow current user to run Docker
sudo usermod -aG docker $USER
newgrp docker
sudo docker run -d --name=netdata \
  -p 19999:19999 \
  -v netdataconfig:/etc/netdata \
  -v netdatalib:/var/lib/netdata \
  -v netdatacache:/var/cache/netdata \
  -v /etc/passwd:/host/etc/passwd:ro \
  -v /etc/group:/host/etc/group:ro \
  -v /proc:/host/proc:ro \
  -v /sys:/host/sys:ro \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  --cap-add SYS_PTRACE \
  --cap-add SYS_NICE \
  --restart unless-stopped \
  netdata/netdata:latest
Step 5: Verify Installation

Check if the container is running:

sudo docker ps


To view Netdata logs:

sudo docker logs -f netdataStep 6: Access the Dashboard

Open your browser and visit:

http://<PUBLIC_IP>:19999
