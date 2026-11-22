---
name: flutter-sqlite-engineering
description: Expert SQLite database engineering for Flutter applications
category: database
enabled: true
---

# Flutter SQLite Engineering

Expert guidance for SQLite database design, implementation, and optimization in Flutter/Dart applications.

## Core Principles

### Architecture Decisions
- **sqflite**: Primary choice for SQLite in Flutter (most stable, well-maintained)
- **sqflite_common_ffi**: Required for desktop platforms (Windows, macOS, Linux)
- **Never assume mobile-only**: Design databases to work across platforms

### Worklist Architecture Pattern (Reference)
Your project uses:
- sqflite ^2.3.3 (Android)
- sqflite_common_ffi ^2.3.3 (Windows)
- Feature-first organization with repositories
- Per-user row isolation via `user_id`
- Covering indexes for performance

## Database Design

### Schema Best Practices
- Use foreign keys with `INTEGER NOT NULL REFERENCES` syntax
- Add covering indexes on frequently queried columns
- Isolate user data: `user_id TEXT NOT NULL` pattern
- Timestamp fields: `created_at`, `updated_at` with INTEGER for consistency
- Status fields: Use INTEGER (0/1/2) not TEXT for better indexing

### Migration Strategy
```dart
// Version your database schema
class DatabaseSchema {
  static const int VERSION = 1;
  
  static void onCreate(Database db, int version) async {
    await db.execute('''
      CREATE TABLE workers (
        id TEXT PRIMARY KEY NOT NULL,
        user_id TEXT NOT NULL,
        name TEXT NOT NULL,
        role TEXT NOT NULL,
        status INTEGER NOT NULL DEFAULT 0,
        created_at INTEGER NOT NULL,
        updated_at INTEGER NOT NULL,
        FOREIGN KEY (user_id) REFERENCES users(id)
      )
    ''');
    
    await db.execute('''
      CREATE INDEX idx_workers_user_id ON workers(user_id)
    ''');
  }
}
```

## Implementation Patterns

### Repository Pattern (Worklist Style)
```dart
class WorkerRepository {
  final Database _db;
  
  WorkerRepository(this._db);
  
  Future<List<Worker>> getAllForUser(String userId) async {
    final List<Map<String, dynamic>> maps = await _db.query(
      'workers',
      where: 'user_id = ?',
      whereArgs: [userId],
      orderBy: 'name ASC',
    );
    
    return maps.map((map) => Worker.fromMap(map)).toList();
  }
}
```

## References
- Official sqflite: https://github.com/tekartik/sqflite
- Flutter documentation: https://docs.flutter.dev/data
- Worklist project: Uses sqflite with sqflite_common_ffi