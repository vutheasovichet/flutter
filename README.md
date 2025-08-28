# Midterm App

A Flutter project that meets the following exam requirements:

1. **Splash Screen**
   - Shows app logo and name.
   - Waits 3 seconds then navigates to Login.

2. **Login Screen**
   - Email and Password fields with validation.
   - On success, navigates to Home.

3. **Register Screen**
   - Email, Phone (numeric, >=8 digits), Password, Confirm Password.
   - Proper validation and error messages.
   - On success, returns to Login.

4. **Home Screen**
   - AppBar with dynamic title.
   - BottomNavigationBar with 3 items: Home, Profile, Settings.

## Getting Started

1. Install Flutter: https://docs.flutter.dev/get-started/install
2. Unzip this project.
3. In the project root, run:
   ```bash
   flutter pub get
   flutter run
   ```

The default app icon is the Flutter debug icon. A simple logo for the splash screen is included at `assets/logo.png`.