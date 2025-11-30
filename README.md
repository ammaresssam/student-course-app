# Student Course Management App

A Flutter mobile application integrated with Firebase for managing student course enrollments.

## Features

- 🔐 **User Authentication** - Email/password registration and login using Firebase Auth
- 👤 **User Profiles** - Student profiles stored in Firestore
- 📚 **Course Management** - View, add, and delete courses
- ✅ **Enrollment System** - Enroll in courses with duplicate prevention
- 🗑️ **Delete Courses** - Remove courses with confirmation dialog
- ⚡ **Real-time Updates** - Live data synchronization using Firestore streams

## Technology Stack

- **Frontend**: Flutter (Dart)
- **Backend**: Firebase
  - Firebase Authentication
  - Cloud Firestore Database
- **Platform**: Android

## Screenshots

See `Student_Course_App_Documentation.pdf` for complete app screenshots and Firestore structure.

## Database Structure

```
Firestore Database
│
├── users (collection)
│   └── {userId}
│       ├── name: string
│       ├── email: string
│       └── createdAt: timestamp
│
└── courses (collection)
    └── {courseId}
        ├── courseName: string
        ├── courseCode: string
        ├── instructor: string
        ├── description: string
        └── enrollments (subcollection)
            └── {studentId}
                ├── studentId: string
                ├── studentName: string
                └── enrolledAt: timestamp
```

## Setup Instructions

### Prerequisites

- Flutter SDK (^3.9.2)
- Android Studio / VS Code
- Firebase account

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/student-course-app.git
cd student-course-app
```

2. Install dependencies:
```bash
flutter pub get
```

3. Configure Firebase:
   - Create a Firebase project at https://console.firebase.google.com
   - Add an Android app to your Firebase project
   - Download `google-services.json` and place it in `android/app/`
   - Update `lib/firebase_options.dart` with your Firebase configuration

4. Run the app:
```bash
flutter run
```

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

## Project Structure

```
lib/
├── main.dart                    # App entry point
├── firebase_options.dart        # Firebase configuration
└── screens/
    ├── login_screen.dart        # Login UI
    ├── register_screen.dart     # Registration UI
    ├── courses_screen.dart      # Course list and management
    └── add_course_screen.dart   # Add new course form
```

## Firebase Configuration

This app uses Firebase project: `school-app-68f6c`

Services enabled:
- Firebase Authentication (Email/Password)
- Cloud Firestore Database

## Author

**Ammar Essam**

## License

This project is for educational purposes.
