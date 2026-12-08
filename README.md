# Workout Journal

A lightweight, offline-capable progressive web application for tracking strength training blocks, managing exercise libraries, and logging workouts. Built with a zero-build-step architecture using vanilla JavaScript, Tailwind CSS, and Firebase (Google Sign-In + Cloud Firestore).

## Features

* **Google Sign-In & Cloud Sync:** Authenticate with a Google account and sync routines, exercise libraries, workout logs, plate inventory, and in-progress drafts across devices via Cloud Firestore (with offline persistence and local fallback).
* **Workout Logger:** Dynamic set tracking with automatic ramping warmups, working weight calculations based on Training Maxes, and AMRAP performance detection.
* **Plate Calculator:** Quick bar loading visualizer mapped to custom plate inventory pairs.
* **Exercise Library:** Categorized movement database with support for custom exercise creation and metric types (loaded vs. bodyweight/reps).
* **Calendar History:** Monthly grid view to review past session dates, durations, and training notes.
* **Routine & Data Management:** Full JSON backup export and additive import tools to merge custom routines without overwriting local history.

## Technology Stack

* HTML5 / Vanilla JavaScript (ES6+)
* Tailwind CSS (via Play CDN)
* Firebase Authentication (Google Provider) & Cloud Firestore (v11 Modular SDK via CDN)

## Firebase Setup

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. **Enable Google Authentication:**
   * Go to **Authentication -> Sign-in method -> Add new provider -> Google**, enable it, and save.
   * Under **Authentication -> Settings -> Authorized domains**, ensure your hosting domain (and `localhost` for local testing) is listed.
3. **Create Cloud Firestore Database:**
   * Go to **Firestore Database -> Create database**.
   * Set your **Security Rules** so each signed-in user can only access their own document:
     ```
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /users/{userId} {
           allow read, write: if request.auth != null && request.auth.uid == userId;
         }
       }
     }
     ```
4. **Add Web App Config:**
   * Go to **Project Settings -> General -> Your apps -> Add app (Web)**.
   * Copy the `firebaseConfig` values into `firebase-config.js`.

## Local Setup

1. Clone the repository and serve it over a local HTTP server (required for ES modules and Firebase Auth):
   ```bash
   npx serve .
   # or
   python3 -m http.server 8080
   ```
2. Open `http://localhost:8080` in your browser and sign in with Google.
