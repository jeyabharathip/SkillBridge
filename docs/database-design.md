# SkillBridge – Database Design

## 1. Database Overview

SkillBridge is a Campus Placement Management System
that uses MongoDB as its database.

The database stores information about users, students,
departments, companies, placement drives, applications,
notifications, resumes and system activities.

## 2. Database Collections

### 2.1 users
Purpose:
Stores login and account information for all users.

Important fields:
- name
- email
- passwordHash
- role (student, placementOfficer, admin)
- accountStatus
- createdAt
- updatedAt

### 2.2 studentProfiles
Purpose:
Stores additional personal, academic and skill
information about students.

Important fields:
- userId
- registerNumber
- departmentId
- academicYearId
- batch
- cgpa
- backlogs
- skills
- projects
- certifications

### 2.3 departments
Purpose:
Stores college department information.

Important fields:
- name
- code
- status

### 2.4 academicYears
Purpose:
Stores academic year information.

Important fields:
- year
- startDate
- endDate
- isCurrent

### 2.5 companies
Purpose:
Stores company information and placement history.

Important fields:
- name
- website
- HR contacts
- visitHistory
- notes

### 2.6 placementDrives
Purpose:
Stores placement drive information created
by Placement Officers.

Important fields:
- companyId
- role
- description
- package
- eligibleDepartments
- deadline
- eligibilityRules
- stages
- status

### 2.7 applications
Purpose:
Stores student applications for placement drives.

Important fields:
- studentId
- driveId
- status
- eligibilitySnapshot
- appliedAt

### 2.8 applicationStageProgress
Purpose:
Stores individual student progress in each
interview stage.

Important fields:
- applicationId
- stageId
- stageName
- result
- remarks
- updatedAt

### 2.9 notifications
Purpose:
Stores notifications sent to students and officers.

Important fields:
- userId
- title
- message
- readAt
- createdAt

### 2.10 resumeFiles
Purpose:
Stores resume file information and upload history.

Important fields:
- studentId
- fileName
- fileUrl
- uploadedAt
- isCurrent

### 2.11 auditLogs
Purpose:
Stores important activities performed by users.

Important fields:
- actorId
- action
- entityType
- entityId
- metadata
- timestamp

## 3. Collection Relationships

1. One user can have one student profile
   when the user has the student role.

2. One department can have many student profiles.

3. One academic year can be associated with
   many student profiles.

4. One company can have many placement drives.

5. One placement drive can receive many applications.

6. One student can submit many applications.

7. One application can have multiple interview
   stage progress records.

8. One user can receive many notifications.

9. One student can upload multiple resumes.

10. One user can perform many auditable actions.

11. Placement drives can reference departments
    and academic years for eligibility.

## 4. Embedding and Referencing Decisions

### Embedded Documents

The following information will initially be embedded:

- Eligibility rules inside placementDrives.
- Interview stage definitions inside placementDrives.
- Company visit history inside companies.

Reason:
These details are closely related to their parent
documents and are usually accessed together.

### Referenced Documents

The following information will use references:

- studentProfiles → users
- studentProfiles → departments
- studentProfiles → academicYears
- placementDrives → companies
- applications → studentProfiles
- applications → placementDrives
- applicationStageProgress → applications
- notifications → users
- resumeFiles → studentProfiles
- auditLogs → users

Reason:
These records have their own identity, may be reused
by multiple records, or may grow independently.

## 5. Important Database Rules

- Every user must have a unique email address.
- Every student must have a unique register number.
- A student should not apply to the same drive twice.
- Only eligible students can apply to a drive.
- Applications must reference valid students and drives.
- Passwords must be stored as secure hashes.
- Only authorized users can access protected data.
- Important actions should be recorded in audit logs.

## 6. Future Improvements

The following items can be refined during development:

- MongoDB schema validation.
- Database indexes.
- More detailed eligibility rules.
- Application status transition rules.
- Interview stage versioning.
- File storage and access control.