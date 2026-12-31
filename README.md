# MealMate

> A browser-based meal diary and personal meal-tracking interface.

![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

## Overview

MealMate brings account registration, meal entries and diary history together in a multi-page web frontend. Users can record meals and estimates and revisit a weekly summary. The optional photo workflow identifies food keywords in filenames; it is not an image-recognition model.

| Page | Purpose |
| --- | --- |
| Landing / login / registration | Entry and account access |
| Dashboard / add meal | Overview and meal entry |
| Diary / weekly report | History and summaries |
| Profile / settings | Account preferences |

## Run locally

1. Create your own Firebase web app and enable email/password Authentication and Cloud Firestore.
2. Set its public web app configuration in `firebase-config.js`. Do not commit service-account credentials. Configure and verify per-user Firestore security rules before using personal data.
3. Serve the project root:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

## Structure

The nine HTML pages use shared styling and JavaScript. `firebase-config.js` initializes Firebase; `script.js` contains shared interaction and diary logic.

## Validation

All nine HTML pages were served over local HTTP, local asset/link checks passed, and the inline and external JavaScript files passed syntax checks. Firebase sign-in, deployed Firestore rules and real database operations were not tested; those require an authorised Firebase project.

The project is a frontend prototype; use fictional sample entries in demos.

**Maintained by Malaika Asif.**
