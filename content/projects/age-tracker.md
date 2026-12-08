# Age Tracker App

## Overview

A cross-platform mobile and web application that tracks birthdays, milestones, and real-time life statistics across both Hijri and Gregorian calendars.

## Key Features

- **Dual Calendar Synchronization**: Automatic bidirectional conversion between the Islamic Hijri calendar and Gregorian calendar.
- **Milestone Countdown**: Precise down-to-the-second countdown for upcoming family and friend birthdays.
- **Push Reminders**: Local and cloud notifications scheduled in advance of key celebrations.
- **Secure Cloud Backup**: User profiles and custom dates synced via NestJS backend to PostgreSQL.

## Architecture

- **Frontend**: Angular & Capacitor delivering native Android and iOS mobile builds with shared web code.
- **State Management**: Reactive signals and NgRx store for optimistic offline updates.
- **Backend**: NestJS REST API with TypeORM and PostgreSQL.
