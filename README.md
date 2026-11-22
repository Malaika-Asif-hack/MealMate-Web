# MealMate

A browser-based meal diary built with HTML, CSS, JavaScript, Firebase Authentication, and Cloud Firestore. Users can record meals and calorie estimates, revisit diary entries, and view a weekly report. The optional photo feature matches food keywords in the filename.

## Run locally

1. Configure a Firebase project for email/password sign-in and Cloud Firestore. Set its web app configuration in `firebase-config.js`. Apply and verify per-user Firestore access rules in your own Firebase project before storing personal data.
2. Serve the repository root with `python -m http.server 8000 --bind 127.0.0.1`.
3. Open `http://127.0.0.1:8000/` and choose **Get Started** to register.

## Project layout

The HTML files correspond to the landing page, account screens, dashboard, meal entry, diary, and weekly report. Firebase configuration is shared across the account and diary pages. The repository contains the web frontend. The Firebase project settings and deployed access rules are managed separately.
