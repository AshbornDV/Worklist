---
name: flutter-provider-state-management
description: Provider and ChangeNotifier state management patterns for Flutter
category: state-management
enabled: true
---

# Flutter Provider State Management

Expert guidance for Provider-based state management in Flutter applications.

## Core Principles

### Architecture Decisions
- **Provider**: Primary state management solution (used in Worklist)
- **ChangeNotifier**: Simple, testable state containers
- **MultiProvider**: Combine multiple providers at widget level

### Worklist Architecture Pattern
- Provider for app-wide providers (AuthProvider, SiteProvider, WorkerProvider, etc.)
- State lifecycle: Listen → Change → Notify → Rebuild

## Basic Provider Setup

```dart
import 'package:provider/provider.dart';

class AuthProvider extends ChangeNotifier {
  User? _user;
  bool _isLoading = false;
  
  User? get user => _user;
  bool get isLoading => _isLoading;
  bool get isLoggedIn => _user != null;
  
  Future<void> signIn() async {
    _isLoading = true;
    notifyListeners();
    
    try {
      final user = await FirebaseAuth.instance.signInAnonymously();
      _user = User.fromFirebase(user.user!);
    } finally {
      _isLoading = false;
      notifyListeners();
    }
  }
}
```

## MultiProvider Setup

```dart
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthProvider()),
        ChangeNotifierProvider(create: (_) => SiteProvider()),
        ChangeNotifierProvider(create: (_) => WorkerProvider()),
      ],
      child: const MyApp(),
    ),
  );
}
```

## References
- Official Provider: https://pub.dev/packages/provider
- Provider in Flutter docs: https://docs.flutter.dev/data/development/backend-and-client/state-mgmt/options/provider
- Worklist project: Uses Provider with ChangeNotifier pattern