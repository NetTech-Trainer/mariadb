# mariadb

Here is an **improved GitHub `README.md`** with additional steps for **creating a database, using it, creating a table, and inserting data**. This will make your repo look more complete and practical.

---

# 📦 Install MariaDB on CentOS

This guide explains how to install and configure **MariaDB Server** on **CentOS 7 and CentOS 8**.

MariaDB is an open-source relational database management system and a drop-in replacement for MySQL.

---

# 🖥️ Prerequisites

* CentOS 7 / CentOS 8
* Root or sudo privileges
* Internet connection

---

# 🚀 Step 1: Update the System

Update the system packages before installing MariaDB.

```bash
sudo yum update -y
```

---

# 📥 Step 2: Install MariaDB Server

### CentOS 7

```bash
sudo yum install -y mariadb-server
```

### CentOS 8

```bash
sudo dnf install -y mariadb-server
```

---

# ▶️ Step 3: Start and Enable MariaDB

Start the MariaDB service and enable it to run on system boot.

```bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

Check service status:

```bash
sudo systemctl status mariadb
```

---

# 🔐 Step 4: Secure MariaDB Installation

Run the security script:

```bash
sudo mysql_secure_installation
```

Recommended answers:

| Prompt                       | Answer |
| ---------------------------- | ------ |
| Set root password            | Y      |
| Remove anonymous users       | Y      |
| Disallow root login remotely | Y      |
| Remove test database         | Y      |
| Reload privilege tables      | Y      |

---

# 🔑 Step 5: Login to MariaDB

```bash
mysql -u root -p
```

Enter the root password you set during installation.

---

# 🗄️ Step 6: Create a Database

Create a new database.

```sql
CREATE DATABASE company_db;
```

Verify databases:

```sql
SHOW DATABASES;
```

---

# 📂 Step 7: Use the Database

Select the database you want to work with.

```sql
USE company_db;
```

---

# 📊 Step 8: Create a Table

Create a table to store employee data.

```sql
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50),
    salary INT
);
```

Check tables:

```sql
SHOW TABLES;
```

---

# ➕ Step 9: Insert Data into Table

Insert records into the table.

```sql
INSERT INTO employees (name, department, salary)
VALUES ('Suraj', 'Cloud', 50000);

INSERT INTO employees (name, department, salary)
VALUES ('Rahul', 'DevOps', 60000);
```

---

# 🔍 Step 10: View Data

Display the inserted data.

```sql
SELECT * FROM employees;
```

Example output:

| id | name  | department | salary |
| -- | ----- | ---------- | ------ |
| 1  | Suraj | Cloud      | 50000  |
| 2  | Rahul | DevOps     | 60000  |

---

# 🚪 Step 11: Exit MariaDB

```sql
EXIT;
```

---

