# Week 9 - Multi-Page Navigation Exercise (Stupid Clicker Game)

## Getting Started (Choose Your Method)

This repository contains a Flutter multi-page navigation exercise. We're providing **two ways to get started** because version compatibility issues can sometimes occur with Flutter.

### 📦 Method 1: Use the Complete Flutter App (Recommended)

**Best if:** You want the full project structure ready to go

1. Navigate to the `stupid_clicker_game/` folder
2. Open the folder in VS Code
3. Run `flutter pub get` in the terminal
4. Run the app

**Potential Issue:** The `pubspec.yaml` is configured for specific Dart/Flutter versions:
```yaml
environment:
  sdk: ^3.9.2
dependencies:
  flutter:
    sdk: flutter
```

If you encounter version errors, you can either:
- Edit the `pubspec.yaml` to match your Flutter/Dart versions, OR
- Use Method 2 below

---

### 🎯 Method 2: Copy Dart Files to Your Own Project (Fallback)

**Best if:** Method 1 gives you version errors or won't run

1. Create a brand new Flutter project on your machine:
   ```bash
   flutter create my_navigation_app
   ```
2. Navigate to the `option_b_dart_file_only/` folder in this repo
3. Copy all 6 `.dart` files into your new project's `lib/` folder
4. Run your app

**Why this works:** You're using your machine's Flutter/Dart versions with just our code files. No version conflicts!

---

## What's Inside

This exercise demonstrates:
- Creating multiple pages/screens in Flutter
- Navigation between pages using routes
- Basic app architecture for multi-page apps

**Files Included:**
- 6 Dart files containing the navigation logic and page widgets
- Complete Flutter project structure (if using Method 1)
- No additional packages required yet

---

## Troubleshooting

**"Version solving failed" error:**
→ Use Method 2 (copy Dart files to fresh project)

**"SDK version doesn't match" error:**
→ Try editing `pubspec.yaml` SDK versions or use Method 2

**App won't run:**
→ Make sure you ran `flutter pub get` first

**Still stuck?**
→ Check the README inside `stupid_clicker_game/` folder for more details

---

## Testing Multi-Method Approach

This is an experiment in providing flexibility for students with different development environments. Feedback welcome on which method worked best for you!

---

**Questions?** Ask in Slack or during class.
