# Student Course Management App
## Flutter & Firebase Documentation

---

## Project Overview

A mobile application built with **Flutter** and **Firebase** that allows students to:
- Register and login with email/password authentication
- View available courses
- Enroll in courses
- Add new courses to the system
- Delete courses

---

## Technical Stack

- **Frontend**: Flutter (Dart)
- **Backend**: Firebase
  - Firebase Authentication
  - Cloud Firestore Database
- **Platform**: Android

---

## App Screenshots

### 1. Login Screen

![Login Screen](C:/Users/ammar essam/.gemini/antigravity/brain/7a63023b-f91a-4004-bc51-13f3f4a830cd/WhatsApp Image 2025-11-30 at 03.48.31_0491a516.jpg)

The login screen allows existing users to sign in with their email and password.

---

### 2. Registration Screen

![Registration Screen](C:/Users/ammar essam/.gemini/antigravity/brain/7a63023b-f91a-4004-bc51-13f3f4a830cd/WhatsApp Image 2025-11-30 at 03.51.05_5cab6d75.jpg)

New students can create an account by providing their name, email, and password. User data is stored in Firestore.

---

### 3. Courses List Screen

![Courses List](C:/Users/ammar essam/.gemini/antigravity/brain/7a63023b-f91a-4004-bc51-13f3f4a830cd/WhatsApp Image 2025-11-30 at 04.00.25_efc41a28.jpg)

Displays all available courses with:
- Course name and code
- Instructor information
- Course description
- Enroll button
- Delete button (red icon)

---

### 4. Add Course Screen

![Add Course](C:/Users/ammar essam/.gemini/antigravity/brain/7a63023b-f91a-4004-bc51-13f3f4a830cd/WhatsApp Image 2025-11-30 at 04.03.52_4b75a009.jpg)

Allows users to add new courses to the system by entering:
- Course name
- Course code
- Instructor name
- Course description

---

### 5. Course Enrollment Confirmation

![Enrollment Success](C:/Users/ammar essam/.gemini/antigravity/brain/7a63023b-f91a-4004-bc51-13f3f4a830cd/WhatsApp Image 2025-11-28 at 19.20.31_051ff18e.jpg)

Shows successful enrollment confirmation message.

---

## Firebase Firestore Structure

### Database Collections

![Firestore Structure - Users Collection](C:/Users/ammar essam/.gemini/antigravity/brain/7a63023b-f91a-4004-bc51-13f3f4a830cd/WhatsApp Image 2025-11-30 at 04.08.13_b95f3efe.jpg)

**Users Collection**: Stores student profile information
- Document ID: User UID from Firebase Auth
- Fields:
  - `name`: Student's full name
  - `email`: Student's email address
  - `createdAt`: Timestamp of account creation

---

![Firestore Structure - Courses Collection](C:/Users/ammar essam/.gemini/antigravity/brain/7a63023b-f91a-4004-bc51-13f3f4a830cd/WhatsApp Image 2025-11-30 at 04.11.46_c740925b.jpg)

**Courses Collection**: Stores course information and enrollments
- Document ID: Auto-generated course ID
- Fields:
  - `courseName`: Name of the course
  - `courseCode`: Course code/number
  - `instructor`: Instructor name
  - `description`: Course description
- Subcollection: `enrollments`
  - Document ID: Student UID
  - Fields:
    - `studentId`: Reference to user
    - `studentName`: Student's name
    - `enrolledAt`: Enrollment timestamp

---

## Key Features

### ✅ Authentication
- Email/password registration
- Secure login with Firebase Auth
- User session management
- Logout functionality

### ✅ User Management
- User profiles stored in Firestore
- Automatic profile creation on registration
- Display user name on courses screen

### ✅ Course Management
- View all available courses
- Real-time updates using Firestore streams
- Add new courses with detailed information
- Delete courses with confirmation dialog
- Cascading delete (removes all enrollments when course is deleted)

### ✅ Enrollment System
- One-click enrollment in courses
- Duplicate enrollment prevention
- Enrollment data stored in subcollection
- Timestamp tracking for enrollments

---

## Database Schema

```
Firestore Database
│
├── users (collection)
│   └── {userId} (document)
│       ├── name: string
│       ├── email: string
│       └── createdAt: timestamp
│
└── courses (collection)
    └── {courseId} (document)
        ├── courseName: string
        ├── courseCode: string
        ├── instructor: string
        ├── description: string
        └── enrollments (subcollection)
            └── {studentId} (document)
                ├── studentId: string
                ├── studentName: string
                └── enrolledAt: timestamp
```

---

## Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^4.2.1
  firebase_auth: ^6.1.2
  cloud_firestore: ^6.1.0
  cupertino_icons: ^1.0.2
```

---

## Project Information

- **Project Name**: student_course_app
- **Firebase Project**: school-app-68f6c
- **Platform**: Android (SDK 21+)
- **Flutter SDK**: ^3.9.2
- **Development Environment**: Android Studio / VS Code

---

## Conclusion

This application successfully demonstrates:
- Integration of Flutter with Firebase services
- User authentication and authorization
- Real-time database operations
- CRUD operations (Create, Read, Update, Delete)
- Proper data modeling with collections and subcollections
- User-friendly interface with Material Design

The app provides a complete solution for managing student course enrollments with a scalable cloud-based backend.

---

**Developed by**: Ammar Essam  
**Date**: November 2025  
**Technology**: Flutter & Firebase
