# 🦁 ZooParc — Zoological Park Management Website

> A full-stack web application for a zoological park — featuring a public-facing website, member portal, and admin dashboard — built with **PHP**, **MySQL**, and **vanilla HTML/CSS/JavaScript**.

---

## 🌐 Pages Overview

| Page | Description |
|------|-------------|
| `home.html` | Landing page with hero, stats, animal highlights |
| `aboutUs.html` | Zoo history, values, conservation mission |
| `animals.html` | Animal category browser (6 categories) |
| `events&programs.php` | Dynamic events pulled from database |
| `information.html` | Food outlets & tiered ticket pricing |
| `membership.html` | Membership portal landing page |

---

## ✨ Features

### Public Website
- Fully responsive design — mobile, tablet and desktop
- Sticky frosted-glass navbar with mobile hamburger menu
- 6 animal category pages (Mammals, Birds, Reptiles, Amphibians, Fish, Invertebrates)
- Dynamic Events & Programs page (content managed via admin panel)
- Food outlets and entrance fee information page

### Member Portal
- Registration with real-time form validation (name, email, phone, password strength meter)
- Secure login with bcrypt password hashing (`password_hash` / `password_verify`)
- Member dashboard to **upload educational content** (topic, details, image with preview)
- Members can view and delete their own uploads
- Community knowledge feed showing all member and admin uploads

### Admin Dashboard
- Secure admin login separate from member login
- Sidebar navigation across all admin pages
- Manage Events & Programs — add, edit, delete with image upload
- Manage Educational Content — add, edit, delete, see uploader tags
- View all registered members with live search/filter
- Member management — view details, remove members

### Security
- Passwords hashed with bcrypt (cost 12) — never stored in plain text
- `session_regenerate_id()` on login to prevent session fixation
- All inputs sanitised with `mysqli_real_escape_string()`
- Integer casting on all ID parameters (`(int)$_GET['id']`)
- Email uniqueness enforced at registration
- `htmlspecialchars()` on all database output
- Admin and member pages protected by session checks

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | PHP 8.x |
| Database | MySQL (MySQLi extension) |
| Fonts | Google Fonts — Playfair Display + DM Sans |
| Server | Apache via XAMPP / WAMP |

---

## Database Schema

```sql
admin        -- Admin accounts (bcrypt hashed password)
register     -- Member accounts (bcrypt hashed password)
education    -- Educational content (uploaded by admin OR members)
programs     -- Events & Programs managed by admin
```

---

## Local Setup

### Prerequisites
- XAMPP or WAMP installed (PHP 8.0+, MySQL 5.7+)

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/Dedunu2002/zooparc-website.git
```

**2. Move to htdocs**
```
Copy folder → C:/xampp/htdocs/zooparc/
```

**3. Create uploads folder**
```bash
mkdir uploaded_img
```

**4. Import the database**
- Open phpMyAdmin → create database `web_data`
- Import → select `web_data.sql` → Go

**5. Create config.php** (excluded from repo for security)
```php
<?php
$conn = mysqli_connect('localhost', 'root', '', 'web_data');
mysqli_set_charset($conn, 'utf8mb4');
?>
```

**6. Generate password hashes**
- Visit: `http://localhost/zooparc/generate_admin_hash.php`
- Copy the SQL shown → run in phpMyAdmin
- Delete the file from your server after use

**7. Open the site**
```
http://localhost/zooparc/home.html
```

---

## Default Credentials

> Change these immediately after setup!

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@gmail.com` | `Admin@123` |
| Sample Member | `sanduni@gmail.com` | `Member@123` |

---

## Project Structure

```
zooparc/
├── style.css                  <- Shared design system
├── config.php                 <- DB config (NOT in repo)
├── home.html / aboutUs.html / animals.html
├── mammals.html / birds.html / reptiles.html
├── amphibians.html / fish.html / Invertebrates.html
├── events&programs.php / information.html / membership.html
├── register.html / insertData.php
├── login.html / LoginSessions.php
├── welcome.php / logout.php
├── adminLogin.html / adminLoginSessions.php
├── adminwelcome.php / adminPanel.php / admin_update.php
├── edu_page.php / edu_update.php
├── listMemb.php / newlisMemb.php / delete.php
├── updateMemb.html / UpdateMemb.php / update.php
├── searchMemb.html
├── web_data.sql
└── uploaded_img/              <- Gitignored
```

---

## Skills Demonstrated

- Full-stack PHP & MySQL web development
- Secure authentication with bcrypt password hashing
- Responsive CSS layout (Flexbox, CSS Grid, custom properties)
- Real-time client-side form validation with JavaScript
- Server-side input validation and sanitisation
- Session management and role-based access control
- Full CRUD operations via MySQLi
- File upload handling with type/size validation
- Admin panel with sidebar layout
- Mobile-first responsive design

---

Built with love for wildlife conservation
