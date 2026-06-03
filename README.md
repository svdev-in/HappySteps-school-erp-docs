# HappySteps ERP — User Guide Index

> **Product:** HappySteps ERP | **Company:** svdev | **Version:** 1.0  
> **Last Updated:** June 2026

---

## What is HappySteps ERP?

**HappySteps ERP** is a cloud-hosted, multi-school (SaaS) management platform built for Indian schools. It digitises the complete operational lifecycle of a school — student admissions, daily attendance, homework management, fee collection, and parent communication — under one unified system.

The platform is delivered as **two apps** that share a single backend:

| App | Who Uses It | Key Activities |
|-----|------------|----------------|
| **Web Panel** (browser) | Super Admin, School Admin, Teacher | School setup, student management, fee management, reports |
| **Mobile App** (Android / iOS) | Parent, Teacher | Attendance marking, homework, notices, fee tracking |

---

## Platform at a Glance

### Four Roles
| Role | Domain | Primary Platform |
|------|--------|-----------------|
| **Super Admin** | System-wide (all schools) | Web Panel |
| **School Admin** | One school — full operational control | Web Panel |
| **Teacher** | Class/subject level | Mobile App + Web Panel |
| **Parent** | Own child's data only | Mobile App |

### Core Modules
| Module | What It Does |
|--------|-------------|
| **Academic Years** | School calendar anchor for all data |
| **Classes & Sections** | Grade and subdivision structure |
| **Subjects & Timetable** | Subject registry and weekly schedule grid |
| **Students** | Full admissions lifecycle — admit, import, promote, export |
| **Attendance** | Session-based daily/period tracking with finalization |
| **Homework** | Assignment creation, file attachments, submission and grading |
| **Notices** | Targeted school announcements with pinning and scheduling |
| **Fee Management** | Structures, ledger, payments, waivers, receipts, reports |
| **Push Notifications** | Real-time alerts to parent and teacher mobile devices |

### Data Security
All data is strictly isolated per school using single-database multi-tenancy. Every record carries a `school_id`. No school can access another school's data — enforced at middleware, query, and policy layers.

---

## User Guides — By Role

Select the guide that matches your role and platform:

### Super Admin
> Full platform access across all schools. Manages school onboarding and user provisioning.

- [**Super Admin Guide** →](super-admin-guide.md)  
  Covers: registering schools, school context switcher, creating School Admin accounts, activating/deactivating schools, user management, onboarding checklist.

---

### School Admin
> Full control over a single school — academic structure, staff, students, fees, and communications.

- [**School Admin Guide** →](school-admin-guide.md)  
  Covers: first-time setup checklist, academic years, classes & sections, subjects, timetable, teacher & parent accounts, student admissions (individual + bulk import), student documents, promotion, attendance management, homework, notices, full fee management (structures → ledger → payments → waivers → receipts → reports), settings.

---

### Teacher
Teachers use both platforms. Choose the guide for your platform:

- [**Teacher Web Panel Guide** →](teacher-web-guide.md)  
  Covers: attendance sessions on desktop (mark, edit, finalize), detailed homework creation with attachments, grading submissions, posting notices, timetable view.

- [**Teacher Mobile App Guide** →](teacher-mobile-guide.md)  
  Covers: dashboard and today's timetable, full 6-step attendance marking flow, creating and publishing homework on mobile, grading submissions, posting notices, push notifications, troubleshooting.

---

### Parent
> View-only access to one child's data (or multiple children). Mobile app only.

- [**Parent Mobile App Guide** →](parent-mobile-guide.md)  
  Covers: login, sibling switcher, dashboard widgets (attendance, homework, fees, notices), monthly attendance calendar, homework viewing and submission, fee tracking and receipt download, push notifications, FAQs and troubleshooting.

---

## Quick Reference — Common Tasks

| Task | Role | Guide |
|------|------|-------|
| Register a new school | Super Admin | [Super Admin Guide](super-admin-guide.md#42-adding-a-new-school) |
| Switch school context to audit | Super Admin | [Super Admin Guide](super-admin-guide.md#45-school-context-switcher) |
| Create current academic year | School Admin | [School Admin Guide](school-admin-guide.md#4-academic-years) |
| Bulk import students via Excel | School Admin | [School Admin Guide](school-admin-guide.md#92-bulk-import-via-excel) |
| Promote students to next grade | School Admin | [School Admin Guide](school-admin-guide.md#95-promoting-students) |
| Record a fee payment | School Admin | [School Admin Guide](school-admin-guide.md#133-recording-payments) |
| Apply a fee waiver / scholarship | School Admin | [School Admin Guide](school-admin-guide.md#134-waivers--discounts) |
| Mark daily attendance (mobile) | Teacher | [Teacher Mobile Guide](teacher-mobile-guide.md#6-marking-attendance-full-flow) |
| Finalize an attendance session | Teacher | [Teacher Mobile Guide](teacher-mobile-guide.md#65-step-5-finalizing) |
| Create and publish homework | Teacher | [Teacher Mobile Guide](teacher-mobile-guide.md#72-creating-a-new-homework-assignment) |
| Grade a student submission | Teacher | [Teacher Mobile Guide](teacher-mobile-guide.md#74-grading-a-submission) |
| View child's attendance calendar | Parent | [Parent Mobile Guide](parent-mobile-guide.md#5-attendance-tab) |
| Submit homework on behalf of child | Parent | [Parent Mobile Guide](parent-mobile-guide.md#64-submitting-homework) |
| Download a fee payment receipt | Parent | [Parent Mobile Guide](parent-mobile-guide.md#83-downloading-payment-receipts) |

---

*For technical support, contact your school administrator or the svdev support team.*
