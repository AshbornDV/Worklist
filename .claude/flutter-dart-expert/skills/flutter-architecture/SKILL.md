---
name: flutter-architecture
description: Feature-first architecture, repository pattern, and clean separation of concerns
category: architecture
enabled: true
---

# Flutter Architecture

## Core Principles

### Feature-First Organization
Organize code by feature, not by layer:
```
lib/
  features/
    workers/
      data/
        models/
        repositories/
      domain/
        entities/
        usecases/
      presentation/
        screens/
        widgets/
        providers/
```

### Repository Pattern (Worklist Style)
```dart
abstract class Repository<T> {
  Future<List<T>> getAll();
  Future<T?> getById(String id);
  Future<void> insert(T entity);
  Future<void> update(T entity);
  Future<void> delete(String id);
}

class WorkerRepository implements Repository<Worker> {
  final Database _db;
  
  WorkerRepository(this._db);
  
  @override
  Future<List<Worker>> getAll() => /* implementation */
}
```

## Separation of Concerns

1. **Presentation Layer**: UI, widgets, providers
2. **Domain Layer**: Entities, use cases
3. **Data Layer**: Models, repositories, data sources

## Dependency Injection
Use provider at the app root, not in individual widgets.

## References
- Worklist project: Feature-first with Provider/ChangeNotifier
- Repository pattern with Foreign Key constraints
- Clean architecture principles
