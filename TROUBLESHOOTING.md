# Troubleshooting Guide

## Common Issues and Solutions

### 1. Flutter Command Not Found

**Problem:** Terminal doesn't recognize `flutter` command

**Solution:**
```bash
# Windows
# Add to System PATH: C:\src\flutter\bin

# macOS/Linux
# Add to ~/.bashrc or ~/.zshrc:
export PATH="$PATH:/path/to/flutter/bin"

# Then reload:
source ~/.bashrc  # or source ~/.zshrc
```

**Verify:**
```bash
flutter --version
```

---

### 2. No Devices Available

**Problem:** `flutter devices` shows no devices

**Solution for Android:**
```bash
# Start Android Emulator from Android Studio
# OR from command line:
flutter emulators
flutter emulators --launch <emulator_id>
```

**Solution for iOS (macOS only):**
```bash
# Start from Xcode
# OR from command line:
open -a Simulator
```

**Solution for Web:**
```bash
flutter run -d chrome
```

---

### 3. Dependencies Not Installing

**Problem:** `flutter pub get` fails

**Solution:**
```bash
# Clean and retry
flutter clean
rm -rf pubspec.lock
flutter pub get

# If still fails, check internet connection
# Try running with verbose:
flutter pub get --verbose
```

---

### 4. Build Failed on Android

**Problem:** Gradle build errors

**Solution:**
```bash
# Clean gradle
cd android
./gradlew clean
cd ..

# Clean flutter
flutter clean

# Reinstall
flutter pub get

# Try again
flutter run
```

---

### 5. Build Failed on iOS

**Problem:** CocoaPods or iOS build errors

**Solution:**
```bash
# Install CocoaPods if not installed
sudo gem install cocoapods

# Clean pods
cd ios
rm -rf Pods
rm Podfile.lock
pod install
cd ..

# Clean flutter
flutter clean
flutter pub get

# Try again
flutter run
```

---

### 6. Images Not Loading

**Problem:** Product images show error icons

**Cause:** This is normal if you're offline or images URLs are blocked

**Solution:**
- Ensure you have internet connection
- Images use Unsplash URLs which require internet
- They will load when connected

**Alternative:** You can replace image URLs in `lib/data/data_repository.dart` with local images

---

### 7. Hot Reload Not Working

**Problem:** Changes don't appear when saving

**Solution:**
```bash
# Stop the app (Ctrl+C)
# Run again with:
flutter run

# Or use hot restart:
# Press 'R' in the terminal where Flutter is running
```

---

### 8. App Crashes on Startup

**Problem:** App crashes immediately

**Checklist:**
1. Check all dependencies are installed:
   ```bash
   flutter pub get
   ```

2. Clean build:
   ```bash
   flutter clean
   flutter pub get
   ```

3. Check Flutter doctor:
   ```bash
   flutter doctor
   ```

4. Run in debug mode to see errors:
   ```bash
   flutter run --verbose
   ```

---

### 9. Performance Issues

**Problem:** App runs slowly

**Solutions:**
1. Run in release mode:
   ```bash
   flutter run --release
   ```

2. Use real device instead of emulator:
   ```bash
   flutter devices  # Find device ID
   flutter run -d <device-id>
   ```

3. Close other apps/emulators

---

### 10. Network Request Failed

**Problem:** Can't fetch data or images

**Checklist:**
- ✅ Check internet connection
- ✅ Disable VPN if active
- ✅ Check firewall settings
- ✅ For emulator: ensure it has network access

---

### 11. Xcode Build Issues (macOS)

**Problem:** iOS build fails with Xcode errors

**Solution:**
```bash
# Update Xcode
# Open Xcode, go to Preferences > Locations
# Ensure Command Line Tools is set

# Accept Xcode license
sudo xcodebuild -license accept

# Run flutter doctor
flutter doctor
```

---

### 12. Android License Not Accepted

**Problem:** Android SDK licenses not accepted

**Solution:**
```bash
flutter doctor --android-licenses
# Accept all licenses by typing 'y'
```

---

### 13. Emulator Won't Start

**Problem:** Android emulator fails to start

**Solutions:**

**Insufficient RAM:**
- Close other applications
- Reduce emulator RAM in AVD Manager

**Virtualization Not Enabled:**
- Enable VT-x (Intel) or AMD-V in BIOS
- On Windows: Enable Hyper-V

**Corrupted AVD:**
```bash
# Delete and recreate emulator in Android Studio
```

---

### 14. Provider Not Found Error

**Problem:** `Provider.of<CartProvider>` errors

**Cause:** Widget not wrapped in ChangeNotifierProvider

**Solution:** This shouldn't happen in this project as MainScreen is properly wrapped. If it does:
1. Ensure you're running the complete app from `main.dart`
2. Don't run individual screens separately

---

### 15. Render Overflow Errors

**Problem:** Yellow/black overflow warnings

**Solutions:**
- This project handles responsive design
- If you see these, try resizing the window
- On mobile, rotate device to test both orientations

---

## Quick Fixes Checklist

When something goes wrong, try these in order:

1. ✅ **Clean and rebuild:**
   ```bash
   flutter clean
   flutter pub get
   flutter run
   ```

2. ✅ **Restart the IDE:**
   - Close and reopen Android Studio/VS Code

3. ✅ **Restart the device/emulator:**
   - Stop and restart the emulator

4. ✅ **Check Flutter doctor:**
   ```bash
   flutter doctor -v
   ```

5. ✅ **Update Flutter:**
   ```bash
   flutter upgrade
   ```

---

## Getting More Help

### Useful Commands

```bash
# Check Flutter installation
flutter doctor -v

# List available devices
flutter devices

# Clean build files
flutter clean

# Get dependencies
flutter pub get

# Run with verbose output
flutter run --verbose

# Check for outdated packages
flutter pub outdated

# Analyze code
flutter analyze
```

### Resources

- **Flutter Documentation:** https://flutter.dev/docs
- **API Reference:** https://api.flutter.dev/
- **Stack Overflow:** https://stackoverflow.com/questions/tagged/flutter
- **Flutter Community:** https://flutter.dev/community

---

## Still Having Issues?

If none of these solutions work:

1. **Verify Flutter Installation:**
   ```bash
   flutter doctor -v
   ```
   Fix any issues shown

2. **Check Project Structure:**
   Ensure all files are in correct locations as shown in README

3. **Reinstall Flutter:**
   - Delete Flutter directory
   - Download fresh copy
   - Add to PATH
   - Run `flutter doctor`

4. **Create New Project:**
   ```bash
   flutter create test_app
   cd test_app
   flutter run
   ```
   If this works, Flutter is fine - issue is project-specific

---

## Pre-Presentation Checklist

Before your presentation, verify:

- ✅ Flutter runs: `flutter doctor`
- ✅ Dependencies installed: `flutter pub get`
- ✅ App runs: `flutter run`
- ✅ All features work:
  - Home screen loads
  - Categories filter
  - Search works
  - Cart adds/removes items
  - Product details show
- ✅ Internet connection for images
- ✅ Device/emulator ready

---

**Pro Tip:** Test your presentation setup the day before! Run through the entire demo to catch any issues early.

Good luck! 🍀
