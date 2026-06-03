# HappySteps ERP — Teacher Web Panel User Guide

> **Role:** Teacher | **Platform:** Web Browser (Admin Panel)  
> **Access Level:** Class/subject-level access (attendance, homework, notices)  
> **Last Updated:** June 2026

---

## Table of Contents

1. [Role Overview](#1-role-overview)
2. [Logging In](#2-logging-in)
3. [Dashboard](#3-dashboard)
4. [Attendance](#4-attendance)
   - [Viewing Sessions](#41-viewing-sessions)
   - [Taking Attendance](#42-taking-attendance)
   - [Editing Attendance Records](#43-editing-attendance-records)
   - [Finalizing a Session](#44-finalizing-a-session)
5. [Homework](#5-homework)
   - [Creating Homework](#51-creating-homework)
   - [Editing Homework](#52-editing-homework)
   - [Publishing & Closing](#53-publishing--closing)
   - [Viewing & Grading Submissions](#54-viewing--grading-submissions)
6. [Notices](#6-notices)
   - [Creating a Notice](#61-creating-a-notice)
   - [Publishing & Archiving](#62-publishing--archiving)
7. [Timetable (View Only)](#7-timetable-view-only)
8. [Profile & Account Security](#8-profile--account-security)
9. [Frequently Asked Questions](#9-frequently-asked-questions)

---

## 1. Role Overview

As a **Teacher** using the web panel, you have access to a focused set of tools relevant to classroom operations. The web panel is particularly useful when you need a larger screen for complex tasks like building homework assignments with detailed descriptions and multiple attachments, or reviewing a full class list of submissions.

### What Teachers Can Access in the Web Panel

| Module | Access Level |
|--------|-------------|
| Dashboard | View KPI overview |
| Attendance | Create sessions, mark, edit records, finalize |
| Homework | Full CRUD, publish/close, grade submissions |
| Notices | Create, publish, archive |
| Timetable | View only |
| Profile | Edit own profile and change password |

### What Teachers Cannot Access

- Students → Admit, Edit, Delete, Documents, Promote (view only)
- Users → Create, Edit teachers or parents
- Fees → Any fee module
- Settings → Academic years, school configuration
- Schools → (Super Admin only)

> **Tip:** For marking attendance quickly during class, the mobile app (see [Teacher Mobile Guide](teacher-mobile-guide.md)) is faster. Use the web panel for detailed grading and homework creation.

---

## 2. Logging In

1. Open `https://your-domain.com/admin/login`
2. Enter your registered **Email** and **Password**
3. Click **Sign In**
4. You will be directed to the teacher dashboard

### Forgot Password
1. Click **Forgot Password?** on the login page
2. Enter your email address
3. Check your inbox for the reset link
4. Follow the link and set a new password

---

## 3. Dashboard

The teacher dashboard gives you a quick overview of your school context:

- **Students overview** — Total students in your school
- **Teachers overview** — Total teaching staff
- **Quick Links** — Shortcuts to Attendance, Homework, and Notices

---

## 4. Attendance

Navigate to **Attendance** in the left sidebar.

### 4.1 Viewing Sessions

The attendance index shows all sessions recorded in the school (filtered to your classes by default). Each row shows:

| Column | Description |
|--------|-------------|
| **Class & Section** | Which class the session was for |
| **Date** | Attendance date |
| **Period** | Period number (if period-based attendance) |
| **Status** | Draft or Finalized |
| **Total Students** | How many students were in the session |
| **Created By** | Which teacher recorded it |

**Filtering:**
- Use the **Class** and **Section** dropdowns to narrow the list
- Use the **Date** filter to find sessions by date range

---

### 4.2 Taking Attendance

1. Click **+ Take Attendance**
2. Select:
   - **Class** *(required)*
   - **Section** *(required)*
   - **Date** *(required)* — defaults to today
   - **Period Number** — required if your school uses period-based attendance
   - **Academic Year** — defaults to the current year
3. Click **Load Roster**
4. The student list loads with all students defaulting to **Present**
5. For each student, click to change their status:
   - **Present** (default) ✅
   - **Absent** ❌
   - **Late** ⏰
   - **Half Day** 🕐
6. Click the **Remarks** field next to any student to add a note (e.g. *"Medical leave, certificate to follow"*)
7. Click **Submit Attendance**

> If a session already exists for that class/date/period combination, the system will warn you to prevent duplicate sessions.

---

### 4.3 Editing Attendance Records

If you made an error in a submitted (but not yet finalized) session:

1. Open the session from the Attendance index
2. Click **Edit Record** next to the specific student
3. Change their status and/or remarks
4. Click **Save Record**

> Finalized sessions are locked. Only a School Admin can unfinalize them for further editing.

---

### 4.4 Finalizing a Session

Once you have verified the attendance is accurate:

1. Open the session detail page
2. Click **Finalize Session**
3. Confirm the action
4. The session is locked — status changes to **Finalized**

**Why finalize?** Finalized sessions feed into attendance reports and the parent's mobile app. Unfinalised sessions are treated as drafts and do not appear in official reports.

> You can still edit individual records within a finalized session via **Edit Record**, but you cannot add new records or change the session parameters.

---

## 5. Homework

Navigate to **Homework** in the left sidebar.

### 5.1 Creating Homework

1. Click **+ New Homework**
2. Complete the form:

**Assignment Details**
- **Title** *(required)* — Clear, descriptive title (e.g. *"Chapter 4 — Fraction Problems"*)
- **Class** *(required)* — Target class
- **Section** *(required)* — Leave as "All Sections" or pick one
- **Subject** *(required)* — The subject this homework belongs to
- **Academic Year** — Defaults to current year

**Content**
- **Description** *(required)* — Full assignment instructions. Be as detailed as possible — parents and students read this.
- **Due Date** *(required)* — The date by which students must submit
- **Due Time** — Specific time on the due date (optional, defaults to end of day)
- **Estimated Duration** — Approximate minutes to complete (helps parents plan)
- **Remarks** — Additional notes for parents (e.g. *"Use ruler and compass for geometry questions"*)

**Attachments**
- Click **+ Add Attachment** to upload worksheet PDFs, reference images, or audio files
- Multiple attachments are allowed
- Maximum file size: 10 MB per file

3. Click **Save as Draft** to save without publishing, OR click **Publish** to make it immediately visible to parents and students

---

### 5.2 Editing Homework

1. From the Homework index, click **Edit** next to the assignment
2. Modify any field
3. Click **Save Changes**

> Editing a published homework does not re-notify parents. If the change is significant, consider posting a Notice to alert parents.

---

### 5.3 Publishing & Closing

**Status transitions:**

| Current Status | Action | Result |
|---------------|--------|--------|
| Draft | Click **Publish** | Visible to parents/students on mobile app |
| Published | Click **Close** | Submission window closes; no new submissions |
| Closed | Click **Reopen** | Submission window reopens |

To transition status:
1. Open the homework detail page
2. Click the appropriate status button in the top-right action area

---

### 5.4 Viewing & Grading Submissions

1. Open a published homework
2. Click **Submissions** tab (or **View Submissions** button)
3. The submission roster shows:
   - Student name
   - Submission status: Not Submitted / Submitted / Graded
   - Submission date (if submitted)
   - File attachment (if the student uploaded work)
4. Click on a student's row to expand their submission
5. View their:
   - Submission remarks/notes from the student/parent
   - Attached file (click to download and open)
6. Click **Grade Submission**:
   - **Grade** — Select from: A+, A, B+, B, C, D, F
   - **Teacher Remarks** — Write personalized feedback
   - Click **Save Grade**
7. The grade is immediately visible to the parent on the mobile app

**Submission Summary:**
The homework detail page shows a quick ratio (e.g. *"7 / 12 Submitted"*) at the top so you can see overall class progress without opening every row.

---

## 6. Notices

Navigate to **Notices** in the left sidebar.

### 6.1 Creating a Notice

1. Click **+ New Notice**
2. Fill in:

| Field | Description |
|-------|-------------|
| **Title** | Clear, concise notice heading |
| **Notice Type** | General, Academic, Administrative, Event, Holiday, Exam, Urgent |
| **Content** | Full notice body — include all relevant details |
| **Target Audience** | General (everyone), Students, Parents, Teachers, or Class-specific |
| **Class / Section** | Shown when audience is Class-specific |
| **Attachments** | Upload PDFs, circulars, or images |
| **Publish Date** | Leave blank for immediate, or set a future date |
| **Expiry Date** | The notice auto-archives on this date |

3. Click **Publish Now** to immediately make the notice visible, or **Save as Draft**

### 6.2 Publishing & Archiving

**Publish a Draft:**
1. Open the notice
2. Click **Publish** → notice becomes visible to the target audience

**Archive a Notice:**
1. Open a published notice
2. Click **Archive** → the notice disappears from active feeds but is preserved in the archive

**Restore an Archived Notice:**
1. Filter notices to show **Archived** status
2. Click **Restore** → notice returns to published state

> Teachers cannot **pin** notices or permanently **delete** them — those actions are reserved for School Admins.

---

## 7. Timetable (View Only)

Navigate to **Timetable** in the left sidebar.

Teachers can view the timetable for any class and section:

1. Select **Class** and **Section** from the dropdowns
2. The weekly schedule grid loads showing all period slots
3. Your assigned periods are visually highlighted

Use this to check your schedule, verify subject assignments, or confirm period numbers before marking attendance.

> Teachers cannot add, edit, or delete timetable slots. Contact your School Admin for timetable changes.

---

## 8. Profile & Account Security

Click your name/avatar in the top-right corner → **My Profile**

### Updating Your Profile
- **Name** — Update your display name
- **Phone** — Update contact number
- **Avatar** — Upload a profile photo (JPG or PNG, max 2 MB)
- Click **Save Changes**

### Changing Your Password
1. Go to **Profile → Security** (or click **Change Password** tab)
2. Enter your **Current Password**
3. Enter a **New Password** (minimum 8 characters — use a mix of uppercase, lowercase, numbers)
4. Re-enter the new password to confirm
5. Click **Update Password**

### Removing Your Avatar
- On the profile page, click **Remove Avatar** to revert to the default initials avatar

### Logging Out
- Click your name/avatar in the top-right → **Logout**

---

## 9. Frequently Asked Questions

**Q: I marked a student absent by mistake. Can I fix it?**  
A: Yes. Open the attendance session → click **Edit Record** next to the student → change the status → save. This works for both draft and finalized sessions.

**Q: Can I see my full schedule for the week on the web panel?**  
A: Yes. Go to **Timetable**, select your class and section. All your assigned periods for the week are shown in the grid.

**Q: How do I know if a parent has submitted homework for their child?**  
A: Open the homework → click **Submissions**. The roster shows each student's submission status. Submitted entries show the submission date and any attached file.

**Q: Can I delete a published homework if it was created by mistake?**  
A: Yes. Go to the homework detail page → click **Delete**. This permanently removes the homework and all its submissions. Use with caution — parents will lose access immediately.

**Q: Can two teachers take attendance for the same class on the same date?**  
A: The system allows multiple sessions for the same class/date if your school uses period-based attendance (one per period). For daily attendance, creating a duplicate session for the same class/date is blocked.

**Q: What happens to homework after I close it?**  
A: Closed homework stops accepting submissions. Students and parents can still view the assignment and any grade/feedback given, but the submit button is removed. You can reopen it at any time.

**Q: Can I view notices that are targeted to parents only?**  
A: Yes. As an admin user, you can see all notices regardless of their target audience, for moderation purposes.

---

*For module access issues or permission errors, contact your School Admin.*
