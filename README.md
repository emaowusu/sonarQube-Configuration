SonarQube is an open-source platform for continuous code quality inspection. It detects bugs, vulnerabilities, and code smells using static analysis and provides detailed reports to improve maintainability and security.

SonarQube supports multiple programming languages and is available in:

* **Community Edition**
* **Enterprise Edition**

This guide walks you through installing and configuring SonarQube on **Ubuntu 24.04**, setting up PostgreSQL, configuring system requirements, and running your first code scan.

---

# 1. Prerequisites

Before you begin, ensure:

* You have access to an **Ubuntu 24.04** server/workstation.
* You are logged in as a **non-root user with sudo privileges**.
* The system has internet access.

---

# 2. Install and Configure PostgreSQL

SonarQube requires a PostgreSQL database.

## 2.1 Install PostgreSQL

```bash
sudo apt install -y postgresql-common postgresql
```

## 2.2 Enable and Start PostgreSQL

```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

## 2.3 Create Database and User for SonarQube

Log in as the postgres user:

```bash
sudo -u postgres psql
```

Create a database role:

```sql
CREATE ROLE sonaruser WITH LOGIN ENCRYPTED PASSWORD 'your_password';
```

Create the database:

```sql
CREATE DATABASE sonarqube;
```

Grant privileges:

```sql
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonaruser;
\c sonarqube
GRANT ALL PRIVILEGES ON SCHEMA public TO sonaruser;
\q
```

---

# 3. Install SonarQube

SonarQube is not available in Ubuntu’s default repository, so you must install it manually.

## 3.1 Update System

```bash
sudo apt update
```

## 3.2 Install Java (Required)

SonarQube requires OpenJDK 17.

```bash
sudo apt install openjdk-17-jdk -y
```

Verify installation:

```bash
java -version
```

Expected output:
```bash
openjdk 17.0.18 2026-01-20
OpenJDK Runtime Environment (build 17.0.18+8-Ubuntu-124.04.1)
OpenJDK 64-Bit Server VM (build 17.0.18+8-Ubuntu-124.04.1, mixed mode, sharing)
```

## 3.3 Install Unzip

```bash
sudo apt install unzip -y
```

## 3.4 Download and Extract SonarQube

Download latest release:

```bash
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-25.2.0.102705.zip
```

Extract:

```bash
unzip sonarqube-25.2.0.102705.zip
```

Move to /opt:

```bash
sudo mv sonarqube-25.2.0.102705 /opt/sonarqube
```

## 3.5 Create Dedicated User

```bash
sudo adduser --system --no-create-home --group --disabled-login sonarqube
sudo chown -R sonarqube:sonarqube /opt/sonarqube
```

---

# 4. Install SonarScanner CLI

SonarScanner is the default scanning tool used to analyze projects.

## 4.1 Download and Install

```bash
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-7.0.1.4817-linux-x64.zip
unzip sonar-scanner-cli-7.0.1.4817-linux-x64.zip
sudo mv sonar-scanner-7.0.1.4817-linux-x64/ /opt/sonarscanner
```

## 4.2 Configure SonarScanner

Edit configuration file:

```bash
sudo nano /opt/sonarscanner/conf/sonar-scanner.properties
```

Update:

```
sonar.host.url=http://127.0.0.1:9000
```

## 4.3 Make It Executable

```bash
sudo chmod +x /opt/sonarscanner/bin/sonar-scanner
sudo ln -s /opt/sonarscanner/bin/sonar-scanner /usr/local/bin/sonar-scanner
```

Verify:

```bash
sonar-scanner -v
```

---

# 5. Configure SonarQube

## 5.1 Configure Database Connection

Edit:

```bash
sudo nano /opt/sonarqube/conf/sonar.properties
```

Add:

```
sonar.jdbc.username=sonaruser
sonar.jdbc.password=your_password
sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube
sonar.web.host=0.0.0.0
sonar.web.port=9000
```

---

# 6. System Performance Tuning (Required)

SonarQube uses Elasticsearch and requires higher system limits.

## 6.1 Update sysctl Configuration

```bash
sudo nano /etc/sysctl.conf
```

Add:

```
vm.max_map_count=524288
fs.file-max=131072
```

Apply:

```bash
sudo sysctl -p
```

## 6.2 Set User Limits

```bash
sudo nano /etc/security/limits.d/99-sonarqube.conf
```

Add:

```
sonarqube   -   nofile   131072
sonarqube   -   nproc    8192
```

---

# 7. Configure Firewall

Allow SonarQube port:

```bash
sudo ufw allow 9000/tcp
```

If UFW is not installed:

```bash
sudo apt install ufw -y
sudo ufw allow 22/tcp
sudo ufw reload
```

Verify:

```bash
sudo ufw status
```

---

# 8. Set Up SonarQube as a Systemd Service

## 8.1 Create Service File

```bash
sudo nano /etc/systemd/system/sonarqube.service
```

Add:

```
[Unit]
Description=SonarQube service
After=syslog.target network.target

[Service]
Type=forking
ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
User=sonarqube
Group=sonarqube
Restart=always
LimitNOFILE=131072
LimitNPROC=8192
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

## 8.2 Enable and Start Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable sonarqube
sudo systemctl start sonarqube
```

Check status:

```bash
sudo systemctl status sonarqube
```

Reboot (recommended):

```bash
sudo reboot
```

---

# 9. Access SonarQube Web Interface

Open your browser:

```
http://<server-ip>:9000
```

Default credentials:

```
Username: admin
Password: admin
```

You will be prompted to change the password.

---

# 10. Create User and Generate Token

1. Navigate to **Administration → Security → Users**
2. Click **Create User**
3. Generate an **API token**
4. Save the token securely

---

# 11. Run Your First Code Analysis

## 11.1 Scan Example Project

```bash
mkdir sonar-example-test && cd sonar-example-test
wget https://github.com/SonarSource/sonar-scanning-examples/archive/master.zip
unzip master.zip
cd sonar-scanning-examples-master/sonar-scanner
```

Run scan:

```bash
sonar-scanner -D sonar.token=your_token
```

Expected output:

```
EXECUTION SUCCESS
```

---

## 11.2 Scan Your Own Project

Create configuration file:

```bash
nano sonar-project.properties
```

Add:

```
sonar.projectKey=MyProject:Key1
sonar.projectName=First Project
sonar.projectVersion=1.0
sonar.projectDescription=My First Project
sonar.sources=src
```

Run:

```bash
sonar-scanner -D sonar.token=your_token
```

View results in the SonarQube dashboard.

---

# Conclusion

You have successfully:

* Installed PostgreSQL
* Installed and configured SonarQube
* Tuned system performance
* Set up SonarQube as a service
* Installed SonarScanner CLI
* Performed your first code analysis

Your Ubuntu 24.04 system is now fully configured for continuous code quality inspection using SonarQube.



