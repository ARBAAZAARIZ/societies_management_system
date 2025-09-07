# Vesta Society Management System 🏢

A modular, pastel-themed web application for managing residential societies. Built with Java EE, JSP, JDBC, and Bootstrap, it handles member records, visitor approvals, password recovery, and more — all scoped by society and role.

---

## 🚀 Features

- 🔐 Secure login with session-based role management
- 📧 Forgot password flow with OTP email verification
- 🧑‍🤝‍🧑 Member listing and search by partial name
- 🛡️ Visitor approval dashboard with photo, flat, and status
- 📦 Delivery and vehicle log modules (planned)
- 📊 Clean UI with pastel branding and responsive design

---

## 🧰 Tech Stack

- **Backend:** Java Servlets, JDBC, DAO-Service architecture
- **Frontend:** JSP, HTML5, Bootstrap 5, JSTL
- **Database:** MySQL
- **Email:** JavaMail API via Gmail SMTP
- **Session Management:** HttpSession
- **IDE:** Eclipse / IntelliJ

---

## 🛠️ Setup Instructions

1. Clone the repo  
   `git clone https://github.com/your-username/vesta-society.git`

2. Import into Eclipse or IntelliJ as a Dynamic Web Project

3. Configure your `DB_Connection.java` with MySQL credentials

4. Create required tables (`members`, `users`, `visitor_approval_log`, etc.)

5. Add your Gmail credentials to `EmailUtil.java` for OTP delivery

6. Deploy on Tomcat and access via `http://localhost:8080/vesta-society`

---

## 🔐 Authentication & Password Recovery

- Users log in with username/email and password
- Forgot password flow:
  - Enter email or username
  - Receive OTP via email
  - Verify OTP
  - Set new password securely

---

## 🧑‍🤝‍🧑 Member Management

- Managers can view all members in their society
- Search by partial name using `LIKE '%input%'`
- Clean table layout with profile photo and status

---

## 🛡️ Visitor Approval Panel

- Security guards view visitor logs with flat and member info
- Approve visitors directly from dashboard
- Status updates handled via servlet-service-DAO flow

---

