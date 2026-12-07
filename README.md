# Gestion Stages 🎓 — Internship & Job Platform

**Gestion Stages** is a web platform that connects **students** looking for internships or jobs with **companies** looking for young talent. Companies publish offers and manage applications; students search offers, apply in one click and track their applications.

Built with **PHP** and **MySQL** by a team of six students at ISAMM, using **Scrum**.

---

## ✨ Features

### For students
- Create an account and log in securely
- Browse internship and job offers, and **filter** them by type and location
- View offer details and **apply in one click** (duplicate applications are blocked)
- Upload a **CV (PDF)** to the profile
- Track every application and its status in **My applications**
- Receive **notifications** when an application is accepted or rejected

### For companies
- Dedicated **company dashboard**
- **Publish and delete** internship or job offers
- Review applicants with their CV and **accept or reject** applications
- Each decision automatically notifies the student

### For everyone
- Profile editing, account page, About and Contact pages

## 🔒 Security

- Passwords hashed with `password_hash()`
- All database queries use **PDO prepared statements** to prevent SQL injection
- Output escaped with `htmlspecialchars()` against XSS
- CV uploads restricted to **PDF** files
- Role-based access: student and company areas are separated

## 🧪 Testing

Before delivery, the platform was tested by our whole class: classmates used it as real users to make sure every feature worked as expected, and their feedback helped us fix issues and improve the experience.

## 🛠️ Tech stack

| Layer | Technologies |
|---|---|
| Backend | PHP, PDO |
| Database | MySQL |
| Frontend | HTML5, CSS3, JavaScript |
| Tools | XAMPP, Git/GitHub |
| Method | Scrum |

## 🗄️ Database

Main tables: `users` (students and companies, with a role), `offres` (offers), `candidatures` (applications with status) and `notifications`.

## 🏗️ Project structure

```
├── includes/       # Database connection, login/register logic, header, flash messages
├── offres/         # Publish, list, filter and view offers
├── candidatures/   # Apply, my applications, company application management
├── dashboard/      # Company dashboard
├── profil/         # Account, profile editing, notifications
├── cv/             # CV upload and management
└── assets/         # CSS, JavaScript, images
```

## 🚀 Getting started

1. Install **XAMPP** (or any Apache + PHP + MySQL stack).
2. Clone the project into the `htdocs` folder:
   ```bash
   git clone https://github.com/IbdelliEya/gestion_stages.git
   ```
3. Create a MySQL database named `gestion_stages` and run the SQL scripts included in the repository.
4. Check the database settings in `includes/db.php`.
5. Open `http://localhost/gestion_stages/welcome.php` in your browser.

## 👩‍💻 Team

| Name | Role |
|---|---|
| Eya Ibdelli | Developer |
| Lina Meddah | Developer |
| Islem Chatti | Developer |
| Maryem Baldi | Tester |
| Salma Ouni | Scrum Master |
| Aya Taboubi | Product Owner |

University project at **ISAMM** (Higher Institute of Multimedia Arts of Manouba, Tunisia).
