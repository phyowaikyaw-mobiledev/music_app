# Ying Music - Music Streaming App UI

A modern music streaming application UI inspired by Spotify and Joox, built with Flutter as a learning project. This project demonstrates my understanding of Flutter widgets, responsive design, and modern music app interfaces.

## About This Project

I created this music app while learning Flutter to practice:
- Building modern, gradient-based UIs
- Implementing grid layouts for content
- Creating smooth bottom sheet interactions
- Working with hero animations
- Designing music player interfaces

## Features

**Login Screen**
- Spotify-inspired gradient design
- Clean authentication form
- Password visibility toggle
- Smooth fade-in animations

**Artists Library**
- Grid layout for artist cards
- Artist profile images with follower counts
- Genre categorization
- Interactive artist details modal

**Artist Details**
- Bottom sheet with artist information
- Follow functionality UI
- Popular tracks preview
- Shuffle play option

**Navigation Drawer**
- Profile access
- Library management
- Playlist organization
- Download section
- Settings and help

## Design Inspiration

This UI takes inspiration from popular music streaming platforms like:
- Spotify (color scheme and layout)
- Joox (artist card design)
- Apple Music (typography)

## Tech Stack

- Flutter & Dart
- Material Design components
- Hero animations
- Custom gradients
- Grid layouts

## Color Palette

```dart
const primaryGreen = Color(0xFF1DB954); // Spotify green
const background = Color(0xFF121212);   // Dark
const cardBackground = Color(0xFF282828);
const textWhite = Color(0xFFFFFFFF);
const textWhite70 = Color(0xB3FFFFFF);  // #FFFFFF70 in ARGB

```

## Project Structure

```
lib/
├── main.dart                # Login screen with animations
└── music_category.dart      # Artists grid and details
```

## How to Run

1. Ensure Flutter is installed

2. Clone the repository
```bash
git clone [your-repo-url]
cd music-app
```

3. Install dependencies
```bash
flutter pub get
```

4. Add artist images to assets folder and update pubspec.yaml:
```yaml
flutter:
  assets:
    - assets/
```

5. Run the app
```bash
flutter run
```

## What I Learned

Building this music app helped me understand:
- Creating modern, gradient-based dark mode UIs
- Implementing responsive grid layouts
- Working with bottom sheets and modals
- Using hero animations for smooth transitions
- Designing card-based content displays
- Managing navigation with drawers
- Creating reusable UI components

## Future Enhancements

Features I plan to add:
- Music player functionality
- Audio streaming integration
- Playlist creation and management
- Search functionality
- User favorites/likes system
- Album view screens
- Now playing bar
- Backend with Firebase

## Screenshots


<img src="screenshots/login.png" width="200"> <img src="screenshots/artists.png" width="200"> <img src="screenshots/selectedA.png" width="200"> <img src="screenshots/drawer.png" width="200"> <img src="screenshots/edit.png" width="200">

## Notes

- This is a UI-focused project (no audio playback yet)
- Artist images should be provided in the assets folder
- Designed for mobile devices (portrait mode)

## Development Environment

- Flutter SDK 3.x
- Dart
- VS Code / Android Studio

---

Built with Flutter 💚

Learning Flutter one project at a time!