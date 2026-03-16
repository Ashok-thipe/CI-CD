# CI/CD Deployment of Flask Backend and Express Frontend using Jenkins on AWS EC2

## Project Overview

This project demonstrates the deployment of a **Flask backend** and an **Express frontend** on a single **Amazon EC2 instance** and the implementation of a **CI/CD pipeline using Jenkins** to automate the deployment process.

The pipeline automatically pulls the latest code from GitHub, installs dependencies, and restarts the applications whenever new changes are pushed to the repository.

---

# Architecture

The deployment architecture consists of the following components:

* **AWS EC2 Instance** – Hosts the applications and Jenkins
* **Flask Application** – Backend service running on port **5000**
* **Express Application** – Frontend service running on port **3000**
* **Jenkins** – CI/CD automation server
* **GitHub** – Source code repository
* **GitHub Webhook** – Triggers Jenkins pipeline on code push

Architecture Flow:

GitHub Repository
↓
Webhook Trigger
↓
Jenkins Pipeline
↓
Pull Latest Code
↓
Install Dependencies
↓
Restart Application (PM2)
↓
Applications Running on EC2

---

# EC2 Instance Setup

## Step 1: Launch EC2 Instance

An Amazon EC2 instance was launched with the following configuration:

* Instance Type: t2.micro
* OS: Ubuntu
* Security Group Ports Opened:

  * 22 (SSH)
  * 3000 (Express)
  * 5000 (Flask)
  * 8080 (Jenkins)

---

# Install Required Dependencies

Update the system:

```
sudo apt update
```

Install Python and pip:

```
sudo apt install python3 python3-pip -y
```

Install Node.js and npm:

```
sudo apt install nodejs npm -y
```

Install Git:

```
sudo apt install git -y
```

Install PM2 Process Manager:

```
sudo npm install pm2 -g
```

---

# Application Deployment

## Clone Repositories

```
git clone https://github.com/YOUR_USERNAME/flask-backend.git
git clone https://github.com/YOUR_USERNAME/express-frontend.git
```

---

# Flask Backend Setup

Navigate to Flask directory:

```
cd flask-backend
```

Install dependencies:

```
pip3 install -r requirements.txt
```

Run Flask using PM2:

```
pm2 start app.py --name flask-app --interpreter python3
```

Flask runs on:

```
http://EC2_PUBLIC_IP:5000
```

---

# Express Frontend Setup

Navigate to Express directory:

```
cd express-frontend
```

Install dependencies:

```
npm install
```

Run Express using PM2:

```
pm2 start server.js --name express-app
```

Express runs on:

```
http://EC2_PUBLIC_IP:3000
```

---

# Jenkins Installation

Install Java (required for Jenkins):

```
sudo apt install openjdk-17-jdk -y
```

Add Jenkins repository:

```
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee \
/usr/share/keyrings/jenkins-keyring.asc > /dev/null
```

```
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null
```

Install Jenkins:

```
sudo apt update
sudo apt install jenkins -y
```

Start Jenkins:

```
sudo systemctl start jenkins
```

Access Jenkins:

```
http://EC2_PUBLIC_IP:8080
```

Retrieve Jenkins admin password:

```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

---

# Jenkins Pipeline Setup

Two Jenkins pipelines were created:

* Flask Deployment Pipeline
* Express Deployment Pipeline

Each pipeline performs the following stages:

1. Pull latest code from GitHub
2. Install dependencies
3. Restart application using PM2

---

# Flask Jenkinsfile

```
pipeline {
    agent any

    stages {

        stage('Clone Repo') {
            steps {
                git 'https://github.com/YOUR_USERNAME/flask-backend.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'pip3 install -r requirements.txt'
            }
        }

        stage('Restart Flask App') {
            steps {
                sh 'pm2 restart flask-app || pm2 start app.py --name flask-app --interpreter python3'
            }
        }

    }
}
```

---

# Express Jenkinsfile

```
pipeline {
    agent any

    stages {

        stage('Clone Repo') {
            steps {
                git 'https://github.com/YOUR_USERNAME/express-frontend.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Restart Express App') {
            steps {
                sh 'pm2 restart express-app || pm2 start server.js --name express-app'
            }
        }

    }
}
```

---

# GitHub Webhook Configuration

A webhook was configured in GitHub to automatically trigger Jenkins pipelines when code is pushed.

Webhook URL:

```
http://EC2_PUBLIC_IP:8080/github-webhook/
```

Trigger Event:

```
Push Events
```

---

# Screenshots

The following screenshots are included in the repository:

* EC2 Instance Running
* Flask Application Running
* Express Application Running
* Jenkins Pipeline Success
* Jenkins Console Output

Screenshots are available in the **/screenshots** directory.

---

# Application URLs

Flask Backend

```
http://EC2_PUBLIC_IP:5000
```

Express Frontend

```
http://EC2_PUBLIC_IP:3000
```

Jenkins Dashboard

```
http://EC2_PUBLIC_IP:8080
```

---

# Technologies Used

* AWS EC2
* Flask (Python)
* Express (Node.js)
* Jenkins
* GitHub
* PM2 Process Manager
* Linux (Ubuntu)

---

# Conclusion

This project demonstrates how CI/CD pipelines can automate deployment processes using Jenkins. The pipeline ensures that every code change pushed to GitHub is automatically deployed to the EC2 instance, reducing manual intervention and improving deployment efficiency.
