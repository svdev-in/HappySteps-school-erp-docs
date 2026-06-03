# HappySteps ERP — School Admin User Guide

> **Role:** School Admin | **Platform:** Web Browser  
> **Access Level:** Full access to your school's data  
> **Last Updated:** June 2026

---

## Table of Contents

1. [Role Overview](#1-role-overview)
2. [Logging In & Dashboard](#2-logging-in--dashboard)
3. [First-Time School Setup (Checklist)](#3-first-time-school-setup-checklist)
4. [Academic Years](#4-academic-years)
5. [Classes & Sections](#5-classes--sections)
   - [Creating Classes](#51-creating-classes)
   - [Creating Sections](#52-creating-sections)
   - [Managing Students in a Class](#53-managing-students-in-a-class)
   - [Assigning Teachers to Classes](#54-assigning-teachers-to-classes)
6. [Subjects](#6-subjects)
7. [Timetable](#7-timetable)
8. [User Management](#8-user-management)
   - [Creating Teachers](#81-creating-teachers)
   - [Creating Parents](#82-creating-parents)
   - [Resetting User Passwords](#83-resetting-user-passwords)
9. [Student Management](#9-student-management)
   - [Admitting a Student (Individual)](#91-admitting-a-student-individual)
   - [Bulk Import via Excel](#92-bulk-import-via-excel)
   - [Viewing & Editing Students](#93-viewing--editing-students)
   - [Student Documents](#94-student-documents)
   - [Promoting Students](#95-promoting-students)
   - [Deactivating Students](#96-deactivating-students)
   - [Exporting Student Data](#97-exporting-student-data)
10. [Attendance Management](#10-attendance-management)
    - [Viewing Attendance Sessions](#101-viewing-attendance-sessions)
    - [Creating an Attendance Session](#102-creating-an-attendance-session)
    - [Finalizing & Unfinalizing Sessions](#103-finalizing--unfinalizing-sessions)
    - [Attendance Reports](#104-attendance-reports)
11. [Homework Management](#11-homework-management)
12. [Notices & Announcements](#12-notices--announcements)
13. [Fee Management](#13-fee-management)
    - [Fee Structures](#131-fee-structures)
    - [Assigning Fees to Students](#132-assigning-fees-to-students)
    - [Recording Payments](#133-recording-payments)
    - [Waivers & Discounts](#134-waivers--discounts)
    - [Payment Receipts](#135-payment-receipts)
    - [Fee Reports](#136-fee-reports)
14. [Import & Export History](#14-import--export-history)
15. [Settings](#15-settings)
16. [Profile & Account Security](#16-profile--account-security)
17. [Frequently Asked Questions](#17-frequently-asked-questions)

---

## 1. Role Overview

The **School Admin** is the primary operator of a single school on HappySteps ERP. You have complete administrative control over every module of your school — from student admissions to fee collections.

### Your Responsibilities
- Setting up and maintaining the school's academic structure (years, classes, sections, subjects)
- Managing all staff (teachers) and parent accounts
- Admitting and managing students throughout their enrollment
- Overseeing attendance reporting and compliance
- Managing the school's financial operations (fees, payments, receipts)
- Publishing official school notices and circulars
- Generating operational and financial reports

---

## 2. Logging In & Dashboard

1. Open `https://your-domain.com/admin/login`
2. Enter your Email and Password
3. Click **Sign In**

### Dashboard KPIs
After login, your dashboard shows:

| Card | Meaning |
|------|---------|
| **Total Students** | Active enrolled students |
| **Total Teachers** | Active teacher accounts |
| **Total Parents** | Registered parent accounts |

Scroll down to see recent activity and module shortcuts.

---

## 3. First-Time School Setup (Checklist)

If you are setting up your school for the first time, follow these steps in order:

```
[ ] Step 1:  Create current Academic Year (Settings → Academic Years)
[ ] Step 2:  Create Classes (Admin → Classes → Add Class)
[ ] Step 3:  Create Sections for each class
[ ] Step 4:  Register Subjects (Admin → Subjects)
[ ] Step 5:  Assign Subjects to Classes (Classes → [Class] → Subjects)
[ ] Step 6:  Create Teacher user accounts (Users → Create User)
[ ] Step 7:  Assign Teachers to Class/Section/Subject (Classes → [Class] → Teachers)
[ ] Step 8:  Build Timetable (Admin → Timetable)
[ ] Step 9:  Admit Students (Students → Admit New Student, or bulk import)
[ ] Step 10: Create Parent accounts and link to students
[ ] Step 11: Set up Fee Structures (Fees → Structures)
[ ] Step 12: Assign fees to students (Fees → Ledger → Assign Fee)
```

---

## 4. Academic Years

Navigate to **Settings → Academic Years**

Academic Years define the school calendar. All student enrollments, timetable configurations, attendance sessions, and homework assignments are linked to an academic year.

### Creating a New Academic Year
1. Click **+ Add Academic Year**
2. Enter:
   - **Label** — e.g. `2026–2027`
   - **Start Date** — First day of the academic year
   - **End Date** — Last day of the academic year
3. Click **Save**

### Setting the Current Year
1. Find the academic year in the list
2. Click **Make Current**
3. The system marks this year as active — new attendance sessions, homework, and enrollments will default to this year

> Only one academic year can be marked as current at any time.

---

## 5. Classes & Sections

Navigate to **Admin → Classes**

### 5.1 Creating Classes

1. Click **+ Add Class**
2. Fill in:
   - **Class Name** *(required)* — e.g. `Grade 1`, `Class 10`, `Standard 5`
   - **Display Order** — Numeric order for sorting (1, 2, 3...)
3. Click **Save Class**

### 5.2 Creating Sections

Each class can have multiple sections (A, B, C, etc.):

1. Click on a **Class** to open its detail page
2. Click **+ Add Section**
3. Enter:
   - **Section Name** *(required)* — e.g. `A`, `B`, `North`, `Orchid`
   - **Room Number** — Optional room identifier
   - **Capacity** — Maximum student count for this section
4. Click **Save Section**

### 5.3 Managing Students in a Class

1. Open a class → click **Students** tab
2. View the list of students assigned to each section
3. To **move a student** to a different section: click **Move** → select the target section → confirm

### 5.4 Assigning Teachers to Classes

1. Open a class → click **Teachers** tab
2. Click **+ Assign Teacher**
3. Select:
   - **Teacher** — from the dropdown of teacher accounts
   - **Subject** — the subject they will teach
   - **Section** — leave blank for homeroom/all sections, or select a specific section
4. Click **Assign**

To remove an assignment, click the **Remove** (trash) icon next to the assignment.

---

## 6. Subjects

Navigate to **Admin → Subjects**

### Creating a Subject
1. Click **+ Add Subject**
2. Fill in:
   - **Subject Name** *(required)* — e.g. `Mathematics`, `English`, `Science`
   - **Subject Code** — Short code (e.g. `MATH`, `ENG`)
   - **Subject Type** — Academic, Co-Curricular, Language, or Elective
   - **Color** — Choose a colour for timetable slot display
3. Click **Save**

### Assigning Subjects to Classes
Subjects can be assigned to specific classes via the class detail page:

1. Go to **Admin → Classes** → select a class
2. Click the **Subjects** tab
3. Check the subjects taught in this class
4. Click **Save Subject Assignments**

---

## 7. Timetable

Navigate to **Admin → Timetable**

The timetable is a weekly schedule grid for each class-section pair.

### Building a Timetable
1. Use the **Class** and **Section** dropdowns to select the target class
2. The weekly grid loads, showing Monday–Friday columns and period rows
3. Click on any empty slot to add a period:
   - Select **Subject**
   - Select **Teacher**
   - Enter **Start Time** and **End Time**
   - Enter **Period Number**
4. Click **Save Slot**

### Clearing the Timetable
To rebuild a class schedule from scratch:
1. Select the class and section
2. Click **Clear Timetable**
3. Confirm the action — all slots for this class-section are removed

> Clearing does not affect attendance sessions or homework already recorded against those slots.

---

## 8. User Management

Navigate to **Admin → Users**

### 8.1 Creating Teachers

1. Click **+ Create User**
2. Fill in:

| Field | Value |
|-------|-------|
| **Role** | `Teacher` |
| **Name** | Teacher's full name |
| **Email** | Unique login email |
| **Password** | Temporary password |
| **Phone** | Contact number |

3. Click **Create User**
4. Share the login credentials with the teacher
5. Assign them to classes via the Classes module (Section 5.4)

### 8.2 Creating Parents

1. Click **+ Create User**
2. Set **Role** to `Parent`
3. Fill in name, email, and password
4. Click **Create User**

> After creating the parent account, link them to a student by going to **Students → [Student] → Edit** and adding the guardian details including the parent's user account.

### 8.3 Resetting User Passwords

1. Find the user in the Users table
2. Click **Edit**
3. Click **Reset Password** — a secure reset link is emailed to the user
4. Or enter a new temporary password directly and click **Save**

### Deactivating a User
- Click **Toggle Status** next to the user
- Inactive users cannot log in to either the web panel or the mobile app

---

## 9. Student Management

Navigate to **Admin → Students**

### 9.1 Admitting a Student (Individual)

1. Click **+ Admit New Student**
2. Complete the multi-section form:

**Personal Information**
- Full Name, Date of Birth, Gender, Blood Group
- Admission Number (auto-generated or custom)
- Current Academic Year

**Academic Placement**
- Class and Section assignment
- Roll Number

**Contact & Address**
- Home address, city, state, PIN
- Emergency contact number

**Guardian Information**
- Guardian Name, Relationship (Father, Mother, Guardian)
- Guardian Email, Phone
- Occupation
- Guardian photo (optional)

3. Click **Admit Student**

### 9.2 Bulk Import via Excel

For large-scale admissions:

1. Go to **Admin → Imports → Students**
2. **Download Template:** Click **Download Excel Template** — this gives you the exact column format required
3. Fill in the Excel template with student data (one row per student)
4. Upload the completed file
5. Click **Upload & Preview** — the system parses the file and shows a preview table
6. Review the data — errors are highlighted in red with explanations
7. Fix errors in your Excel file and re-upload, OR proceed to import valid rows
8. Click **Confirm Import**
9. The system processes valid rows, creates student records, and reports how many succeeded and how many failed
10. Download the error report for failed rows to fix and re-import

### 9.3 Viewing & Editing Students

**Searching Students:**
- Use the search bar at the top of the Students index to search by name, admission number, or email
- Use filter dropdowns to filter by Class, Section, Academic Year, and Status

**Editing a Student:**
1. Click on a student's name to open their profile
2. Click **Edit**
3. Update any field
4. Click **Save Changes**

### 9.4 Student Documents

Official documents can be stored against each student's profile:

1. Open a student's profile
2. Scroll to the **Documents** section
3. Click **+ Upload Document**
4. Select **Document Type** (Birth Certificate, Transfer Certificate, Medical Certificate, Address Proof, Other)
5. Enter a description (optional)
6. Select the file (PDF, JPG, PNG — max 10 MB)
7. Click **Upload**

To delete a document, click the **Delete** icon next to it.

### 9.5 Promoting Students

At the end of the academic year, promote students to the next grade:

1. Open a student's profile
2. Click **Promote Student**
3. Select:
   - **New Class** — the next grade level
   - **New Section** — the assigned section
   - **New Academic Year** — the upcoming term
4. Click **Promote**

The student's old class assignment is archived under their history. They now appear in the new class.

### 9.6 Deactivating Students

Students who have left the school should be deactivated, not deleted:

1. Open the student's profile
2. Click **Toggle Status**
3. The student is marked **Inactive** — they are excluded from active rosters and attendance sessions
4. Their historical records remain accessible

### 9.7 Exporting Student Data

1. Go to **Admin → Exports → Students**
2. Apply filters:
   - Class, Section, Academic Year, Status
3. Click **Generate Export**
4. Wait for the export to process (usually under a minute)
5. Click **Download** to save the Excel file to your computer

---

## 10. Attendance Management

Navigate to **Admin → Attendance**

### 10.1 Viewing Attendance Sessions

The attendance index shows all sessions recorded in your school. Each session represents one attendance-taking event (e.g. daily roll call for Class 3A on 2026-06-01).

**Filters:** Filter by class, section, date range, and finalization status.

Session statuses:
- **Draft** — Attendance is recorded but not yet locked
- **Finalized** — Attendance is locked and counts toward reports

### 10.2 Creating an Attendance Session

Admins can take attendance directly from the web panel:

1. Click **+ Take Attendance**
2. Select:
   - **Class** and **Section**
   - **Date** (defaults to today)
   - **Academic Year**
   - **Period Number** (if the school uses period-based attendance)
3. Click **Load Roster** — the student list for that class/section appears
4. All students default to **Present** ✅
5. Click individual buttons to change status to:
   - **Absent** — Student was not present
   - **Late** — Student arrived late
   - **Half Day** — Student attended half the day
6. Add optional **Remarks** for individual students (e.g. *"Medical leave, parent informed"*)
7. Click **Submit Attendance**

### 10.3 Finalizing & Unfinalizing Sessions

**Finalizing a Session:**
1. Open a session from the index
2. Click **Finalize Session**
3. The session is locked — no further edits by teachers are possible
4. Attendance data from finalized sessions is used in reports

**Unfinalizing a Session (Admin Only):**
1. Open a finalized session
2. Click **Unfinalize** — this unlocks the session for corrections
3. Make corrections and re-finalize

> Individual records can be edited even in a finalized session by going to the record and clicking **Edit Record**.

### 10.4 Attendance Reports

Navigate to **Attendance → Reports**:

**Class Report:**
1. Select Class, Section, and Date Range
2. Click **Generate Report**
3. The report shows each student's:
   - Total school days
   - Days present, absent, late, half-day
   - Attendance percentage
4. Use the **Print** button to generate a printable report

**Student Report:**
1. Open any student's profile
2. Click **Attendance Report**
3. View a month-by-month breakdown for the selected student

---

## 11. Homework Management

Navigate to **Admin → Homework**

### Creating Homework
1. Click **+ New Homework**
2. Fill in:
   - **Title** *(required)* — Clear, descriptive title
   - **Class, Section, Subject** *(required)*
   - **Description** — Detailed instructions for the student
   - **Due Date and Time** *(required)*
   - **Estimated Duration** — Approx. minutes to complete
   - **Remarks** — Optional teacher notes for parents
   - **Attachments** — Upload PDF worksheets or reference files (multiple files allowed)
3. Choose **Save as Draft** or **Publish**

### Managing Homework Status
- **Draft** → homework is visible to admins but not to parents/students
- **Published** → visible to parents and students on the mobile app
- **Closed** → submission window is closed; no new submissions accepted
- **Reopened** → reopens a closed assignment if needed

Status transitions available from the homework detail page:
- Draft → **Publish**
- Published → **Close**
- Closed → **Reopen**

### Grading Student Submissions
1. Open a published homework item
2. Click **View Submissions**
3. The roster shows each student with their submission status
4. Click on a student submission to view their uploaded work
5. Click **Grade Submission**:
   - Select **Grade** (A+, A, B+, B, C, D, F)
   - Enter **Teacher Remarks**
   - Click **Save Grade**
6. The grade is immediately visible to the parent on the mobile app

---

## 12. Notices & Announcements

Navigate to **Admin → Notices**

### Creating a Notice
1. Click **+ New Notice**
2. Fill in:
   - **Title** *(required)*
   - **Notice Type** — General, Academic, Administrative, Event, Holiday, Exam, or Urgent
   - **Content** — Full notice body text
   - **Target Audience** — General (all), Students, Parents, Teachers, or Class-specific
   - **Class / Section** — Appears if audience is class-specific
   - **Priority / Pin** — Check to pin this notice at the top of all feeds
   - **Publish Date** — Set a future date for scheduled publication
   - **Expiry Date** — Set an automatic archiving date
   - **Attachments** — Upload PDFs, images, or forms
3. Click **Save as Draft** or **Publish Now**

### Managing Notice Status
| Action | Effect |
|--------|--------|
| **Publish** | Makes notice visible to the target audience |
| **Archive** | Hides the notice from active feeds (data preserved) |
| **Restore** | Brings an archived notice back to published state |
| **Pin / Unpin** | Locks the notice to the top of the feed |
| **Delete** | Permanently removes the notice |

---

## 13. Fee Management

Navigate to **Admin → Fees**

### 13.1 Fee Structures

Fee structures are templates that define the fee items and amounts for a class or school.

**Creating a Fee Structure:**
1. Go to **Fees → Structures → + Add Structure**
2. Fill in:
   - **Name** *(required)* — e.g. `Grade 1 Annual Tuition Fee 2026-27`
   - **Category** — Tuition, Transport, Exam, Activity, Library, Lab, Hostel, Uniform, Miscellaneous
   - **Frequency** — One-time, Monthly, Quarterly, Half-Yearly, Annual
   - **Amount** *(required)* — Base fee amount (in INR)
   - **Due Date** — When the fee is due
   - **Academic Year** — Which year this structure applies to
   - **Installments** — Enable installment plan with individual installment due dates and amounts
3. Click **Save Structure**

### 13.2 Assigning Fees to Students

Individual fee assignment (most common):
1. Go to **Fees → Ledger → Assign Fee**
2. Select **Student** from the dropdown (search by name)
3. Select **Fee Structure** to assign
4. Enter any **Discount Amount** or check **Full Waiver**
5. Add **Notes** if needed
6. Click **Assign Fee**

The student's fee appears in their ledger with status **Pending**.

### 13.3 Recording Payments

When a student makes a payment:
1. Go to **Fees → Ledger**
2. Find the student and click their fee entry
3. Click **+ Record Payment**
4. Enter:
   - **Amount Paid** *(required)*
   - **Payment Date** *(required)*
   - **Payment Method** — Cash, Online Transfer, Cheque, UPI, Card
   - **Transaction Reference** — Cheque number, UPI transaction ID, etc.
   - **Notes** — Any additional remarks
5. Click **Save Payment**

The fee status updates automatically:
- Full payment → **Paid** (green)
- Partial payment → **Partial** (yellow)
- Past due date, no payment → **Overdue** (red)

### 13.4 Waivers & Discounts

To grant a scholarship or fee waiver:
1. Open the student's fee entry in the Ledger
2. Click **Apply Waiver**
3. Enter:
   - **Waiver Amount** — Can be partial or full
   - **Reason** — Mandatory justification (e.g. *"Merit scholarship"*, *"Staff ward discount"*)
4. Click **Apply**

The waiver is logged with the admin's name, date, and reason for audit purposes.

### 13.5 Payment Receipts

Every recorded payment automatically generates an official receipt:
1. Open a student's fee entry
2. Under **Payment History**, click the **Receipt** icon next to any payment
3. The receipt opens as a printable web page with:
   - School name and logo
   - Student name and admission number
   - Fee description, amount, payment date
   - Unique receipt number
   - Payment method
4. Click **Print** to generate a physical copy

> Parents can also download receipts from the mobile app.

### 13.6 Fee Reports

Navigate to **Fees → Reports**:
- Filter by Class, Academic Year, Fee Category, and Status
- Summary shows total collected, total outstanding, and total waived
- Use the **Export** button to download the report as Excel

---

## 14. Import & Export History

Navigate to **Admin → Imports → History**

### Import History
Every bulk import operation is logged here:
- Date and time of import
- Imported by (which admin account)
- Type (Students)
- Total rows, successful rows, failed rows
- Status (Completed, Failed, Processing)

Click on any history record to see:
- Row-by-row success/failure breakdown
- Error messages for each failed row
- Download the failure report for correcting and re-importing

### Export History
Navigate to **Exports → Students**:
- Lists all generated export files
- Each entry shows: date, filters applied, row count, status
- Click **Download** to retrieve a previously generated Excel file

---

## 15. Settings

Navigate to **Admin → Settings**

### Academic Years Tab
- Add, edit, and manage academic year records
- Mark a year as current

### School Profile Tab
- Update school name, principal, address, contact details
- Upload or change the school logo

### Attendance Pattern
- **Daily Attendance** — One attendance session per day per class
- **Period-Based Attendance** — Multiple sessions per day (one per period)

> The attendance pattern determines how teachers mark attendance in the mobile app. Set this before teachers begin marking.

---

## 16. Profile & Account Security

Click your name/avatar in the top-right → **My Profile**

- **Update your name, phone, avatar photo**
- **Change Password:** Enter current password → new password → confirm → Save
- **Logout:** Click Logout to terminate your session

---

## 17. Frequently Asked Questions

**Q: Can I delete a student's record?**  
A: Student records are never permanently deleted to preserve academic history. Use **Deactivate** instead. Soft-deleted records are excluded from all active lists but retained in the database.

**Q: What happens if I import students with duplicate admission numbers?**  
A: The import system validates for duplicates. Rows with duplicate admission numbers are rejected and listed in the error report. Correct the duplicates and re-import those rows.

**Q: Can a teacher see the fee details of students?**  
A: No. Teachers do not have permission to access fee data. Only School Admins (and Super Admins) can view and manage fee records.

**Q: Can I reassign a student to a different class mid-year?**  
A: Yes. Open the student's profile → Edit → change the Class and Section fields → Save. This changes their active assignment. Historical attendance remains linked to the old class.

**Q: How do I give a parent access to the mobile app?**  
A: Create a Parent user account (Users → Create User, Role = Parent), then link them as a guardian to the student's profile. They can then log in to the mobile app with their email and password.

**Q: Can a parent have multiple children linked to their account?**  
A: Yes. Link the same parent account as a guardian to multiple students. The mobile app will show a sibling selector, allowing the parent to switch between children.

**Q: What is the difference between Draft and Published homework?**  
A: Draft homework is only visible to admin users in the web panel. Published homework appears on the parent's and student's mobile app and triggers a push notification.

**Q: Can I edit a finalized attendance session?**  
A: Finalized sessions can be unfinalized by a School Admin (Attendance → Session → Unfinalize). Individual records within a finalized session can also be edited directly (Session → Edit Record) without unfinalizing the entire session.

---

*For technical support, contact the svdev support team or your assigned Super Admin.*
