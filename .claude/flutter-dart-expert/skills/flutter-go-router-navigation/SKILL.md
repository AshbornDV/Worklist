---
name: flutter-go-router-navigation
description: GoRouter navigation patterns and deep linking for Flutter apps
category: navigation
enabled: true
---

# Flutter GoRouter Navigation

## Core Principles
- **go_router**: Official Flutter router package
- **ShellRoute**: For nested navigation (Worklist uses this)
- **Deep linking**: URL-based navigation with web support

## Basic Setup

```dart
import 'package:go_router/go_router.dart';

final GoRouter router = GoRouter(
  routes: [
    GoRoute(
      path: '/',
      name: 'home',
      builder: (context, state) => const HomeScreen(),
    ),
    GoRoute(
      path: '/site/:id',
      name: 'siteDetail',
      builder: (context, state) => SiteDetailScreen(
        id: state.pathParam['id']!,
      ),
    ),
  ],
);
```

## ShellRoute for Nested Navigation (Worklist Pattern)

```dart
final GoRouter router = GoRouter(
  routes: [
    ShellRoute(
      builder: (context, state, child) {
        return MainScaffold(
          child: child,
        );
      },
      routes: [
        GoRoute(
          path: '/',
          name: 'dashboard',
          builder: (context, state) => const DashboardScreen(),
        ),
        GoRoute(
          path: '/sites',
          name: 'sites',
          builder: (context, state) => const SitesScreen(),
        ),
      ],
    ),
  ],
);
```

## Navigation in Widgets

```dart
// Navigate
context.go('/site/123');
context.push('/site/123');

// Go back
context.pop();

// Replace
context.go('/login'); // Clears stack
