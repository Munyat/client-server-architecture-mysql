# 🗄️ MySQL Client–Server Architecture on AWS

## 📘 Project Overview
This project demonstrates a **basic Client–Server architecture** using **MySQL Database Management System (DBMS)** deployed on two **Linux-based EC2 instances**.  
The goal is to configure one instance as a **MySQL Server** and another as a **MySQL Client** that connects remotely over TCP port `3306`.

---

## ⚙️ Architecture
- **Server A (MySQL Server):** Hosts the MySQL Database Engine.  
- **Server B (MySQL Client):** Connects remotely to the MySQL server to perform SQL queries.  
- Both instances reside in the **same AWS Virtual Private Cloud (VPC)** and communicate using **private IP addresses**.  

```

mysql-client  --->  mysql-server:3306

````

![AWS Instances](./screenshots/mysql-server.png)
![AWS Instances](./screenshots/mysql-client.png)

---

## 🧱 Step-by-Step Implementation

### 1️⃣ Install MySQL Server (Server A)
```bash
sudo apt update
sudo apt install mysql-server -y
sudo systemctl status mysql
````

✅ *Expected output:* “active (running)”

![MySQL Server Running](./screenshots/MySQL_server_running.png)

---

### 2️⃣ Secure the MySQL Installation

Run the security script:

```bash
sudo mysql_secure_installation
```

Choose strong root credentials and remove anonymous access.

---

### 3️⃣ Create a Remote User

Log into MySQL shell:

```bash
sudo mysql
```

Then execute:

```sql
CREATE USER 'client_user'@'%' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON *.* TO 'client_user'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
```

![User Created](./screenshots/User_created.png)

---

### 4️⃣ Configure MySQL to Allow Remote Connections

Edit the MySQL configuration file:

```bash
sudo vi /etc/mysql/mysql.conf.d/mysqld.cnf
```

Locate and modify:

```
bind-address = 127.0.0.1
```

to:

```
bind-address = 0.0.0.0
```

Restart MySQL:

```bash
sudo systemctl restart mysql
```

![Config File Edited](./screenshots/Config_file_edited.png)

---

### 5️⃣ Adjust AWS Security Group (Inbound Rule)

In **AWS Console → EC2 → Security Groups → mysql-server → Inbound rules**, add:

| Type         | Protocol | Port | Source                         |
| ------------ | -------- | ---- | ------------------------------ |
| MySQL/Aurora | TCP      | 3306 | `<Private IP of mysql-client>` |

✅ *This ensures only the client instance can access the MySQL server securely.*

![Security Group Rule](./screenshots/Security_group_rule.png)

---

### 6️⃣ Install MySQL Client (Server B)

```bash
sudo apt update
sudo apt install mysql-client -y
```

---

### 7️⃣ Connect to MySQL Server from Client

Find the **private IP** of your MySQL server:

```bash
hostname -I
```

Connect remotely:

```bash
mysql -h <mysql-server-private-ip> -u client_user -p
```

Enter your password, then verify the connection:

```sql
SHOW DATABASES;
```

✅ *If databases are listed, your connection is successful.*

![Remote Connection Successful](./screenshots/Remote_connection.png)

---

## 🧩 Verification Commands

Optional SQL commands to test CRUD operations:

```sql
CREATE DATABASE demo;
USE demo;
CREATE TABLE students(id INT PRIMARY KEY, name VARCHAR(50));
INSERT INTO students VALUES (1, 'Brian');
SELECT * FROM students;
```

![Query Executed](./screenshots/Query_executed.png)

---

## 🧠 Key Learnings

* Understood **client–server communication** in database systems.
* Configured **remote access** securely using AWS Security Groups.
* Practiced **MySQL user management**, privileges, and configuration.
* Demonstrated **network connectivity** within a private VPC environment.

---

## 🏁 Conclusion

Successfully deployed a **fully functional MySQL Client–Server setup** on AWS.
The client instance communicates with the server using MySQL’s default TCP port `3306`, performing SQL queries remotely without SSH tunneling.

---

**Author:** Brian Kipkirui Cheruiyot
**Date:** October 2025
**Environment:** Ubuntu 22.04 LTS on AWS EC2
