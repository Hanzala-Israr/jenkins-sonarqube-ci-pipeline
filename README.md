# Jenkins + SonarQube CI Pipeline for Java Application

## Project Overview

This project demonstrates how to build a **CI pipeline using Jenkins and SonarQube** for a Java-based application (Board Game project).
The pipeline performs **code compilation, static code analysis, and quality gate validation** automatically.

The goal is to ensure that every code change is **analyzed for code quality, bugs, vulnerabilities, and code coverage** before it is accepted.

Key features implemented in this project:

* Jenkins CI Pipeline
* Maven Build Automation
* SonarQube Static Code Analysis
* Quality Gate Validation
* Webhook Integration between SonarQube and Jenkins
* Automated Code Coverage Check

---

# Architecture

```
Developer → GitHub Repository → Jenkins Pipeline
                     │
                     ▼
               Maven Compile
                     |
                     ▼
                Maven Test
                     │
                     ▼
             SonarQube Analysis
                     │
                     ▼
             Quality Gate Check
                     │
                     ▼
               Build Result
```

---

# Technologies Used

| Tool      | Purpose                 |
| --------- | ----------------------- |
| Jenkins   | CI/CD automation server |
| SonarQube | Static code analysis    |
| Maven     | Java build automation   |
| GitHub    | Source code repository  |
| Java      | Application language    |

---

# Prerequisites

Before implementing the pipeline, make sure the following are installed:

* Java JDK (17 recommended)
* Jenkins
* SonarQube Server
* Maven
* Git

---

# Step 1 — Install Java

Update the system and install Java:

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
```

Verify installation:

```bash
java -version
```

---

# Step 2 — Install Jenkins

Add Jenkins repository:

```bash
curl -fsSL https://pkg.jenkins.io/debian/jenkins.io-2023.key | sudo tee \
/usr/share/keyrings/jenkins-keyring.asc > /dev/null
```

Add repository:

```bash
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null
```

Install Jenkins:

```bash
sudo apt update
sudo apt install jenkins -y
```

Start Jenkins:

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

Check status:

```bash
sudo systemctl status jenkins
```

Access Jenkins:

```
http://<server-ip>:8080
```

Retrieve Jenkins admin password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

---

# Step 3 — Install SonarQube

Download SonarQube:

```bash
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.1.69595.zip
```

Unzip the package:

```bash
unzip sonarqube-9.9.1.69595.zip
```

Navigate to the directory:

```bash
cd sonarqube-9.9.1.69595/bin/linux-x86-64
```

Start SonarQube:

```bash
./sonar.sh start
```

Check status:

```bash
./sonar.sh status
```

Access SonarQube dashboard:

```
http://<server-ip>:9000
```

Default login:

```
username: admin
password: admin
```

---

# Step 4 — Install Required Jenkins Plugins

Inside Jenkins go to:

```
Manage Jenkins → Manage Plugins
```

Install the following plugins:

* SonarQube Scanner
* Pipeline
* Git
* Maven Integration

Restart Jenkins after installation.

---

# Step 5 — Configure SonarQube in Jenkins

Go to:

```
Manage Jenkins → Configure System
```

Find **SonarQube Servers** section.

Add new SonarQube server:

```
Name: SonarQube
Server URL: http://<server-ip>:9000
```

Generate token from SonarQube:

```
SonarQube → My Account → Security → Generate Token
```

Add this token in Jenkins credentials.

---

# Step 6 — Configure Maven in Jenkins

Navigate to:

```
Manage Jenkins → Global Tool Configuration
```

Add Maven installation:

```
Name: maven3
Install automatically
```

---

# Step 7 — Create Jenkins Pipeline

Create a new pipeline job:

```
New Item → Pipeline
```

Connect it to your GitHub repository.

Example pipeline stages include:

* Git checkout
* Maven compilation
* Maven Testing
* SonarQube code analysis
* Quality Gate check
* Maven Build

---

# Jenkinsfile

```groovy
pipeline {
    agent any
    
    tools{
        maven 'maven3'
    }
    environment{
        SCANNER_HOME= tool 'sonar-scanner'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Hanzala-Israr/jenkins-multibranch-boardgame.git'
            }
        }
        
        stage('Compilation') {
            steps {
                sh 'mvn compile'
            }
        }
        
        stage('Testing') {
            steps {
                sh 'mvn test'
            }
        }
        
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar') {
                  sh ''' $SCANNER_HOME/bin/sonar-scanner -Dsonar.projectName=Boardgame \
                  -Dsonar.projectKey=Boardgame \
                  -Dsonar.java.binaries=target '''
                }
            }
        }
        
        stage('Quality Gate Check') {
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    waitForQualityGate abortPipeline: false, credentialsId: 'sonar-token'
                }
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn package'
            }
        }
    }
}
```

---

# Step 8 — Configure SonarQube Webhook

To enable automatic quality gate feedback:

Go to:

```
SonarQube → Project Settings → Webhooks
```

Add webhook:

```
http://<jenkins-server>:8080/sonarqube-webhook/
```

This allows SonarQube to send analysis results back to Jenkins.

---

# Step 9 — Run the Pipeline

Commit your code and run the Jenkins pipeline.

The pipeline will perform:

1. Code checkout
2. Maven compilation
3. SonarQube analysis
4. Quality gate verification

If the **quality gate fails**, Jenkins will automatically **fail the pipeline**.

---

# Code Quality Metrics Provided by SonarQube

SonarQube analyzes:

* Bugs
* Vulnerabilities
* Code Smells
* Code Coverage
* Duplication
* Maintainability Rating

---

# Author

**Hanzala Israr**

---
<img width="1823" height="1865" alt="image" src="https://github.com/user-attachments/assets/ca3d7590-35a7-4ef7-88c6-f191ce0f3be7" />


---
<img width="1823" height="1232" alt="image" src="https://github.com/user-attachments/assets/1b142792-603f-4b5f-88c4-7465d087359c" />
