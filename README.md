# Grama Waste Tracker – Smart Waste Management System

Grama Waste Tracker is an Android application developed to improve garbage collection monitoring and waste management in villages and semi-urban areas. It connects residents, garbage collection drivers, and Panchayat administrators through real-time vehicle tracking, garbage reporting, and digital monitoring.

## Features

- **Role-Based Authentication:** Separate Resident, Driver, and Admin dashboards using Firebase Authentication.
- **Live Vehicle Tracking:** Monitor garbage collection vehicles using Google Maps API and Firebase Realtime Database.
- **ETA Monitoring:** Display approximate arrival times and vehicle status updates.
- **Push Notifications:** Alert residents when collection vehicles approach nearby locations.
- **Blackspot Reporting:** Capture and upload garbage accumulation images with location information.
- **Admin Management:** Monitor reports, assign drivers, and track cleanup activities.
- **Waste Segregation:** Information about wet, dry, plastic, and electronic waste.
- **Collection Schedules:** Provide waste collection schedule information.
- **Multilingual Support:** Kannada and English language switching.

## Tech Stack

- Java and Kotlin
- Android Studio
- XML
- Firebase Authentication
- Firebase Realtime Database
- Google Maps API
- SQLite
- REST APIs
- Git and GitHub

## Application Modules

| Resident | Driver | Admin |
|---|---|---|
| Track vehicles | Live tracking | Monitor reports |
| Report blackspots | Manage assigned tasks | Assign drivers |
| View schedules | Update cleanup status | View uploaded images |
| Waste guidance | Navigate to locations | Supervise cleanup |

## Project Architecture

```text
Resident ───┐
Driver ─────┼── Grama Waste Tracker
Admin ──────┘          |
                Firebase Services
                       |
              Firebase Realtime DB
                       |
                 Google Maps API
```

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/SOMUG12/Grama-Waste-Tracker.git
```

2. Open the project in Android Studio.
3. Configure Firebase and Google Maps API credentials.
4. Sync Gradle and run the application.

## Future Enhancements

- AI-based waste classification.
- Intelligent collection route optimization.
- Predictive waste collection planning.
