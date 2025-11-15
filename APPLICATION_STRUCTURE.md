# Ministry Application Structure

## Overview

The application structure is divided into three main user experiences:
- **Public Access & Foundation**
- **Authenticated Members**
- **Administrative/Leadership**

---

## A. Public Access & Foundation

These sections are accessible to all users without needing to log in.

### 1. Landing Page (Home)

This serves as the digital front door for the ministry.

- **Hero Banner**: A prominent display featuring the Church Name, Mission Statement, and Weekly Service Times.
- **Call-to-Actions (CTAs)**: High-priority buttons like "Join Discipleship," "Watch Live (Immediate)," and "Give (Donations)."
- **About The Ministry**: A succinct summary of the Vision, Mandate, and History of the Martyrs ministry.
- **Upcoming Events**: A dynamic widget showcasing major Conferences, Crusades, and key Announcements with dates and links.
- **Testimonials**: A rotating display of Lives Transformed to build social proof and encourage faith.
- **Quick Links**: Direct access icons/links to the ministry's presence on platforms like Spotify, Instagram, Telegram, and WhatsApp.
- **Footer**: Essential non-content links including Contact Information, Physical Address, Social Media Links, and Copyright details.

### 2. User Authentication & Authorization

The secure gateway for all personalized features.

- **Sign Up/Login**: Supports authentication via Email or Phone Number.
- **Forgot Password**: Standard recovery process.
- **Email Verification**: Mandatory step to confirm user identity and maintain list hygiene.
- **Two-Factor Authentication (2FA)**: Optional or mandatory security layer for all or specific user roles (e.g., Admins).
- **Role-Based Access Control (RBAC)**: Defines user privileges across the app:
  - **Normal Member**: Standard access to content, giving, and basic features.
  - **Worker/Volunteer**: Access to the Workers Section and department tools.
  - **Discipleship Student**: Access to the Discipleship Class module.
  - **Vetting Committee**: Private access to the Vetting Module.
  - **Admin/Pastor**: Full access to the Administration Panel.

### 3. Live Streaming Hub (Public View)

A dedicated page for real-time engagement.

- **Live Video Player**: Integration with stable platforms like YouTube, Vimeo, or RTMP for low-latency streaming.
- **Live Chat**: Real-time communication for prayer requests and engagement.
- **Countdown**: A timer to the Next Scheduled Service or broadcast.
- **Past Livestreams Archive**: Immediate access to previous services.

---

## B. Authenticated Member Features

Features accessible only after a user has logged in, offering a personalized experience.

### 4. Personalized Dashboard

The user's central hub immediately after login.

- **Daily Verse**: A rotating scripture to encourage daily devotion.
- **Content Highlights**: Features the Latest Sermon Uploaded and Upcoming Service Details.
- **Notifications Panel**: Aggregated alerts for class updates, assignment feedback, general announcements, and new tasks.
- **Tasks/Assignments**: A summary view for Students, Workers, and Committee members to track assigned duties.
- **Quick Actions**: Dynamic buttons based on the user's role and status, such as:
  - "Take Quiz"
  - "Continue Class"
  - "Join Live Stream"
  - "My Certificates"

### 5. Messages (Teachings & Sermons Hub)

The ministry's comprehensive digital library of teachings.

- **Audio/Video Sermons**: A searchable, filterable catalog of all recorded messages.
- **Categories & Series**: Organization based on topics like Revival, Faith, Prayer, Deliverance, and Discipleship.
- **Playlists & Integration**: Ability to create custom playlists and integration with Spotify for dedicated audio content.
- **Save/Favorites**: Users can mark and easily access their Favorite Messages.
- **Offline Mode (Future Mobile App)**: Planning for the ability to download content for offline viewing/listening on a mobile version.

### 6. Discipleship Class Module

A structured e-learning environment for spiritual growth.

- **Levels & Progression**: Organized progression through Class 1, Class 2, up to Graduation.
- **Learning Resources**: Access to Video Lessons, Downloadable Notes, and Assignments.
- **Submission System**: Functionality to Submit Homework and assignments for review.
- **Attendance Tracking**: Automated logging based on lesson/video completion or manual logging for live sessions.
- **Quiz Integration**: Seamless link to the Exams & Quizzes module for class assessments.

### 7. Exams & Quizzes

The assessment engine for Discipleship and Worker Vetting.

- **Quiz Types**: Supports Multiple-Choice Quizzes and formal Timed Exams.
- **Automatic Scoring**: Immediate feedback and calculation of results.
- **Progress Tracking**: Visual representation of user performance and completion status.
- **Results & Certificates**: Digital storage of all exam results, with the ability to Generate and Download Certificates upon completion.

### 8. Workers / Volunteers Section

A dedicated area for ministry service coordination.

- **Department Signup**: Users can formally Join a Department (e.g., Ushering, Technical, Media).
- **Task Assignments**: A system for leadership to distribute and track Task Assignments to specific teams or individuals.
- **Attendance & Scheduling**: Features for reporting/logging Attendance and viewing assigned Shift Schedules.
- **Ministry Announcements**: Private communication channel for worker-specific updates.

### 9. Giving / Donations

Secure, flexible digital giving options.

- **Giving Options**: Supports One-Time Giving, Monthly Partnership/Tithing, and Project Offerings.
- **Payment Integrations**: Secure gateways for global and local payments (e.g., Paystack, Stripe, Mobile Money (Momo)).
- **Giving History**: Personal record of all past donations for tax purposes.

### 10. Prayer Wall

A community feature for shared intercession.

- **Post Request**: Members can anonymously or openly Post Prayer Requests.
- **Encouragement**: Ability for other members to like, comment, or mark a request as "I Prayed For This."

### 11. Testimony Hub

A platform for members to share how God has moved.

- **Submission Form**: Structured form to Upload and Document Personal Testimonies.
- **Moderation**: Submissions are held for admin review before being published on the main page/feed.

### 12. Books / Resources

A curated library of digital and physical literature.

- **Digital Books/PDFs**: Accessible e-reading platform with built-in Notes functionality.
- **Physical Purchase Link**: Option to "Buy Physical Copy" linking to an external store or internal fulfillment system.

### 13. Account Settings & Profile

User management and preferences.

- **Profile Management**: Update Name, Profile Picture, Email, and Phone Number.
- **Security**: Functionality to Change Password.
- **Preferences**: Customize Notifications Preference and select Dark/Light Mode.
- **Downloads**: Centralized location for Certificate Downloads and other personalized resources.

---

## C. Administration & Leadership Tools

Private, high-level features for ministry staff, pastors, and committee members.

### 14. Vetting Committee Module

A secure, private area for church leadership and decision-makers.

- **Evaluation Tools**: System to Evaluate/Score Worker and Member Applications and conduct interviews.
- **Approval Workflow**: Functionality to Approve/Deny membership, department, or graduation applications.
- **Student/Worker Analytics**: View individual Exam Results, Attendance Records, and Progress Tracking.
- **Notes & Comments**: Private section to add leadership Comments and Notes on each student/worker profile.
- **Forms & Tasks**: Upload and distribute internal Tasks and Forms relevant to the committee's work.

### 15. Admin Panel & Management

The central command center for full app operation (Pastors/Staff).

- **User Management**: Tool to Manage, Edit, and Assign Roles to all users.
- **Content Upload Center**: Dedicated tools to Upload, Tag, and Categorize Sermons (audio/video), Books, and Events.
- **Learning Management System (LMS) Tools**: Creation and management of Classes, Lessons, and Exams.
- **Communication**: System to Send Site-wide Announcements and targeted notifications.
- **Livestream Management**: Control panel for scheduling and pushing the current Livestream source.

### 16. Analytics Dashboard

High-level reporting and performance metrics.

- **Membership Stats**: Tracking of Active Members, Sign-up Rates, and Role Distribution.
- **Engagement Metrics**: Data on Exams Completed, Streams Watched, and Content Consumption.
- **Giving Statistics**: Detailed reports on Giving Amounts, Frequency, and Project Funding Status.

---

## D. Special & Future Features

- **Bible Reading Plan**: A simple, built-in Daily Devotion tracker.
- **Martyrs Radio**: A 24/7 Audio Stream of worship and ministry content.
- **Podcast Integration**: Automatic feed ingestion to display and link to the ministry's podcast.
- **Multi-language Support**: Framework to allow users to switch between supported languages (e.g., English, French, Spanish).

---

## User Roles Summary

| Role | Access Level |
|------|-------------|
| **Guest** | Public pages, landing page, live streaming (public view) |
| **Normal Member** | All authenticated features, giving, prayer wall, testimonies |
| **Discipleship Student** | Member features + Discipleship Class Module + Exams |
| **Worker/Volunteer** | Member features + Workers Section + Department tools |
| **Vetting Committee** | Member features + Vetting Module + Evaluation tools |
| **Admin/Pastor** | Full access to all features + Admin Panel + Analytics |

---

## Technical Considerations

### Authentication & Security
- Email/Phone number authentication
- Email verification required
- Optional/Mandatory 2FA
- Role-Based Access Control (RBAC)
- Secure password recovery

### Payment Integration
- Paystack
- Stripe
- Mobile Money (Momo)

### Media Integration
- YouTube/Vimeo/RTMP for live streaming
- Spotify integration for audio content
- Video/Audio hosting and streaming

### Social Media Integration
- Instagram
- Telegram
- WhatsApp
- Podcast platforms

### Future Mobile App Features
- Offline content download
- Push notifications
- Mobile-optimized interface
