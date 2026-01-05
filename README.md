# 🛡 Secure Task Manager  
**IKB21503 – Secure Software Development Project**

A secure, role-based task management system built with **Laravel**, implementing **OWASP ASVS security controls**, audit logging, and admin monitoring features.

---

## 📌 Features Overview

### 👤 User Features
- Secure registration & login
- Create, edit, complete, and delete tasks
- Task priority & due date management
- Profile management
- CSRF-protected AJAX operations

### 👑 Admin Features
- Admin dashboard with system statistics
- User management (promote/demote roles)
- Monitor all user tasks
- Security audit logs (login, role changes, admin actions)
- Role-based access control (RBAC)

### 🔐 Security Highlights
- Input validation (client + server)
- Secure authentication & session handling
- RBAC enforcement on all routes
- Encrypted session storage
- CSRF protection
- Output escaping (XSS prevention)
- Audit logging for sensitive actions
- Secure configuration using `.env`

🚀 Installation & Setup Guide
1️⃣ Prerequisites

Ensure the following are installed:

PHP ≥ 8.1

Composer

MySQL (phpMyAdmin)

Node.js (optional, if frontend assets are used)

2️⃣ Clone / Extract Project

If using Google Drive:

Extract the ZIP file
cd task-manager

3️⃣ Install Dependencies
composer install


(Optional)

npm install
npm run dev

4️⃣ Environment Setup
copy .env.example .env
php artisan key:generate


Update .env database settings:

DB_DATABASE=task_manager
DB_USERNAME=root
DB_PASSWORD=

5️⃣ Database Migration
php artisan migrate

6️⃣ Run the Application
php artisan serve


Access:

http://127.0.0.1:8000

👑 Admin Access
Make a User Admin

In phpMyAdmin:

UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';


Or via Admin Panel (recommended).
