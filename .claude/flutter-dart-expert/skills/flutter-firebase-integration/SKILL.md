---
name: flutter-firebase-integration
description: Firebase Authentication, Realtime Database, and Storage integration patterns
category: backend
enabled: true
---

# Flutter Firebase Integration

## Core Principles
- **firebase_auth**: Firebase Authentication (Google Sign-In)
- **firebase_database**: Firebase Realtime Database
- **Worklist pattern**: Firebase + local SQLite with latest-wins sync

## Firebase Authentication

```dart
import 'package:firebase_auth/firebase_auth.dart';
import 'package:google_sign_in/google_sign_in.dart';

class AuthRepository {
  final FirebaseAuth _auth = FirebaseAuth.instance;
  
  Future<UserCredential> signInWithGoogle() async {
    final GoogleAuthProvider googleProvider = GoogleAuthProvider();
    return await _auth.signInWithPopup(googleProvider);
  }
}
```

## References
- Firebase Flutter: https://firebase.flutter.dev/
- Worklist project: Uses Realtime Database with sqflite
- firebase_auth: ^6.5.4
- firebase_database: ^12.4.4
