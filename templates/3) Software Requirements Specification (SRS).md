# Software Requirements Specification (SRS)

**Project Name:** [Project Name]
**Version:** 1.0
**Date:** [DD/MM/YYYY]
**Prepared By:** [Name]
**Status:** Draft / In Review / Approved

---

## 1. Introduction

### 1.1 Purpose

> What is this document for? Who should read it?

This SRS defines the functional and non-functional requirements for [Project Name]. It is intended for developers, QA engineers, and technical leads responsible for building and testing the system.

### 1.2 System Overview

> One paragraph. What does the system do at a high level? What tech stack will be used?

[e.g. A web-based purchase request system built on Laravel (PHP) + MySQL, hosted on AWS EC2. Users access it via desktop browser. It integrates with the existing Microsoft 365 email system for notifications.]

### 1.3 Definitions & Abbreviations

| Term         | Definition                            |
| ------------ | ------------------------------------- |
| [e.g. UAT]   | User Acceptance Testing               |
| [e.g. Admin] | System administrator with full access |
|              |                                       |

---

## 2. Tech Stack

| Layer           | Technology                            |
| --------------- | ------------------------------------- |
| Frontend        | [e.g. React / Blade / Vue]            |
| Backend         | [e.g. Laravel 11 / Node.js]           |
| Database        | [e.g. MySQL 8.0]                      |
| Authentication  | [e.g. Laravel Sanctum / Azure AD SSO] |
| Hosting         | [e.g. AWS EC2 / DigitalOcean]         |
| Storage         | [e.g. AWS S3 / Local disk]            |
| Email           | [e.g. SMTP via Microsoft 365]         |
| Version Control | [e.g. GitHub]                         |

---

## 3. User Roles & Permissions

| Role            | Description          | Permissions                           |
| --------------- | -------------------- | ------------------------------------- |
| [e.g. Staff]    | Regular end user     | [e.g. Create, view own requests]      |
| [e.g. Approver] | Department head      | [e.g. View, approve, reject requests] |
| [e.g. Admin]    | System administrator | [e.g. Full access, manage users]      |

---

## 4. Functional Requirements

> Each requirement must be testable. Use precise language — "must", "shall", "will".

### 4.1 Authentication & Authorization

| #     | Requirement                                                                |
| ----- | -------------------------------------------------------------------------- |
| FR-01 | The system must allow users to log in using email and password             |
| FR-02 | The system must lock the account after 5 consecutive failed login attempts |
| FR-03 | The system must redirect unauthenticated users to the login page           |
| FR-04 | Each user role must only access features permitted to their role           |

### 4.2 [Module Name — e.g. Purchase Request]

| #     | Requirement                                                                             |
| ----- | --------------------------------------------------------------------------------------- |
| FR-05 | The system must allow Staff to create a new purchase request                            |
| FR-06 | A purchase request must include: item name, quantity, estimated cost, and justification |
| FR-07 | The system must notify the Approver via email when a new request is submitted           |
| FR-08 | The Approver must be able to approve or reject a request with a comment                 |
| FR-09 | The Staff must be notified via email when their request is approved or rejected         |

### 4.3 [Module Name]

| #     | Requirement |
| ----- | ----------- |
| FR-10 |             |

---

## 5. Non-Functional Requirements

### 5.1 Performance

- The system must load any page within 3 seconds under normal load
- The system must support at least [X] concurrent users without degradation

### 5.2 Security

- All data transmission must use HTTPS (TLS 1.2 or higher)
- Passwords must be hashed using bcrypt or equivalent
- The system must prevent SQL injection, XSS, and CSRF attacks
- [e.g. Sensitive data must comply with PDPA requirements]

### 5.3 Availability & Reliability

- System uptime target: [e.g. 99.5% excluding planned maintenance]
- Scheduled maintenance must be communicated [X] hours in advance

### 5.4 Scalability

- [e.g. The system must be deployable behind a load balancer for horizontal scaling]

### 5.5 Usability

- The system must be fully functional on the latest versions of Chrome, Edge, and Safari
- The system must be responsive on screen widths from 1024px and above

---

## 6. Data Models

### 6.1 [Table Name — e.g. users]

| Column     | Type                             | Nullable | Description                |
| ---------- | -------------------------------- | -------- | -------------------------- |
| id         | BIGINT (PK)                      | No       | Auto-increment primary key |
| name       | VARCHAR(255)                     | No       | Full name                  |
| email      | VARCHAR(255)                     | No       | Unique, used for login     |
| password   | VARCHAR(255)                     | No       | Hashed                     |
| role       | ENUM('staff','approver','admin') | No       | User role                  |
| created_at | TIMESTAMP                        | No       |                            |
| updated_at | TIMESTAMP                        | No       |                            |

### 6.2 [Table Name — e.g. purchase_requests]

| Column           | Type                                  | Nullable | Description                |
| ---------------- | ------------------------------------- | -------- | -------------------------- |
| id               | BIGINT (PK)                           | No       | Auto-increment primary key |
| user_id          | BIGINT (FK → users.id)                | No       | Requestor                  |
| item_name        | VARCHAR(255)                          | No       |                            |
| quantity         | INT                                   | No       |                            |
| estimated_cost   | DECIMAL(10,2)                         | No       | In MYR                     |
| justification    | TEXT                                  | No       |                            |
| status           | ENUM('pending','approved','rejected') | No       | Default: pending           |
| approver_id      | BIGINT (FK → users.id)                | Yes      | Null until actioned        |
| approver_comment | TEXT                                  | Yes      |                            |
| created_at       | TIMESTAMP                             | No       |                            |
| updated_at       | TIMESTAMP                             | No       |                            |

---

## 7. API / Interface Requirements

> List any APIs this system exposes or consumes. Skip this section if there are no integrations.

### 7.1 Internal API Endpoints

| Method | Endpoint           | Auth Required  | Description                      |
| ------ | ------------------ | -------------- | -------------------------------- |
| POST   | /api/auth/login    | No             | Authenticate user, return token  |
| GET    | /api/requests      | Yes            | List requests (filtered by role) |
| POST   | /api/requests      | Yes            | Create a new request             |
| PATCH  | /api/requests/{id} | Yes (Approver) | Approve or reject a request      |

### 7.2 External Integrations

| System               | Purpose                  | Method   |
| -------------------- | ------------------------ | -------- |
| [e.g. Microsoft 365] | Send email notifications | SMTP     |
| [e.g. Existing ERP]  | Pull vendor data         | REST API |

---

## 8. Error Handling

- All API errors must return a consistent JSON response: `{ "status": "error", "message": "...", "code": ... }`
- Unhandled server errors must return HTTP 500 and log the full error server-side
- Validation errors must return HTTP 422 with field-level error messages
- The system must never expose stack traces or internal error details to end users

---

## 9. Constraints & Business Rules

> Hard rules the system must enforce. Not features — rules.

- [e.g. A purchase request above RM 10,000 requires two levels of approval]
- [e.g. A rejected request cannot be re-submitted — a new one must be created]
- [e.g. Users cannot approve their own requests]
- [e.g. All financial figures are stored and displayed in MYR]

---

## 10. Acceptance Criteria Summary

> High-level checklist before the system is considered complete.

- [ ] All functional requirements in Section 4 are implemented and tested
- [ ] All non-functional requirements in Section 5 are verified
- [ ] UAT completed and signed off by Business Owner
- [ ] No critical or high-severity bugs outstanding
- [ ] Data migration (if any) completed and verified
- [ ] System deployed to production environment
- [ ] End-user training completed

---

## 11. Approval & Sign-off

| Role           | Name | Signature | Date |
| -------------- | ---- | --------- | ---- |
| Tech Lead      |      |           |      |
| Product Owner  |      |           |      |
| Business Owner |      |           |      |
