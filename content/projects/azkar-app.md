# Azkar App (Desktop Islamic Remembrance Companion)

## Overview

A rich desktop application designed for Muslims to maintain daily remembrance (Azkar), track prayer times, and stay connected with spiritual routines. Built with JavaFX and SQLite, with cross-platform desktop integration.

## Key Features

- **Morning & Evening Azkar**: Comprehensive authentic collection with counter, translation, and audio recitation.
- **Prayer Times & Qibla**: Accurate calculation based on geographic coordinates with custom adhan notifications.
- **Dark & Light Mode**: Seamless theme switching with high-contrast UI tailored for day and night reading.
- **Offline First**: All database records and prayer time tables are persisted locally in SQLite without requiring constant internet access.

## Architecture & Implementation

```
Azkar App
├── UI Layer (JavaFX / FXML)
│   ├── Main Dashboard Controller
│   ├── Azkar Counter & Audio Player
│   └── Settings & Notification Center
├── Core Engine
│   ├── Prayer Times Calculator
│   └── Daily Reminders Service
└── Persistence
    └── SQLite Local Database
```

## Technical Highlights

- **Thread Concurrency**: Used worker threads to handle audio playback and asynchronous time tracking without blocking the JavaFX Application Thread.
- **Modern Styling**: Custom CSS stylesheets applied to JavaFX nodes for smooth transitions and rounded glass-like surfaces.
