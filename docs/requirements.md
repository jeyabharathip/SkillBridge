# SkillBridge – Project Requirements

## 1. Project Overview

**Project Name:** SkillBridge – Campus Placement Management System

SkillBridge is a web-based campus placement management system developed using the MERN stack. It helps colleges manage student placement activities, company information, placement drives, student applications and application status.

The system provides separate dashboards for Students, Placement Officers and Admins. It aims to simplify placement activities and make information easier to manage and access.

## 2. Problem Statement

In many colleges, placement activities are managed using spreadsheets, emails and manual communication. This can make it difficult to maintain student records, share placement opportunities, check eligibility and track application progress.

SkillBridge aims to bring these activities into one centralized system.

## 3. Project Objectives

- Maintain student academic and personal information.
- Manage company details and placement drives.
- Display placement opportunities to students.
- Check student eligibility for placement drives.
- Allow eligible students to apply for drives.
- Track application status.
- Provide separate dashboards based on user roles.
- Help Placement Officers manage placement activities efficiently.

## 4. User Roles

The system has three main user roles.

### 4.1 Student

Students can:

- Log in to their accounts.
- View and update their profiles.
- View available placement drives.
- Check eligibility for placement drives.
- Apply for eligible placement drives.
- Track application status.
- View notifications.

### 4.2 Placement Officer

Placement Officers can:

- Log in to their accounts.
- Manage company information.
- Create and manage placement drives.
- Define eligibility criteria.
- View student applications.
- Review applications and update their status.
- Manage interview stages and student progress.
- View placement-related information.

### 4.3 Admin

Admins can:

- Log in to the admin dashboard.
- Import and manage student records.
- Create Placement Officer accounts.
- Manage departments.
- Manage academic years.
- Manage user accounts.
- View overall system information.

## 5. Functional Requirements

Functional requirements describe the operations the system must perform.

### FR-01: User Authentication
- All users must log in through a common login page.
- The system must verify user credentials.
- Passwords must be stored securely as hashes.
- Users must access features according to their assigned roles.
- Users must be redirected to their respective dashboards after login.

### FR-02: Student Profile Management
- Students must be able to view their profiles.
- Students must be able to update permitted profile information.
- Academic details must be maintained.

### FR-03: Company Management
- Placement Officers must be able to add company details.
- They must be able to view and update company information.

### FR-04: Placement Drive Management
- Placement Officers must be able to create placement drives.
- Drive information must include company, role, package, eligibility criteria and application deadline.
- Placement Officers must be able to update drive information.

### FR-05: Eligibility Checking
- The system must check student details against drive eligibility criteria.
- Students must be able to view whether they are eligible.
- The system should display reasons when a student is not eligible.

### FR-06: Student Applications
- Eligible students must be able to apply for placement drives.
- A student must not apply more than once for the same drive.
- Students must be able to track their application status.

### FR-07: Application Management
- Placement Officers must be able to view applications.
- Placement Officers must be able to review applications.
- Application statuses must be maintained.

### FR-08: Admin Management
- Admins must be able to import student records.
- Admins must be able to create Placement Officer accounts.
- Admins must be able to manage departments and academic years.

### FR-09: Dashboards
- Students must have a student dashboard.
- Placement Officers must have a placement management dashboard.
- Admins must have an administration dashboard.
- Dashboard information must depend on the logged-in user's role.

## 6. Non-Functional Requirements

### 6.1 Security
- Passwords must be hashed before storage.
- Role-based access control must be implemented.
- Unauthorized users must not access restricted resources.
- Sensitive information must be protected.

### 6.2 Usability
- The application must have a simple and user-friendly interface.
- Navigation must be clear.
- The application must provide understandable error messages.

### 6.3 Performance
- Pages and API requests should load within a reasonable time.
- Database queries should be designed efficiently.

### 6.4 Reliability
- The system should handle invalid inputs safely.
- Important user and application data must be stored consistently.

### 6.5 Maintainability
- The frontend and backend should have organized project structures.
- Code should be modular and understandable.
- APIs and database models should follow consistent conventions.

## 7. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| Database ODM | Mongoose |
| Programming Language | JavaScript |
| Version Control | Git and GitHub |

## 8. Project Scope

### 8.1 Features Included in the Initial Version (MVP)

- Login and role-based authentication.
- Student profile management.
- Company management.
- Placement drive management.
- Eligibility checking.
- Student applications.
- Application status tracking.
- Separate dashboards for all three roles.
- Student record import and Placement Officer account creation by Admin.

### 8.2 Features Planned for Future Enhancement

- Advanced notifications.
- Resume upload and management.
- Detailed interview-stage management.
- Advanced placement analytics and reports.
- Audit logs.
- Additional dashboard features.

## 9. System Constraints

- The application will be developed using the MERN stack.
- MongoDB will be used as the database.
- The system will have three user roles: Student, Placement Officer and Admin.
- Public user registration will not be available.
- Admin will manage student records and create Placement Officer accounts.
- Recruiters will not have separate login accounts in the initial version. Placement Officers will manage company and drive information.

## 10. Expected Outcome

The expected outcome is a working web-based campus placement management system that centralizes placement activities, simplifies student applications, supports eligibility checking and helps Placement Officers manage placement drives efficiently.

The initial version will focus on the essential features required for a functional MVP.