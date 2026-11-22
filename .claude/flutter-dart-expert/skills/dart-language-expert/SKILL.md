---
name: dart-language-expert
description: Modern Dart language features, null safety, and best practices
category: language
enabled: true
---

# Dart Language Expert

## Core Principles

### Null Safety
- Use `?` for nullable types
- Use `!` only when certain value is non-null
- Use `late` for deferred initialization

### Modern Dart Features (Dart 3.x)

#### Records and Patterns
```dart
final (String name, int age) = ('Alice', 30);

switch (obj) {
  case (int a, int b):
    print('Two integers: $a, $b');
  default:
    print('Other pattern');
}
```

## References
- Dart Language Tour: https://dart.dev/guides/language/language-tour
- Dart 3 features: https://dart.dev/guides/language/whats-new
- Worklist project: Dart 3.14.0, SDK >= 3.2.0
