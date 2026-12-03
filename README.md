# Institutional Activity Management Portal

<p align="center">
  <strong>Manage • Track • Verify • Analyze</strong>
  <br/>
  <em>A Digital Management Solution for Higher Education Institutions</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-5th%20Semester-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-Web%20Development-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-blue?style=for-the-badge" />
</p>

---

## 📌 Overview

The **Institutional Activity Management Portal** is a system designed for Higher Education Institutions (HEIs) to manage student academic records, attendance, extracurricular activities, certificate verification, and institutional reports through dedicated student, faculty, and administrator portals.

The system provides a common platform for managing institutional information and simplifies the interaction between students, faculty members, and administrators.

It helps reduce manual record maintenance, improves data consistency, supports transparent certificate verification, and makes institutional information easier to access and manage.

## 🎯 Project Objectives

- Maintain student academic and extracurricular records.
- Simplify attendance and academic performance management.
- Enable online submission and verification of activity certificates.
- Provide faculty members with attendance and assignment management facilities.
- Help administrators manage institutional information.
- Generate reports for institutional monitoring and documentation.
- Improve transparency through notifications and activity tracking.

## ✨ Key Features

### 👨‍🎓 Student Portal

- Secure student login.
- View academic information and CGPA.
- Check attendance percentage.
- Submit extracurricular activities.
- Upload supporting certificates.
- Track certificate approval status.
- View announcements and notifications.

### 👨‍🏫 Faculty Portal

- Secure faculty login.
- View student information.
- Mark and manage attendance.
- Verify student activity certificates.
- Approve or reject activity submissions.
- Create assignments and deadlines.
- Review student submissions and provide feedback.
- Post department announcements.

### 🛡️ Administrator Portal

- Manage student and faculty accounts.
- Manage departments and institutional information.
- Monitor student activities.
- View institutional analytics and dashboards.
- Generate institutional reports.
- Monitor important system activities.
- Manage database backups.

## ⚙️ Core Modules

| Module | Description |
|---|---|
| Authentication & User Management | Secure login and role-based access control |
| Academic Management | Student academic records and CGPA tracking |
| Attendance Management | Attendance recording and percentage calculation |
| Student Activity Management | Extracurricular activity submission and tracking |
| Certificate Verification | Faculty approval and rejection workflow |
| Faculty & Assignment Management | Assignments, deadlines, reviews and grading |
| Reports & Analytics | Institutional data analysis and report generation |
| Notifications & Auditing | System notifications and activity logs |

## 🔄 How It Works

The portal follows a role-based workflow.

1. **User Authentication:** Students, faculty members, and administrators log in using their authorized credentials.
2. **Role Identification:** The system identifies the user's role and permissions.
3. **Dashboard Access:** Users access their respective dashboards.
4. **Record Management:** Users perform operations according to their assigned permissions.
5. **Activity Submission:** Students submit extracurricular activities with supporting certificates.
6. **Faculty Verification:** Faculty members review and approve or reject submitted certificates.
7. **Record Updates:** Approved activities and other institutional information are maintained in the database.
8. **Report Generation:** Administrators access institutional records and generate reports.

## 🏗️ System Architecture

The application follows a client-server architecture.

```text
                    USERS
                      |
          +-----------+-----------+
          |           |           |
       STUDENT      FACULTY      ADMIN
          |           |           |
          +-----------+-----------+
                      |
                  FRONTEND
          HTML | CSS | JavaScript
             Bootstrap | Chart.js
                      |
             AUTHENTICATION
          JWT | Role-Based Access
                      |
                   BACKEND
                   FastAPI
                      |
          +-----------+-----------+
          |           |           |
       ACADEMICS   ACTIVITIES  ATTENDANCE
          |           |           |
          +-----------+-----------+
                      |
                  DATABASE
                 PostgreSQL
                      |
               REPORTING OUTPUTS
          Dashboards | Analytics
             PDF | Excel | CSV
```

## 💻 Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and layout |
| JavaScript | Interactive functionality |
| Bootstrap 5 | Responsive user interface |
| Chart.js | Data visualization |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | API development |
| Uvicorn | ASGI application server |
| JWT | User authentication |
| AJAX | Asynchronous frontend communication |

### Database

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database management |

### Additional Technologies

- **File Uploads:** Supporting document and certificate submission.
- **WebSockets:** Live notification functionality.
- **SHA-256:** Certificate file integrity checking.
- **Database Views:** Consistent reporting of academic metrics.

## 🔐 Security & Access Control

The system includes security mechanisms to protect institutional information.

- JWT-based authentication.
- Role-Based Access Control (RBAC).
- Role-specific access permissions.
- SHA-256-based certificate file integrity checking.
- Audit logs for tracking important system operations.

## 📊 Reports & Analytics

The portal supports institutional reporting and data analysis.

- Student academic performance summaries.
- CGPA and attendance reports.
- Verified student activity records.
- Department-level analytics.
- Institutional reports.
- PDF, Excel, and CSV export functionality.

## 🗄️ Database Design

The project uses PostgreSQL for relational database management.

According to the project design:

- 25 relational database tables.
- 5 reporting views.
- Foreign-key relationships.
- Audit log records.
- Centralized storage of institutional information.

Database reporting views help maintain consistency in metrics such as CGPA, attendance percentage, and verified activity points.

## 🚀 Future Enhancements

The following features are planned for future development:

- **AI-Based Certificate OCR:** Extract names, dates, and issuer information from uploaded certificates to identify discrepancies.
- **Digital Credential Integration:** Explore integration with DigiLocker and the National Academic Depository.
- **Automated Communications:** Introduce email and SMS notifications for important updates.
- **Cloud Deployment:** Deploy the application using cloud infrastructure.
- **Scalability:** Explore Docker, Kubernetes, and scalable notification services.
- **Advanced Analytics:** Introduce enhanced institutional performance analysis.

## 🎓 Project Significance

The Institutional Activity Management Portal provides an organized approach to institutional record management.

It connects students, faculty members, and administrators through dedicated portals, making it easier to manage academic information, attendance, extracurricular activities, certificate verification, and institutional reporting.

The project demonstrates the practical application of frontend development, backend API development, relational database management, authentication, and software integration in the higher education domain.

---

## 👨‍💻 Developer

**Dharaneeshwaran M**

| Details | Information |
|---|---|
| Name | Dharaneeshwaran M |
| Register Number | 922524148019 |
| Email | dharaneeshwaran091@gmail.com |
| Department | Computer Science and Engineering (AI & ML) |
| Institution | V.S.B Engineering College, Karur |
| Project Type | 5th Semester Holiday Project |

---

<p align="center">
  <strong>Institutional Activity Management Portal</strong>
  <br/>
  <em>Manage • Track • Verify • Analyze</em>
  <br/><br/>
  <sub>Developed as part of the 5th Semester Holiday Project.</sub>
</p>
