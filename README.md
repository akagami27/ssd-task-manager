# 🛡 Secure Task Manager  
**IKB21503 – Secure Software Development Project**

A secure, role-based **Task Management Web Application** developed using **Laravel**, with strong emphasis on **secure coding practices**, **OWASP Top 10**, and **OWASP Application Security Verification Standard (ASVS)**.

This project demonstrates the integration of security controls throughout the software development lifecycle, including authentication, access control, input validation, and secure configuration management.

---

## 📌 Project Overview

The Secure Task Manager enables users to manage tasks efficiently while ensuring data confidentiality, integrity, and proper access control. The system supports role-based access for administrators and normal users, secure CRUD operations, and audit logging for critical activities.

Security is treated as a core requirement rather than an afterthought, following industry-recommended secure software development practices.

---

## ✨ Key Features

### 👤 User Features
- Secure user registration and login
- Create, update, complete, and delete tasks
- Task priority and due date management
- Profile management
- CSRF-protected form submissions

### 👑 Admin Features
- Admin dashboard
- User role management (Admin / Normal User)
- Monitor all user tasks
- Audit logs for login attempts and administrative actions
- Role-Based Access Control (RBAC)

---

## 🔐 Security Features

The following security controls are implemented:

- Server-side input validation
- Injection-free database access using Laravel Eloquent ORM
- Secure authentication and session management
- Role-Based Access Control (RBAC)
- CSRF protection
- Secure password hashing
- Output escaping to prevent Cross-Site Scripting (XSS)
- Audit logging for sensitive operations
- Secure configuration using environment variables (`.env`)
- Debug mode disabled for production readiness

---

## 🧰 Technology Stack

- **Framework:** Laravel  
- **Programming Language:** PHP (≥ 8.1)  
- **Database:** MySQL  
- **Frontend:** Blade Templates  
- **Version Control:** GitHub  

---

## 📁 Repository Structure

.github/

app/

bootstrap/

config/

database/

public/

resources/

routes/

storage/

tests/

.env.example

README.md

composer.json

composer.lock

package.json

phpunit.xml

vite.config.js

---

## 🚀 Installation & Setup

### 1️⃣ Prerequisites

Ensure the following are installed:

- PHP ≥ 8.1  
- Composer  
- MySQL (phpMyAdmin recommended)  
- Node.js (optional, for frontend assets)

---

### 2️⃣ Clone Repository

git clone https://github.com/akagami27/ssd-task-manager.git
cd ssd-task-manager



Or via Admin Panel (recommended).

---

### 3️⃣ Install Dependencies

composer install

---

### 4️⃣ Environment Configuration

copy .env.example .env

php artisan key:generate

Update database credentials in .env:

DB_DATABASE=task_manager

DB_USERNAME=root

DB_PASSWORD=


---

### 5️⃣ Database Migration

php artisan migrate

---

### 6️⃣ Run Application

php artisan serve

Access the system at:

http://127.0.0.1:8000

---

### 👑 Admin Access

To assign admin privileges manually for testing purposes:

UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';

Admin role management can also be performed through the Admin Dashboard.


--- 

### 🧪 Testing

Laravel testing structure is available in the /tests directory

Manual security testing and validation are conducted to ensure injection-free behavior


--- 

### 📄 License

This project is intended for academic purposes only.


---
