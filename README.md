# DopaMind 

A productivity application designed specifically for individuals with ADHD to help them stay focused, reduce distractions, and manage daily tasks through a simple and motivating experience.

---

##  Overview

DopaMind is a mobile application that combines task management, focus sessions, app blocking, and progress tracking in one platform. It is designed to improve productivity and help users build consistent daily habits.

---

##  Features

- User Authentication (Email & Google Sign-In)
- Daily Task Management
- Task Prioritization
- Subtasks
- Focus Timer
- Focus Sounds
- App Blocking
- Progress Tracking
- User Profile Management
- Reminder System

---

##  Technologies Used

- Flutter (Dart)
- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- RESTful APIs
- Provider
- Shared Preferences

---

##  Project Structure

```text
lib/
├── models/
├── providers/
├── screens/
├── services/
├── widgets/
├── utils/
└── main.dart
```

---

##  Packages

- firebase_core
- firebase_auth
- cloud_firestore
- firebase_storage
- provider
- google_sign_in
- shared_preferences
- image_picker
- cached_network_image
- app_usage
- flutter_background_service
- zo_app_blocker
- audioplayers
- uuid
- intl

---

##  Installation

1. Clone the repository

```bash
git clone <repository_url>
```

2. Navigate to the project directory

```bash
cd dopamind
```

3. Install dependencies

```bash
flutter pub get
```

4. Configure Firebase

- Create a Firebase project.
- Enable Authentication.
- Enable Cloud Firestore.
- Enable Firebase Storage.
- Add `google-services.json` to the Android project.

5. Run the application

```bash
flutter run
```

---

## 🗄 Database

The application uses **Cloud Firestore**.

Main collections:

- Users
- Tasks

Firebase Storage is used for storing profile images.


---

##  Future Improvements

- AI-powered task recommendations
- Calendar integration
- Smartwatch support
- Advanced productivity analytics
- Multi-language support
