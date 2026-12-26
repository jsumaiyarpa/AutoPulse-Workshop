# AutoPulse Workshop

**Smart Vehicle Service Booking and Workshop Management System**

AutoPulse Workshop is a native Android application developed as a CSE489 Mobile Programming group project at East West University. It connects car owners with workshops through vehicle management, service booking, AI-assisted diagnostics, and workshop management features.

## Project Information

- **Project Type:** Academic Group Project
- **Course:** CSE489 - Mobile Programming
- **Platform:** Android
- **Development Environment:** Android Studio

## Key Features

### Customer Features
- Customer registration and login
- Vehicle registration and garage management
- Workshop service booking
- AI-assisted vehicle diagnostics
- Service price estimation and promotional discounts
- Booking history and service progress tracking
- Booking and service notifications

### Workshop Owner Features
- Separate workshop owner dashboard
- Booking management and walk-in bookings
- Vehicle and customer record management
- Booking status monitoring
- Premium workshop analytics

### Special Features
- **AI-Assisted Diagnostics:** Combines local keyword-based classification with Google Gemini API to provide preliminary vehicle diagnostic guidance.
- **Service Progress Tracking:** Simulates booking progress through Pending, Diagnostic, In Service Bay, Quality Check, and Completed stages.
- **Dynamic Pricing:** Calculates estimated service costs based on service category, priority, membership benefits, and promotional codes.
- **Local and Cloud Storage:** Uses SQLite for local storage and Supabase for supported remote data synchronization.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java | Application logic |
| XML | User interface layouts |
| Android Studio | Development environment |
| SQLite | Local database |
| SharedPreferences | Local account and preference storage |
| Supabase | Remote database synchronization |
| Google Gemini API | AI-assisted diagnostics |
| Android Services | Background processing |
| Java Threads & ExecutorService | Asynchronous operations |
| BroadcastReceiver | Booking status updates |
| Android Notifications | Booking and service alerts |

## Project Structure

```text
AutoPulse-Workshop/
├── app/
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   ├── res/
│       │   └── AndroidManifest.xml
│       └── test/
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## Team Members

| Member | Responsibility | Contribution |
|---|---|---:|
| Muntasir Hossain | Implementation & Testing | 35% |
| Malek Hossain Jim | Layout Design & Implementation | 33% |
| Sumaiya Jannat Arpa | Documentation & Layout Design | 32% |

## My Contribution

My responsibilities in this group project included documentation and layout design, contributing 32% of the overall project work.

## Important Notes

- AI-generated diagnostic results provide preliminary guidance and do not replace professional mechanical inspection.
- Workshop service progress currently uses simulated status transitions rather than live data from external workshop equipment.
- AI diagnostics require an active internet connection and a successful Google Gemini API response.
- Remote synchronization depends on the availability and configuration of the Supabase instance.

## Academic Context

Developed as part of the **CSE489 - Mobile Programming** course at the Department of Computer Science & Engineering, East West University.

**Submission Date:** December 09, 2026

