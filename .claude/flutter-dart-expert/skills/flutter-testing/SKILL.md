---
name: flutter-testing
description: Unit testing, widget testing, and integration testing patterns
category: testing
enabled: true
---

# Flutter Testing

## Core Principles
- **flutter_test**: Built-in Flutter testing framework
- **Unit tests**: Test individual functions/logic
- **Widget tests**: Test widget behavior in isolation
- **Integration tests**: Test full app flows
- **Patrol**: E2E testing for mobile

## Unit Testing Example

```dart
import 'package:test/test.dart';

void main() {
  group('Worker model', () {
    test('calculates overtime correctly', () {
      final worker = Worker(
        hoursWorked: 50,
        hourlyRate: 20,
      );
      
      expect(worker.overtimePay, equals(600)); // 10hrs * $20 * 3
    });
  });
}
```

## Widget Testing Example

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:provider/provider.dart';

void main() {
  testWidgets('displays worker name', (WidgetTester tester) async {
    await tester.pumpWidget(
      MultiProvider(
        providers: [
          ChangeNotifierProvider(create: (_) => WorkerProvider()),
        ],
        child: const MaterialApp(
          home: WorkerDetailScreen(workerId: '123'),
        ),
      ),
    );
    
    expect(find.text('John Doe'), findsOneWidget);
  });
}
```

## Mock Testing Example

```dart
import 'package:mocktail/mocktail.dart';

class MockWorkerRepository extends Mock implements WorkerRepository {}

void main() {
  late WorkerProvider provider;
  late MockWorkerRepository mockRepository;
  
  setUp(() {
    mockRepository = MockWorkerRepository();
    provider = WorkerProvider(mockRepository);
  });
  
  test('loads workers successfully', () async {
    when(() => mockRepository.getAll()).thenAnswer(
      (_) async => [Worker(id: '1', name: 'John')],
    );
    
    await provider.loadWorkers();
    
    expect(provider.workers.length, equals(1));
  });
}
```
