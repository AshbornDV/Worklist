---
name: flutter-debugging
description: Debugging techniques, DevTools, and performance profiling
category: debugging
enabled: true
---

# Flutter Debugging

## Core Principles
- **Flutter DevTools**: Official debugging suite
- **Logging**: Structured logging with levels
- **Performance**: Frame timing, memory, CPU analysis

## Debugging Techniques

### Print Debugging
```dart
import 'package:logger/logger.dart';

final logger = Logger(
  printer: PrettyPrinter(
    methodCount: 2,
    errorMethodCount: 8,
    lineLength: 120,
    colors: true,
    printEmojis: true,
  ),
);

void main() {
  logger.i('Application started');
  logger.w('Warning message');
  logger.e('Error occurred', error, stackTrace);
}
```

### Widget Inspector
Use Flutter DevTools widget inspector to:
- Visualize widget tree
- Check widget properties
- Identify performance issues
- Debug layout problems

## Common Debugging Scenarios

### Black Screen Debug
1. Check console for errors
2. Verify routes exist
3. Check async initialization order
4. Use Flutter DevTools to inspect widget tree

### Performance Issues
1. Use **Performance** tab in DevTools
2. Look for jank (red frames)
3. Check build/render times
4. Use **CPU Profiler** for detailed analysis

### Memory Leaks
1. Use **Memory** tab in DevTools
2. Take heap snapshots before/after operations
3. Check for retained objects
4. Use **GC** button to force garbage collection

## Logcat Analysis (Android)
```bash
# View logs
flutter logs

# Filter by tag
adb logcat | grep 'FlutterLog'

# Debug native crashes
adb logcat | grep 'FATAL'
```

## References
- Flutter DevTools: https://docs.flutter.dev/development/tools/devtools
- Worklist project: Uses logging for debugging
- Performance best practices: https://docs.flutter.dev/perf
