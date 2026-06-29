# Enterprise HRM & Payroll System

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-4.x-green?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![React](https://img.shields.io/badge/React-18.x-61DAFB?logo=react&logoColor=black)](https://reactjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![DRF](https://img.shields.io/badge/Django_REST_Framework-3.x-red)](https://www.django-rest-framework.org/)
[![Live Demo](https://img.shields.io/badge/Live-Demo-brightgreen?logo=firefox)](http://182.48.94.12:3000/login)

> ⚠️ **This is a public showcase repository.** The source code is private as this is a production system deployed at [Feni Diabetes Hospital](https://fenidiabetic.org/). This README documents the project for portfolio purposes.

---

## 📌 Overview

**Enterprise HRM & Payroll System** is a production-grade, full-stack web application built for **Feni Diabetes Hospital, Feni, Bangladesh** to manage its entire human resources lifecycle — from employee onboarding and attendance tracking to complex government-scale payroll processing and leave management.

---

## 🚀 Live Demo

> **URL:** [http://182.48.94.12:3001/login](http://182.48.94.12:3001/login)  
> Self-hosted on Ubuntu VPS · Nginx · Gunicorn · AAPanel  
> ⚠️ Hosted on a private VPS — if unavailable, the server may be temporarily offline.

---

## 📸 Screenshots

### 1. Dashboard

| Central Dashboard                       |
| --------------------------------------- |
| ![Dashboard](screenshots/Dashboard.png) |

### 2. Organization

| Dashboard                                                | Branches                              | Departments                                 |
| -------------------------------------------------------- | ------------------------------------- | ------------------------------------------- |
| ![Organization Dashboard](screenshots/Org_Dashboard.png) | ![Branches](screenshots/Branches.png) | ![Departments](screenshots/Departments.png) |

| Designations                                  | Employment Types                                      | Trash                               |
| --------------------------------------------- | ----------------------------------------------------- | ----------------------------------- |
| ![Designations](screenshots/Designations.png) | ![Employment Types](screenshots/Employment_Types.png) | ![Trash](screenshots/Org_Trash.png) |

### 3. Employees

| Dashboard                                        | Employee Management                                         | Add Employee                                  | Trash                           |
| ------------------------------------------------ | ----------------------------------------------------------- | --------------------------------------------- | ------------------------------- |
| ![Dashboard](screenshots/Employee_Dashboard.png) | ![Employee Management](screenshots/Employee_Management.png) | ![Add Employee](screenshots/Add_Employee.png) | ![Trash](screenshots/Trash.png) |

### 4. Roster

| Roster Board                                  | Review Queue                                  | Approval Queue                                    | Shift Management                                      |
| --------------------------------------------- | --------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------- |
| ![Roster Board](screenshots/Roster_Board.png) | ![Review Queue](screenshots/Review_Queue.png) | ![Approval Queue](screenshots/Approval_Queue.png) | ![Shift Management](screenshots/Shift_Management.png) |

### 5. Attendance

| Presence Monitor                                      | Regularization                                    | Biometric Devices                                       |
| ----------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------- |
| ![Presence Monitor](screenshots/Presence_Monitor.png) | ![Regularization](screenshots/Regularization.png) | ![Biometric Devices](screenshots/Biometric_Devices.png) |

| Off-Day Adjustments                             | Holiday Calendar                             | Rule Settings                                   |
| ----------------------------------------------- | -------------------------------------------- | ----------------------------------------------- |
| ![Off-Day Adjustments](screenshots/Off_Day.png) | ![Holiday Calendar](screenshots/Holiday.png) | ![Rule Settings](screenshots/Rule_Settings.png) |

### 6. Leave

| Applications                                        | Approvals Queue                                     | Leave Balances                                    | Policy Configuration                                          |
| --------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------- |
| ![Applications](screenshots/Leave_Applications.png) | ![Approvals Queue](screenshots/Approvals_Queue.png) | ![Leave Balances](screenshots/Leave_Balances.png) | ![Policy Configuration](screenshots/Policy_Configuration.png) |

### 7. Payroll

| Payroll Runs                                  | Employee Salaries                                       | Pay Scales                                | Bonus Management                                      |
| --------------------------------------------- | ------------------------------------------------------- | ----------------------------------------- | ----------------------------------------------------- |
| ![Payroll Runs](screenshots/Payroll_Runs.png) | ![Employee Salaries](screenshots/Employee_Salaries.png) | ![Pay Scales](screenshots/Pay_Scales.png) | ![Bonus Management](screenshots/Bonus_Management.png) |

| Promotions & Increments                   | Loans & Advances                | Loan Policies                                   |
| ----------------------------------------- | ------------------------------- | ----------------------------------------------- |
| ![Promotions](screenshots/Promotions.png) | ![Loans](screenshots/Loans.png) | ![Loan Policies](screenshots/Loan_Policies.png) |

### 8. Settings

| Roles & Profiles                                    | Granular Permissions                                  |
| --------------------------------------------------- | ----------------------------------------------------- |
| ![Role Management](screenshots/Role_Management.png) | ![User Permissions](screenshots/User_Permissions.png) |

---

## ✨ Key Features

### 📊 1. Dashboard

- Real-time HR metrics and analytics.
- Department-wise employee distribution and active headcount.
- Quick widgets for pending approvals (Leaves, Roster Swaps, Payroll).

### 🏢 2. Organization Management

- **Dashboard**: High-level structural overview of the organization's footprint.
- **Branches**: Manage multi-location operations and branch-specific resources.
- **Departments**: Map organizational hierarchy for roster and payroll grouping.
- **Designations**: Dynamic job titles and reporting hierarchies.
- **Employment Types**: Configure employment contracts (Permanent, Probation, Contractual).
- **Trash**: Soft-deletion architecture allowing safe recovery of structural entities.

### 👥 3. Employee Management

- **Dashboard**: High-level metrics for headcount, departmental distribution, and recent hires.
- **Employee Management**: Central directory for tracking personal details, job history, status transitions (Active/Inactive), and disciplinary records.
- **Add Employee**: Structured onboarding workflows with dynamic branch and department assignments.
- **Trash**: Soft-deletion architecture allowing HR to safely purge or restore inactive profiles.

### 📅 4. Roster Engine

- **Roster Board**: Dynamic interface for monthly shift assignments and overlapping conflict detection.
- **Review Queue**: Peer-to-peer shift swap requests (Duty Exchange) pending colleague acceptance.
- **Approval Queue**: Final-stage HR authorization for shift exchanges, ensuring atomic database swap execution.
- **Shift Management**: Define dynamic shifts, timings, grace periods, and night-shift cross-day spanning rules.

### ⏱️ 5. Attendance Tracking

- **Presence Monitor**: Real-time tracking of employee presence, lateness, and absenteeism.
- **Regularization**: HR workflows to correct and override discrepancies in biometric attendance logs.
- **Biometric Devices**: Direct integration with UFace902 hardware for automated punch data syncing.
- **Off-Day Adjustments**: Manage compensatory off-days and schedule overrides.
- **Holiday Calendar**: Organization-wide mapping of public and religious holidays.
- **Rule Settings**: Configurable thresholds for lateness penalties, overtime logic, and shift grace periods.

### 🏖️ 6. Leave Management

- **Applications**: CSS-Grid based side-by-side calendar integration for seamless employee request submission.
- **Approvals Queue**: Multi-tier review workflow for HR and managers to resolve pending requests.
- **Leave Balances**: Automated tracking, carry-forward logic, and year-end processing.
- **Policy Configuration**: Configurable rules for Annual, Sick, Casual, including "Sandwich Rule" implementation.

### 💰 7. Payroll

- **Payroll Runs**: Automated calculation cycles, payslip generation, and deduction handling.
- **Employee Salaries**: Tiered, percentage-based salary slab definitions (House Rent, Medical, PF).
- **Pay Scales**: Configurable **Bangladesh Government Pay Scales** and grading steps.
- **Bonus Management**: Event-driven engine to disburse festival bonuses globally or by department.
- **Promotions & Increments**: Complete career actions tracking and salary adjustments.
- **Loans & Advances**: Employee loan request processing, approval workflows, and automated deductions.
- **Loan Policies**: Configurable organization-wide policies defining loan terms and limits.

### ⚙️ 8. Settings & Security

- Highly robust Multi-Tenant (Branch-Aware) Role Based Access Control (RBAC).
- Permissions are scoped **per module** and **per action**: `view`, `add`, `edit`, `delete`, `approve`, `reject`, `disburse`.
- Supports both inherited Role Templates and specific **User Overrides** (Smart Sync logic).
- Secure user registration, provisioning, and password reset via **OTP** (Brevo SMTP).
- **JWT-based** stateless authentication with strict token refresh logic.

---

## 🛠️ Tech Stack

| Layer        | Technology                                      |
| ------------ | ----------------------------------------------- |
| **Backend**  | Python, Django, Django REST Framework, Gunicorn |
| **Frontend** | React.js, Tailwind CSS, shadcn/ui, Axios        |
| **Database** | PostgreSQL                                      |
| **Email**    | Brevo SMTP (OTP / Password Reset)               |
| **Auth**     | JWT (JSON Web Tokens)                           |
| **DevOps**   | Ubuntu VPS, Docker, Nginx, AAPanel              |

---

## 🏗️ System Architecture

```
React Frontend (Port 3000)
        │
        ▼
   Nginx Reverse Proxy
        │
        ▼
Django REST API (Gunicorn)
        │
   ┌────┴────┐
   │         │
PostgreSQL  Worker Tasks
Database    (Celery Beat)
```

---

## 📬 Contact

**Md. Sayed Uddin** — Full Stack Developer  
📧 [sayeduddin.cse@gmail.com](mailto:sayeduddin.cse@gmail.com)  
🔗 [LinkedIn](https://linkedin.com/in/sayeduddinn)  
🐙 [GitHub](https://github.com/SayedUddinRayhan)

---

> Built with ❤️ for [Feni Diabetes Hospital](https://fenidiabetic.org/) · Feni, Bangladesh
