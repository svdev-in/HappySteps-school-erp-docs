# HappySteps ERP — Teacher Mobile App User Guide

> **Role:** Teacher | **Platform:** Mobile App (Android / iOS)  
> **Access Level:** Attendance, Homework, Notices, Timetable  
> **Last Updated:** June 2026

---

## Table of Contents

1. [Role Overview](#1-role-overview)
2. [Getting Started](#2-getting-started)
   - [Installation](#21-installation)
   - [Logging In](#22-logging-in)
   - [First Launch](#23-first-launch)
3. [Bottom Navigation Overview](#3-bottom-navigation-overview)
4. [Dashboard Screen](#4-dashboard-screen)
   - [Welcome Card](#41-welcome-card)
   - [Today's Timetable](#42-todays-timetable)
   - [Quick Services](#43-quick-services)
5. [Attendance Tab](#5-attendance-tab)
   - [Viewing Past Sessions](#51-viewing-past-sessions)
   - [Filtering Sessions by Class](#52-filtering-sessions-by-class)
   - [Opening a Session](#53-opening-a-session)
6. [Marking Attendance (Full Flow)](#6-marking-attendance-full-flow)
   - [Step 1: Starting a New Session](#61-step-1-starting-a-new-session)
   - [Step 2: Configuring the Session](#62-step-2-configuring-the-session)
   - [Step 3: Marking the Roster](#63-step-3-marking-the-roster)
   - [Step 4: Submitting](#64-step-4-submitting)
   - [Step 5: Finalizing](#65-step-5-finalizing)
   - [Step 6: Editing Individual Records](#66-step-6-editing-individual-records)
7. [Homework Tab](#7-homework-tab)
   - [Viewing Your Homework List](#71-viewing-your-homework-list)
   - [Creating a New Homework Assignment](#72-creating-a-new-homework-assignment)
   - [Viewing Submissions](#73-viewing-submissions)
   - [Grading a Submission](#74-grading-a-submission)
8. [Notices Tab](#8-notices-tab)
9. [Profile Tab](#9-profile-tab)
   - [Viewing Your Profile](#91-viewing-your-profile)
   - [Changing Your Password](#92-changing-your-password)
   - [Toggling Dark Mode](#93-toggling-dark-mode)
   - [Logging Out](#94-logging-out)
10. [Push Notifications](#10-push-notifications)
11. [Tips & Best Practices](#11-tips--best-practices)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Role Overview

The **Teacher mobile app** gives you all the tools you need to manage your classroom from anywhere — mark attendance at the start of class, assign homework after a lesson, grade submissions during free periods, and post notices to keep parents informed.

### Mobile App vs Web Panel

| Task | Best Platform |
|------|--------------|
| Mark attendance quickly during class | **Mobile App** ✅ |
| View today's timetable at a glance | **Mobile App** ✅ |
| Create detailed homework with multiple attachments | Web Panel recommended |
| Grade many submissions with detailed feedback | Web Panel recommended |
| View and filter all attendance sessions | Either |
| Post quick notices | **Mobile App** ✅ |

---

## 2. Getting Started

### 2.1 Installation

**Android:**
1. Download the **HappySteps ERP** app from the Google Play Store
2. Install and open

**iOS:**
1. Download from the Apple App Store
2. Install and open

### 2.2 Logging In

1. On the login screen, enter your **Email Address** and **Password** (provided by your School Admin)
2. Tap **Sign In**
3. The app detects your role automatically (Teacher) and loads the teacher interface

**Credentials:** Your login credentials are the same as your web panel login.

### 2.3 First Launch

On first launch, the app will:
1. Request permission to send **Push Notifications** — tap **Allow** to receive homework submission alerts and notice updates
2. Load your profile and timetable
3. Take you directly to the **Dashboard**

---

## 3. Bottom Navigation Overview

The bottom tab bar has 5 tabs:

| Tab | Icon | Purpose |
|-----|------|---------|
| **Dashboard** | House icon | Your welcome card, today's timetable, quick actions |
| **Attendance** | Checkbox icon | View sessions, filter by class, mark new attendance |
| **Homework** | Book icon | Your homework list, create new assignments, grade submissions |
| **Notices** | Bell icon | School notices and announcements |
| **Profile** | Person icon | Your profile, password, dark mode, logout |

---

## 4. Dashboard Screen

### 4.1 Welcome Card

At the top, a branded card shows:
- Your name
- Your role badge ("CLASS TEACHER")
- A welcoming greeting

### 4.2 Today's Timetable

Below the welcome card, the **Timetable Widget** shows your periods for today:

Each period entry displays:
- **Period number** (e.g. *Period 1*)
- **Class & Section** (e.g. *Grade 3 — Sec A*)
- **Subject** (e.g. *Mathematics*)
- **Time** (e.g. *8:00 AM – 8:45 AM*)

The timetable automatically highlights the current period based on the time.

> Pull down anywhere to **refresh** the timetable if it looks outdated.

### 4.3 Quick Services

Two quick-access shortcut buttons:
- **Mark Attendance** — Jumps directly to the attendance marking screen
- **Add Homework** — Opens the homework creation form

---

## 5. Attendance Tab

### 5.1 Viewing Past Sessions

The attendance tab shows all past sessions logged for your classes:

Each session card displays:
- **Class & Section** — e.g. *Class 3 — Sec A*
- **Date** — Session date
- **Period Number** — (if applicable)
- **Status Badge** — `Finalized` (green) or `Draft` (amber)
- **Roster size** — Number of students in the session

### 5.2 Filtering Sessions by Class

At the top of the attendance tab:
1. Tap the **Class** dropdown and select a class
2. Tap the **Section** dropdown (appears after class is selected)
3. The sessions list filters to show only matching sessions

### 5.3 Opening a Session

Tap any session card to open the **Session Detail Screen**, which shows:
- Full student roster with their attendance status
- Individual status badges (Present / Absent / Late / Half Day)
- Any remarks recorded per student
- Session finalization status

From this screen, you can edit individual records or finalize the session.

---

## 6. Marking Attendance (Full Flow)

### 6.1 Step 1: Starting a New Session

Two ways to start:
- Tap **Mark Attendance** shortcut on the Dashboard
- Tap the floating **+ FAB button** on the Attendance tab

### 6.2 Step 2: Configuring the Session

The **Mark Attendance** screen appears with a configuration form:

| Field | Description |
|-------|-------------|
| **Class** *(required)* | Select the class |
| **Section** *(required)* | Select the section |
| **Date** *(required)* | Defaults to today — tap to change |
| **Academic Year** | Defaults to current year |
| **Period** | Only shown if school uses period-based attendance |

After filling in the details, tap **Load Students**.

### 6.3 Step 3: Marking the Roster

The student roster loads with all students defaulting to **Present**.

For each student, you see their name and a row of status buttons:

```
[ Ramesh Kumar ]  [Present ✅] [Absent ❌] [Late ⏰] [Half Day 🕐] [📝]
```

**To mark a student:**
- Tap **Absent** if the student did not come to school
- Tap **Late** if the student arrived after class started
- Tap **Half Day** if the student left/arrived mid-day
- Leave as **Present** if no change needed

**Adding Remarks:**
- Tap the **📝 notes icon** next to a student's name
- Type a brief note (e.g. *"Left at 11 AM, dental appointment"*, *"Parent informed via phone"*)
- Tap **Done** / **OK**

**Bulk Marking Tip:** If most students are present, only tap the few who are absent/late. The default is Present for everyone.

### 6.4 Step 4: Submitting

After marking all students:
1. Review the summary bar at the bottom (shows counts: Present X, Absent Y, Late Z)
2. Tap **Submit Attendance**
3. A success confirmation appears
4. The session is created in **Draft** status

### 6.5 Step 5: Finalizing

To lock the session and submit it for official records:

1. Open the session (from the Attendance tab)
2. Tap **Finalize Session**
3. Confirm the action

The status badge changes to **Finalized** (green). The attendance data is now included in:
- The school's attendance reports
- The parent's monthly calendar on the mobile app

> Finalize once you're confident the records are correct. You can still edit individual records after finalization.

### 6.6 Step 6: Editing Individual Records

If you made an error:
1. Open the session detail
2. Find the student
3. Tap **Edit** next to their record
4. Change the status and/or remarks
5. Tap **Save**

---

## 7. Homework Tab

### 7.1 Viewing Your Homework List

The homework tab shows all homework you have created, organized by status:

| Status | Meaning |
|--------|---------|
| **Draft** | Created but not published to parents |
| **Published** | Visible to parents and students on their apps |
| **Closed** | Submission deadline has passed or manually closed |

Each card shows:
- Title and subject
- Target class/section
- Due date
- Submission count (e.g. *8 / 12 Submitted*)

### 7.2 Creating a New Homework Assignment

Tap the **+ Create Homework** button (or use the dashboard shortcut):

**Assignment Form:**

| Field | Description |
|-------|-------------|
| **Class** *(required)* | Which class this is for |
| **Section** *(required)* | Which section (or All Sections) |
| **Subject** *(required)* | Subject this homework belongs to |
| **Title** *(required)* | Assignment title |
| **Description** | Detailed instructions |
| **Due Date** *(required)* | Deadline date |
| **Due Time** | Specific time on the due date |
| **Estimated Minutes** | How long the task should take |
| **Remarks** | Extra notes for parents |

**Attaching Files:**
- Tap **+ Add Attachment**
- Select a file from your device (PDF, image, or document)
- The file uploads and appears as a chip/tag in the form
- You can add multiple attachments

**Saving:**
- Tap **Save as Draft** — saves the homework privately; parents cannot see it yet
- Tap **Publish** — makes the homework immediately visible to parents and students, and sends a push notification

### 7.3 Viewing Submissions

1. Tap a published homework card to open it
2. Tap **View Submissions** (or the submission count chip)
3. The submission roster shows:
   - Each student's name
   - Status: Not Submitted / Submitted / Graded
   - Submission date/time
4. Tap any student's row to expand their submission details:
   - Their text remarks (if any)
   - Attached file download button

### 7.4 Grading a Submission

1. In the submission detail, tap **Grade Submission**
2. Fill in:
   - **Grade** — Select from A+, A, B+, B, C, D, or F
   - **Teacher Remarks** — Write personalized feedback (e.g. *"Good effort! Work on showing your steps."*)
3. Tap **Save Grade**
4. The grade appears immediately on the parent's app

---

## 8. Notices Tab

The Notices tab shows all notices published in your school. You can read any notice.

**To post a new notice:**
1. Tap the **+ New Notice** button (top right)
2. Fill in:
   - **Title** *(required)*
   - **Notice Type** — General, Academic, Event, Exam, Urgent
   - **Content** — Full notice text
   - **Target Audience** — General, Parents, Students, Teachers
   - **Class / Section** — If targeting a specific class
3. Tap **Publish** to post immediately, or **Save as Draft**

**Reading Notices:**
- Tap any notice card to open the full text
- If the notice has attachments, tap **Download** to save the file

**Pinned notices** appear at the top of the list with a pin icon.

---

## 9. Profile Tab

### 9.1 Viewing Your Profile

The profile tab shows:
- Your name, email, role
- Your school name
- Your phone number
- Your avatar photo

### 9.2 Changing Your Password

1. Tap **Change Password**
2. Enter your **Current Password**
3. Enter a **New Password** (min. 8 characters)
4. Re-enter the new password
5. Tap **Update Password**

> A toast confirmation will appear if successful. If the current password is wrong, an error message appears.

### 9.3 Toggling Dark Mode

1. On the Profile tab, find the **Dark Mode** toggle
2. Toggle it ON or OFF
3. The app's colour scheme updates immediately

Your theme preference is saved and persists across app restarts.

### 9.4 Logging Out

1. Tap **Sign Out** at the bottom of the Profile tab
2. Your session token is securely cleared from the device
3. The app returns to the login screen

> Logging out also unregisters your push notification token, so you will stop receiving alerts until you log in again.

---

## 10. Push Notifications

HappySteps sends push notifications for key events:

| Notification | Trigger |
|-------------|---------|
| Homework submission received | A parent submits work for one of your assignments |
| Notice published | A new notice is posted in your school |

**Enabling Notifications:**
- Push notifications require a physical device (Android or iOS)
- The app requests notification permission on first launch — tap **Allow**
- If you denied it initially, go to your device Settings → Apps → HappySteps → Notifications → Enable

**Note:** Notifications do not work in the Expo Go development app — only in installed production builds.

---

## 11. Tips & Best Practices

**Attendance Efficiency:**
- Mark attendance right when class starts while you have the roster in mind
- Use the bulk-default (everyone Present) and only tap exceptions — saves time
- Finalize attendance the same day so it appears in parent apps promptly

**Homework Quality:**
- Use the **Description** field generously — parents often help their children, and clear instructions reduce parent queries
- Set realistic **Estimated Duration** so parents can plan their child's study schedule
- Attach relevant worksheets or reference materials as PDFs

**Grading:**
- Grade submissions within 48 hours of the due date
- Use **Teacher Remarks** for motivational and constructive feedback, not just grades
- Consistency in grade standards across the class builds parent trust

**Notices:**
- For urgent communications (exam schedule changes, holidays), set the type to **Urgent** — it appears visually distinct in the parent's feed
- Archive old notices after their expiry date to keep the feed clean

---

## 12. Troubleshooting

**I can't log in:**
- Double-check your email and password (case-sensitive)
- Check if your account is active — contact your School Admin
- Try resetting your password via **Forgot Password** on the login screen

**The timetable shows nothing:**
- Your School Admin may not have set up the timetable yet
- Contact your School Admin to verify that timetable slots are assigned to your account

**Students are not showing when I load the roster:**
- The class/section may have no active students enrolled
- Contact your School Admin to verify student assignments to that section

**I get "Network Error" or "Cannot connect":**
- Check your internet connection (Wi-Fi or mobile data)
- Try pulling down to refresh
- If the issue persists, the server may be temporarily unavailable — try again in a few minutes

**Push notifications are not arriving:**
- Go to device Settings → Apps → HappySteps → Notifications → ensure it is enabled
- Log out and log back in to re-register your push notification token
- Note: push notifications require a physical device, not a simulator

**I submitted the wrong attendance status for a student:**
- Open the session → find the student → tap **Edit Record** → correct the status → save

---

*For account access issues, contact your School Admin. For app bugs or technical issues, contact the svdev support team.*
