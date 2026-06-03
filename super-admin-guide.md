# HappySteps ERP — Super Admin User Guide

> **Role:** Super Admin | **Platform:** Web Browser  
> **Access Level:** Full system-wide access across all schools  
> **Last Updated:** June 2026

---

## Table of Contents

1. [Role Overview](#1-role-overview)
2. [Logging In](#2-logging-in)
3. [Dashboard](#3-dashboard)
4. [Schools Management](#4-schools-management)
   - [Viewing All Schools](#41-viewing-all-schools)
   - [Adding a New School](#42-adding-a-new-school)
   - [Editing School Details](#43-editing-school-details)
   - [Activating & Deactivating Schools](#44-activating--deactivating-schools)
   - [School Context Switcher](#45-school-context-switcher)
5. [User Management (System-Wide)](#5-user-management-system-wide)
   - [Creating a School Admin](#51-creating-a-school-admin)
   - [Viewing All Users](#52-viewing-all-users)
   - [Resetting a User Password](#53-resetting-a-user-password)
   - [Activating & Deactivating Users](#54-activating--deactivating-users)
6. [Auditing a School](#6-auditing-a-school)
7. [Profile & Security](#7-profile--security)
8. [Complete School Onboarding Checklist](#8-complete-school-onboarding-checklist)
9. [Frequently Asked Questions](#9-frequently-asked-questions)

---

## 1. Role Overview

The **Super Admin** is the platform-level operator of HappySteps ERP. This role sits above all school-level roles and has unrestricted access to every module, every school, and every piece of data in the system.

### What Super Admins Can Do

- Register and manage all schools on the platform
- Create and provision School Admin accounts for each school
- Switch their session context to any school to audit its data
- Activate or deactivate entire schools (locking out all associated users)
- Access every module of every school without restriction
- Manage any user across the entire platform

### What Super Admins Should NOT Do Regularly

- Directly edit school operational data (students, attendance, fees) — this should be done by School Admins
- Share Super Admin credentials — each operator should have their own account
- Deactivate a school without first notifying the school's admin

---

## 2. Logging In

1. Open your browser and navigate to `https://your-domain.com/admin/login`
2. Enter your **Email Address** and **Password**
3. Click **Sign In**
4. You will be redirected to the **Super Admin Dashboard**

> **Important:** If you see the message *"No school context is set"* on the dashboard, this is expected for Super Admins before selecting a school context. Use the School Switcher (described in section 4.5) to activate a school session.

### Forgot Password
1. Click **Forgot Password?** on the login page
2. Enter your registered email address
3. Check your inbox for a password reset link
4. Click the link and set a new secure password (minimum 8 characters, must include uppercase, lowercase, and a number)

---

## 3. Dashboard

The Super Admin dashboard shows system-wide statistics:

| Stat Card | What It Shows |
|-----------|--------------|
| **Total Schools** | Number of registered school tenants on the platform |
| **Total Students** | Sum of all active students across all schools |
| **Total Teachers** | Sum of all teacher accounts across all schools |
| **Total Parents** | Sum of all parent accounts across all schools |

> When a school context is active (via the School Switcher), the dashboard stats change to show only that school's data.

---

## 4. Schools Management

Navigate to **Administration → Schools** in the left sidebar.

### 4.1 Viewing All Schools

The schools index table shows:

| Column | Description |
|--------|-------------|
| **Name** | Official school name |
| **Code** | Unique short identifier (e.g. `GFA01`) |
| **Board** | Curriculum board (CBSE, ICSE, State Board, IB, IGCSE, Cambridge) |
| **City** | School city |
| **Principal** | Principal's name |
| **Status** | Active (green badge) or Inactive (red badge) |
| **Actions** | View, Edit, Toggle Status buttons |

**Searching & Filtering:** Use the search bar at the top of the table to filter schools by name or code.

---

### 4.2 Adding a New School

1. Click **+ Add School** button (top right of the Schools index page)
2. Fill in the School Registration form:

**School Identity**
- **School Name** *(required)* — Full official name (e.g. `Greenfield Academy`)
- **School Code** *(required)* — Short unique slug, letters/numbers only, no spaces (e.g. `GFA01`). This cannot be changed after creation.
- **School Board** *(required)* — Select from CBSE, ICSE, State Board, IB, IGCSE, or Cambridge International
- **School Type** — Primary, Secondary, or Higher Secondary

**Contact & Location**
- **Principal Name** *(required)* — Current principal's full name
- **Contact Email** *(required)* — Official school email
- **Contact Phone** — School's primary contact number
- **Address** — Full street address
- **City** *(required)* — City name
- **State** — State name
- **PIN Code** — Postal code

**Branding**
- **School Logo** — Upload PNG or JPG, max 2 MB. Displayed on the school's login page and receipts.

3. Click **Register School**
4. The school is created with **Active** status

> **Next Step:** After creating the school, immediately create a School Admin user account linked to this school (see Section 5.1).

---

### 4.3 Editing School Details

1. Go to **Administration → Schools**
2. Click **Edit** next to the school
3. Update any field (school code cannot be changed)
4. Click **Save Changes**

---

### 4.4 Activating & Deactivating Schools

**Deactivating a School:**
- Click the **Toggle Status** button next to a school
- Confirm the action in the dialog
- The school status changes to **Inactive**
- **Effect:** All associated admins, teachers, and parents are immediately locked out. The mobile app API will reject their tokens with `HTTP 403`.

**Activating a School:**
- Click **Toggle Status** on an inactive school
- Status changes to **Active** — all users can log in again immediately

> **Warning:** Deactivating a school affects all its users without warning. Notify the School Admin before deactivating.

---

### 4.5 School Context Switcher

The School Context Switcher is a dropdown located in the **top-right header navigation bar** (shown as the active school name or "Select School").

**How to Use:**
1. Click the school name / switcher dropdown in the top navigation
2. A list of all registered schools appears
3. Click on the school name you want to audit
4. The entire panel reloads in that school's context — dashboard, students, attendance, fees, and all other modules now show data for the selected school

**Switching Back:**
- Click the dropdown again and select a different school
- Or log out and log back in (your default context resets to the super admin global view)

> **Use Case:** Use the context switcher to investigate a reported issue, verify data entries made by a school admin, or audit fee collections for a specific school.

---

## 5. User Management (System-Wide)

Navigate to **Administration → Users** in the left sidebar.

### 5.1 Creating a School Admin

This is the most common Super Admin task after registering a new school.

1. Go to **Administration → Users → Create User**
2. Fill in the user form:

| Field | Value |
|-------|-------|
| **School** | Select the school this admin belongs to |
| **Role** | `School Admin` |
| **Name** | Admin's full name |
| **Email** | Admin's login email — must be unique in the system |
| **Password** | Temporary password (admin will be prompted to change on first login) |
| **Phone** | Optional contact number |

3. Click **Create User**
4. Share the email and temporary password securely with the school's principal

---

### 5.2 Viewing All Users

The users table lists all users across all schools. Columns include:
- Name, Email, Role, School, Status, Created Date

**Filters available:**
- Filter by Role (Super Admin, School Admin, Teacher, Parent)
- Filter by School
- Search by name or email

---

### 5.3 Resetting a User Password

If a user is locked out or has forgotten their password:

1. Go to **Administration → Users**
2. Find the user and click their **Edit** button
3. Scroll to the **Reset Password** section
4. Click **Send Password Reset Link** — a reset email is dispatched to the user's registered email
5. Alternatively, set a temporary password directly and communicate it securely

---

### 5.4 Activating & Deactivating Users

1. In the users table, locate the user
2. Click **Toggle Status**
3. Confirm the action
4. Inactive users receive `HTTP 401 Unauthorized` on all requests and cannot log in to either the web panel or mobile app

---

## 6. Auditing a School

When a school reports a data issue or you need to verify operations:

1. **Switch Context:** Use the School Context Switcher to enter the school's scope (Section 4.5)
2. **Check Dashboard KPIs:** Verify student, teacher, and parent counts match expected numbers
3. **Review Students:** Go to Students → verify enrollments, statuses, and class assignments
4. **Check Attendance:** Go to Attendance → verify sessions are being created and finalized
5. **Review Fees:** Go to Fees → Ledger to check payment records and outstanding balances
6. **Inspect Users:** Verify the school has appropriate teacher and parent accounts
7. **Switch Back:** Click the switcher to return to the global super admin view

---

## 7. Profile & Security

**Accessing Your Profile:** Click your avatar/name in the top-right corner → **My Profile**

### Updating Profile Information
- Update your name, phone number, and avatar photo
- Click **Save Changes**

### Changing Your Password
1. Go to **Profile → Security**
2. Enter your **Current Password**
3. Enter a **New Password** (min. 8 characters)
4. Confirm the new password
5. Click **Update Password**

### Logging Out
- Click your avatar in the top-right → **Logout**
- Your session is terminated and you are redirected to the login page

---

## 8. Complete School Onboarding Checklist

Use this checklist every time you register a new school on the platform:

```
STEP 1: School Registration
  [ ] Navigate to Administration → Schools → Add School
  [ ] Fill in school name, unique code, board, city, principal name, contact email
  [ ] Upload school logo
  [ ] Save — verify school appears in the schools list with Active status

STEP 2: School Admin Account
  [ ] Navigate to Administration → Users → Create User
  [ ] Set Role = School Admin
  [ ] Link to the newly created school
  [ ] Set a temporary password
  [ ] Save — verify account appears in the users list

STEP 3: Credential Handoff
  [ ] Securely share login URL, email, and temporary password with the school
  [ ] Confirm the School Admin can log in successfully
  [ ] Advise them to change their password immediately

STEP 4: Verify School Context
  [ ] Use the School Context Switcher to enter the new school
  [ ] Confirm dashboard loads for the correct school
  [ ] Verify no stale data from other schools appears

STEP 5: Handoff to School Admin
  [ ] School Admin proceeds with: Academic Year → Classes → Sections → Subjects → Teachers → Students → Fees
  [ ] Provide the School Admin Guide link for their reference
```

---

## 9. Frequently Asked Questions

**Q: Can a Super Admin accidentally edit another school's data while in audit mode?**  
A: Yes — when a school context is active, all operations affect that school. Always verify the active school shown in the header before making any edits.

**Q: What happens to data when a school is deactivated?**  
A: All data is preserved. The school is merely locked — no data is deleted. Re-activating the school restores full access immediately.

**Q: Can I create another Super Admin?**  
A: Yes. Create a user with the `Super Admin` role. All Super Admin accounts have identical platform-wide permissions.

**Q: Can a School Admin promote themselves to Super Admin?**  
A: No. Role assignment can only be done by an existing Super Admin from the Users module.

**Q: How many schools can the platform support?**  
A: There is no hard limit. Performance scales with the database server's capacity. Schools are isolated by `school_id` at the data layer.

**Q: Can I bulk-import schools from a spreadsheet?**  
A: Not currently. Schools must be registered one at a time through the Schools → Add School form.

---

*For technical escalations, contact the svdev engineering team. For platform access issues, verify your account status with another Super Admin.*
