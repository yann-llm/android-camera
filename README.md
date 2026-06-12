# My Application

A modern Android application built with Jetpack Compose, showcasing advanced camera features, media management, and local data persistence.

## Features

- **Advanced Camera Capabilities**: High-quality photo and video capture using CameraX.
- **Media Gallery**: Integrated vertical list of recent media and a horizontal preview bar within the camera view.
- **Immersive Media Viewer**: 
    - Full-screen viewing of photos and videos.
    - Pinch-to-zoom for images.
    - High-performance video playback using Google Media3 (ExoPlayer).
    - Infinite looping swipe navigation between media items.
- **User Profile**:
    - Customizable username and avatar.
    - Persistent storage using Jetpack DataStore.
    - Smart focus management for a seamless editing experience.
- **Smooth Navigation**: 
    - Bottom tabs for switching between Home and Profile.
    - Full support for swipe-to-switch tabs.
    - Intelligent back-button handling for nested states.
- **Modern UI/UX**: Built entirely with Jetpack Compose and Material 3.

## Tech Stack

- **UI**: Jetpack Compose, Material 3
- **Navigation**: Jetpack Navigation Compose
- **Camera**: CameraX (Core, Camera2, Lifecycle, View, Video)
- **Media**: MediaStore, Google Media3 (ExoPlayer)
- **Persistence**: Jetpack DataStore (Preferences)
- **Image Loading**: Coil (including video frame decoding)
- **Language**: Kotlin

## Getting Started

1. Clone the repository.
2. Open the project in Android Studio.
3. Sync Gradle and run on an Android device (minSdk 24).
