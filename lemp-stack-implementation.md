---
---

# LEMP Stack Implementation on AWS (Ubuntu)

## Project Overview

This guide provides a **step-by-step implementation of a LEMP stack** (Linux, Nginx, MySQL, PHP) on an **AWS EC2 Ubuntu server**.
The stack will be capable of serving dynamic PHP applications connected to a MySQL database.

**LEMP components:**

* **Linux** – Operating System (Ubuntu)
* **Nginx** – Web Server
* **MySQL** – Database Management System
* **PHP** – Backend scripting language with PHP-FPM

## Prerequisites

* AWS Account
* Ubuntu 20.04/22.04 EC2 instance
* Security Group Ports:

  * SSH (22)
  * HTTP (80)
  * HTTPS (443) – optional
* Basic Linux and terminal knowledge
* Optional: `curl` installed for testing

---

# Step 1 – Installing the Nginx Web Server
Before  installing Nginx, ubuntu server must be provision on **AWS**
![](images/launch2.png)
![](images/ssh.png)
Nginx is a high-performance web server used to serve content to site visitors.

### Install Nginx

Update package index:

```bash
sudo apt update && sudo apt upgrade -y
```
![](images/update&upgrade.png)

Install Nginx:

```bash
sudo apt install nginx -y
```
![](images/nginx-installed.png)

Confirm installation by checking Nginx status:

```bash
sudo systemctl status nginx
```
![](images/nginx-status.png)

**showed:** `active (running) in green colour`

---

### Configure Firewall for HTTP

Allow port 80 in AWS Security Group for HTTP traffic:

| Type | Protocol | Port | Source    |
| ---- | -------- | ---- | --------- |
| HTTP | TCP      | 80   | 0.0.0.0/0 |

![](images/80-allowed.png)

Test Nginx locally:

```bash
curl http://localhost
curl http://127.0.0.1
```
![](images/localhost-curl.png)

Test Nginx from the Internet:

```bash
curl -s http://169.254.169.254/latest/meta-data/public-ipv4
```

Visit in browser:

```
http://<Public-IP-Address>
```
![](Images/nginx-welcome-on-web.png)
You should see the **Nginx Welcome Page**.

---

# Step 2 – Installing MySQL

MySQL is used to store and manage relational data for your applications.

### Install MySQL

```bash
sudo apt install mysql-server -y
```
![](images/MYSQL-INSTALL.png)
### Configure Root User

Log in to MySQL:

```bash
sudo mysql
```
![](images/sudo-mysql.png)

Set root password:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'PassWord.1';
EXIT;
```
![](images/password.png)
![](images/exit.png)
---

### Secure MySQL

```bash
sudo mysql_secure_installation
```
![](images/secure_install.png)
* Optional: Enable **VALIDATE PASSWORD PLUGIN** (MEDIUM recommended)
* Remove anonymous users → **Y**
* Disallow remote root login → **Y**
* Remove test database → **Y**
* Reload privilege tables → **Y**

Test login:

```bash
sudo mysql -p
```
![](images/mysql%20-p.png)
![](images/exit.png)
---

# Step 3 – Installing PHP

PHP is used to generate dynamic content and interact with the database.

### Install PHP-FPM and MySQL Extension

```bash
sudo apt install php-fpm php-mysql
```
![](images/php-install.png)
Verify installation:

```bash
php -v
sudo systemctl status php*-fpm
```

![](images/php_v.png)
![](images/php-v.png)

**Result:** PHP-FPM active and ready.

---

# Step 4 – Configuring Nginx to Use PHP Processor

Nginx uses **server blocks** to host multiple websites.

### Create Web Root

```bash
sudo mkdir /var/www/projectLEMP
sudo chown -R $USER:$USER /var/www/projectLEMP
```
![](images/site-dir.png)
---

### Create Server Block

```bash
sudo nano /etc/nginx/sites-available/projectLEMP
```

Paste:

```nginx
server {
    listen 80;
    server_name projectLEMP www.projectLEMP;
    root /var/www/projectLEMP;

    index index.html index.htm index.php;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```
![](images/vi.png)
---

### Enable Configuration

```bash
sudo ln -s /etc/nginx/sites-available/projectLEMP /etc/nginx/sites-enabled/
sudo nginx -t
sudo unlink /etc/nginx/sites-enabled/default
sudo systemctl reload nginx
```
![](images/conf.png)
---

### Test Web Root

Create temporary page:
```bash
sudo echo 'Hello LEMP from hostname' $(TOKEN=`curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600"` && curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/meta-data/public-hostname) 'with public IP' $(TOKEN=`curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600"` && curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/meta-data/public-ipv4) > /var/www/projectLEMP/index.html
```

Open in browser:

```
http://<Public-IP-Address>
http://<Public-DNS-Name>
```
![](images/ist-site.png)
---

# Step 5 – Testing PHP with Nginx

Create PHP info page to verify PHP processing:

```bash
vi /var/www/projectLEMP/info.php
```
![](images/web/VI.png)

Paste:

```php
<?php
phpinfo();
?>
```

![](images/web/info-php.png)

Test in browser:

```
http://<Public-IP-Address>/info.php
```
![](images/web/info.png)

**After testing, remove the file** for security:

```bash
sudo rm /var/www/projectLEMP/info.php
```
![](Images/web/RM.png)
---

# Step 6 – Retrieving Data from MySQL with PHP

We will create a database and display its content through PHP.

### Create Database and User

Log in as root:

```bash
sudo mysql -p
```
![](images/web/mysql%20-p.png)

Create database:

```sql
CREATE DATABASE example_database;
CREATE USER 'example_user'@'%' IDENTIFIED WITH mysql_native_password BY 'PassWord.1';
GRANT ALL ON example_database.* TO 'example_user'@'%';
EXIT;
```
![](images/web/database.png)
---

### Create Table and Insert Data

Log in as new user:

```bash
mysql -u example_user -p
```
![](images/web/exampe_user.png)

Create table:

```sql
CREATE TABLE example_database.todo_list (
    item_id INT AUTO_INCREMENT,
    content VARCHAR(255),
    PRIMARY KEY(item_id)
);
```
![](images/web/table.png)
Insert sample rows:

```sql
INSERT INTO example_database.todo_list (content) VALUES ("My first important item");
INSERT INTO example_database.todo_list (content) VALUES ("My second important item");
```
![](images/web/insert.png)

Verify:

```sql
SELECT * FROM example_database.todo_list;
```
![](images/web/three.png)
---

### Create PHP Script to Display Data

```bash
vi /var/www/projectLEMP/todo_list.php
```
![](images/web/vi-into.png)
Paste:

```php
<?php
$user = "example_user";
$password = "PassWord.1";
$database = "example_database";
$table = "todo_list";

try {
  $db = new PDO("mysql:host=localhost;dbname=$database", $user, $password);
  echo "<h2>TODO</h2><ol>";
  foreach($db->query("SELECT content FROM $table") as $row) {
    echo "<li>" . $row['content'] . "</li>";
  }
  echo "</ol>";
} catch (PDOException $e) {
    print "Error!: " . $e->getMessage() . "<br/>";
    die();
}
?>
```
![](images/todo.php.png)

Test in browser:

```
http://<Public-IP-Address>/todo_list.php
```
![](images/web/web.png)

You should see a list of items from the database.

---

# Final Result

* LEMP stack fully installed and configured
* PHP processing verified
* MySQL database connected and accessible from PHP
* Dynamic content displayed through Nginx
* Server accessible via public IP and domain

---

# Security Notes

* Remove `info.php` after testing
* Use strong, unique passwords for database users
* Restrict SSH access to your IP
* Optionally, enable HTTPS with Let’s Encrypt

---

# Skills Demonstrated

* Linux server administration
* Nginx configuration and server blocks
* MySQL database setup and security
* PHP-FPM integration with Nginx
* Full LEMP stack deployment on AWS
* Dynamic content delivery via PHP and MySQL

---
