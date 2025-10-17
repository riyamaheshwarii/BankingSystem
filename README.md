# 🏦 Banking System – Java Swing + MySQL

A **desktop banking application** built using **Java Swing**, **JDBC**, and **MySQL**.  
This project simulates a simple banking system where users can **register, log in, deposit, withdraw**, and **view transactions** through a graphical interface.

---

## ✨ Features

- 👤 **User Registration & Login**
- 💰 **Deposit and Withdraw Funds**
- 📜 **View Transaction History**
- 🔐 **Secure Authentication (JDBC + MySQL)**
- 🧑‍💼 **Admin Dashboard for Managing Users**
- 🪟 **Interactive Java Swing GUI**

---

## 🧰 Technologies Used

| Component | Technology |
|------------|-------------|
| Language | Java |
| GUI | Java Swing |
| Database | MySQL |
| Connector | MySQL Connector J (JDBC) |
| IDE | Visual Studio Code |
| Build Tool | Java CLI (manual compile) |

---

## ⚙️ Setup Instructions

### 1️⃣ Prerequisites

Make sure you have:
- [Java JDK 17+](https://www.oracle.com/java/technologies/downloads/)
- [MySQL Server](https://dev.mysql.com/downloads/mysql/)
- [MySQL Connector JAR](https://dev.mysql.com/downloads/connector/j/)
- (Optional) [VS Code](https://code.visualstudio.com/)

---

### 2️⃣ Create the Database

Open MySQL and run:

```sql
CREATE DATABASE IF NOT EXISTS banking_system;
USE banking_system;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(100),
    balance DOUBLE DEFAULT 0.0,
    is_verified BOOLEAN DEFAULT FALSE,
    is_admin BOOLEAN DEFAULT FALSE
);

CREATE TABLE transactions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    type VARCHAR(20),
    amount DOUBLE,
    details VARCHAR(200),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```
### 3️⃣ Configure Database Connection

In your DBConnection.java file, update the following:
```sql
private static final String URL = "jdbc:mysql://localhost:3306/banking_system";
private static final String USER = "root"; // your MySQL username
private static final String PASSWORD = "your_mysql_password";
```

### 4️⃣ Run the Application
Using Command Line
```
javac -cp ".;mysql-connector-j-9.4.0.jar" *.java
java -cp ".;mysql-connector-j-9.4.0.jar" Main
```

# 📜 License

This project is open-source and available under the MIT License.



