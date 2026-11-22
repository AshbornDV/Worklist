---
name: flutter-windows-desktop
description: Windows desktop deployment, build configuration, and native integration
category: platform
enabled: true
---

# Flutter Windows Desktop

## Core Principles

### Build Requirements
- Visual Studio 2022 with "Desktop development with C++" workload
- Flutter Windows embedding

### Project Structure
```
windows/
  runner/
    main.cpp          # Windows entry point
    flutter_window.cpp # Flutter window embedding
    resource/         # Windows resources (icons, manifest)
  CMakeLists.txt    # CMake build configuration
```

## Build Commands

```bash
# Debug build
flutter run -d windows

# Release build
flutter build windows --release

# Windows-specific build
cd windows
cmake --build . --config Release
```

## Windows-Specific Configuration

### pubspec.yaml
```yaml
flutter:
  windows:
    enabled: true
    minimum-os-version: Windows 10
```

### Windows Manifest (windows/runner/app.manifest)
```xml
<assembly xmlns="urn:schemas-microsoft-com:asm.v1" manifestVersion="1.0">
  <trustInfo xmlns="urn:schemas-microsoft-com:asm.v2">
    <security>
      <requestedPrivileges>
        <requestedExecutionLevel level="asInvoker" uiAccess="false"/>
      </requestedPrivileges>
    </security>
  </trustInfo>
</assembly>
```

## References
- Flutter Windows docs: https://docs.flutter.dev/get-started/install/windows
- Worklist project: Uses sqflite_common_ffi for Windows
