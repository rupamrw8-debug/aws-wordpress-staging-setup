# aws-wordpress-staging-setup
Wordpress staging server via AWS


# 🚀 AWS WordPress Staging Server Setup (EC2 + LAMP + SFTP)

## 📌 Overview

This project demonstrates how to deploy a WordPress staging environment on AWS EC2 using a LAMP stack and configure secure team access via SFTP.

---

## 🧱 Architecture

* AWS EC2 (Ubuntu 22.04)
* Apache (Web Server)
* PHP
* MySQL (Local DB)
* WordPress
* SFTP (for team access)

---

## ⚙️ Step 1: Launch EC2 Instance

* Instance Type: t2.micro (Free Tier)
* OS: Ubuntu 22.04
* Storage: 20GB
* Key Pair: `.pem`

### Security Group Rules:

* SSH (22) → My IP
* HTTP (80) → 0.0.0.0/0
* HTTPS (443) → 0.0.0.0/0

---

## 🌐 Step 2: Fix Networking (Important Debugging)

Initially faced:

* Route table showing **Blackhole**
* SSH not working

### Fix:

* Attached Internet Gateway (IGW)
* Updated route:

  ```
  0.0.0.0/0 → IGW
  ```

---

## 🔐 Step 3: Connect via SSH

```bash
ssh -i druckankp.pem ubuntu@<public-ip>
```

---

## 🧰 Step 4: Install LAMP Stack

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install apache2 mysql-server php libapache2-mod-php php-mysql unzip -y
```

---

## 🗄️ Step 5: Setup MySQL

```sql
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
```

---

## 📦 Step 6: Install WordPress

```bash
cd /tmp
wget https://wordpress.org/latest.zip
unzip latest.zip
sudo mv wordpress /var/www/html/
```

---

## 🔐 Step 7: Fix Permissions

```bash
sudo chown -R www-data:www-data /var/www/html/wordpress
sudo chmod -R 755 /var/www/html/wordpress
```

---

## ⚙️ Step 8: Configure WordPress

```bash
cd /var/www/html/wordpress
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```

Update DB credentials.

---

## 🧩 Step 9: Fix PHP MySQL Extension Issue

Error:

> "PHP installation missing MySQL extension"

Fix:

```bash
sudo apt install php-mysql -y
sudo systemctl restart apache2
```

---

## 🌍 Step 10: Access WordPress

```
http://<public-ip>/wordpress
```

---

## 🔐 Step 11: Setup SFTP Users

```bash
sudo adduser dev1
sudo usermod -aG www-data dev1
```

---

## 🐞 Real Issues Faced & Fixes

| Issue                   | Fix                        |
| ----------------------- | -------------------------- |
| SSH not connecting      | Fixed Security Group + IGW |
| Blackhole route         | Corrected route table      |
| Permission denied       | Used sudo                  |
| PHP not working         | Enabled Apache PHP module  |
| MySQL extension missing | Installed php-mysql        |

---

## 🧠 Key Learnings

* AWS networking (IGW, route tables)
* Linux permissions
* Apache + PHP integration
* Debugging real-world deployment issues

---

## 🚀 Future Improvements

* Use RDS instead of local MySQL
* Add domain + SSL (Let's Encrypt)
* CI/CD pipeline (GitHub Actions)
* Use S3 for media storage

---
