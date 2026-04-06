# DevOps CI/CD Pipeline — EC2 + Jenkins + Docker + Git

> A production-ready CI/CD pipeline that automatically builds, tests, and deploys a Node.js app to AWS EC2 using Jenkins and Docker.

---

## Architecture

```
Developer → Git Push → GitHub → Jenkins (Webhook) → Docker Build → Deploy to EC2
```

## Tech Stack

| Tool | Purpose |
|------|---------|
| AWS EC2 | Host Jenkins + Deploy app |
| Git / GitHub | Source control + webhook trigger |
| Jenkins | CI/CD automation |
| Docker | Containerize the app |
| Node.js | Sample web application |

---

## Project Structure

```
devops-cicd-project/
├── app/
│   ├── index.js          # Node.js web app
│   ├── package.json
│   └── test/
│       └── app.test.js   # Basic tests
├── docker/
│   └── Dockerfile        # Container definition
├── jenkins/
│   └── Jenkinsfile       # CI/CD pipeline
├── scripts/
│   ├── install-jenkins.sh
│   ├── install-docker.sh
│   └── deploy.sh
├── .github/
│   └── workflows/
│       └── ci.yml        # GitHub Actions (backup CI)
└── README.md
```

---

## Step-by-Step Setup

Follow **STEP 1 → STEP 5** in order.

- [STEP 1 — Launch EC2](./docs/step1-ec2.md)
- [STEP 2 — Install Jenkins](./scripts/install-jenkins.sh)
- [STEP 3 — Install Docker](./scripts/install-docker.sh)
- [STEP 4 — Configure Jenkins Pipeline](./jenkins/Jenkinsfile)
- [STEP 5 — Deploy & Test](./scripts/deploy.sh)

---

## Quick Start (All Steps Below)

### STEP 1 — Launch EC2 on AWS

1. Go to AWS Console → EC2 → Launch Instance
2. Choose: **Ubuntu 22.04 LTS**
3. Instance type: **t2.medium** (Jenkins needs 2GB RAM minimum)
4. Security Group — open these ports:

| Port | Purpose |
|------|---------|
| 22 | SSH |
| 8080 | Jenkins UI |
| 3000 | Node.js App |
| 80 | HTTP (optional) |

5. Create/select a key pair (.pem file) and download it
6. Launch and note the **Public IP**

```bash
# SSH into your EC2
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@YOUR_EC2_IP
```

---

### STEP 2 — Install Jenkins on EC2

```bash
# Run the install script
chmod +x scripts/install-jenkins.sh
./scripts/install-jenkins.sh
```

Or manually:

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Java (Jenkins requires Java 11+)
sudo apt install -y openjdk-17-jdk

# Add Jenkins repo
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Install Jenkins
sudo apt update
sudo apt install jenkins -y

# Start Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins

# Get initial admin password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open browser: `http://YOUR_EC2_IP:8080`
Paste the password and complete setup wizard.

---

### STEP 3 — Install Docker on EC2

```bash
chmod +x scripts/install-docker.sh
./scripts/install-docker.sh
```

Or manually:

```bash
# Install Docker
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io

# Allow Jenkins to run Docker (IMPORTANT)
sudo usermod -aG docker jenkins
sudo usermod -aG docker ubuntu

# Restart Jenkins to apply group change
sudo systemctl restart jenkins

# Verify
docker --version
```

---

### STEP 4 — Configure GitHub Webhook

1. Go to your GitHub repo → **Settings → Webhooks → Add webhook**
2. Payload URL: `http://YOUR_EC2_IP:8080/github-webhook/`
3. Content type: `application/json`
4. Select: **Just the push event**
5. Click **Add webhook**

---

### STEP 5 — Create Jenkins Pipeline

1. Open Jenkins: `http://YOUR_EC2_IP:8080`
2. Click **New Item → Pipeline → OK**
3. Name it: `nodejs-cicd-pipeline`
4. Under **Build Triggers**: check **GitHub hook trigger for GITScm polling**
5. Under **Pipeline**:
   - Definition: **Pipeline script from SCM**
   - SCM: **Git**
   - Repository URL: `https://github.com/YOUR_USERNAME/devops-cicd-project`
   - Script Path: `jenkins/Jenkinsfile`
6. Click **Save**

---

### STEP 6 — Test the Pipeline

```bash
# Make a change, commit and push
echo "# test" >> README.md
git add .
git commit -m "trigger pipeline"
git push origin main
```

Jenkins will automatically:
1. Pull your code
2. Run tests
3. Build Docker image
4. Stop old container
5. Start new container on port 3000

Visit: `http://YOUR_EC2_IP:3000` — your app is live!

---

## How to Verify Everything Works

```bash
# Check Jenkins is running
sudo systemctl status jenkins

# Check Docker containers
docker ps

# Check app logs
docker logs nodejs-app

# Check app is responding
curl http://localhost:3000
curl http://localhost:3000/health
```

---

## Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| Jenkins can't run Docker | `sudo usermod -aG docker jenkins && sudo systemctl restart jenkins` |
| Port 8080 not accessible | Check EC2 Security Group — add inbound rule for port 8080 |
| Webhook not triggering | Check Jenkins URL is public IP, not localhost |
| Docker build fails | Check Dockerfile path in Jenkinsfile matches repo structure |
| App not starting | Run `docker logs nodejs-app` to see error |

---

## What This Proves to Recruiters

This project demonstrates:
- AWS EC2 provisioning and security group configuration
- Jenkins installation, configuration, and pipeline-as-code
- Docker containerization with multi-stage awareness
- Git webhooks for automated CI/CD triggers
- Shell scripting for automation
- Real deployment workflow used in production environments
