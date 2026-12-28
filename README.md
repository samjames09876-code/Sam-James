# Hanumant Logistics — Employee Attendance System

A mobile-friendly, single-page web attendance application for **Hanumant Logistics** with live camera face capture, background geofence verification, and role-based management.

## Features
- **Live Camera Check-In:** Employees check in using their device camera (no photo upload fallback).
- **Silent Geofence Validation:** Verifies check-in location against assigned store code coordinates in the background (distance rules are visible only to Admin).
- **Store Code Management (Admin):** Add, edit, and delete store codes (e.g., `TBT5`) with coordinates and radius settings.
- **Employee Roster:** Manage employees, roles, and editable assigned store codes.
- **Local Data Storage:** Stores data privately on the device using `localStorage`, with CSV export for backups.
- **Installable Android App (PWA):** Includes a Web App Manifest and **Install App** button for adding to the home screen in Android Chrome.

## Setup & Deployment (GitHub Pages)
1. Upload `index.html` (and this `README.md`) to your repository.
2. Go to **Settings → Pages**.
3. Under **Branch**, select `main` and folder `/ (root)`, then click **Save**.
4. Open the generated `https://<your-username>.github.io/<repo-name>/` URL on mobile to allow GPS and camera access.

## Tech Stack
- Single-file **HTML / CSS (Tailwind) / JavaScript**
- WebRTC Camera API & Browser Geolocation API
- Progressive Web App (PWA) Manifest + `localStorage`
