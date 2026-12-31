# Digital Wellness Platform

**A web app for keeping track of sleep, activity, water, mood and doctor's appointments.** Plain HTML, CSS and JavaScript, with Firebase for sign-in and storage.

**[Open the live app](https://ganath-avinash.github.io/Wellness-platform-MedTech-/)**

| Page | What it does |
|---|---|
| `index.html` | Sign up and log in |
| `dashboard.html` | Overview: latest entries, upcoming appointments, reminders |
| `wellness.html` | Daily log |
| `appointments.html` | Add, view and cancel appointments |
| `history.html` | Past entries |
| `profile.html` | Personal details |

## Run it

1. Create a [Firebase](https://console.firebase.google.com) project. Turn on **Email/Password** sign-in and create a **Firestore** database.
2. Put your project's settings in `js/firebase-config.js`.
3. Serve the folder and open http://localhost:8000:

```bash
python -m http.server 8000
```

More setup detail is in [`readme.txt`](readme.txt).

## Before real use

This is a student prototype, not a medical product. Firestore's "test mode" lets anyone read and write the data, so write proper access rules before storing anything personal.

Made by [Ganath Avinash](https://github.com/Ganath-Avinash). [CodeFlux](https://github.com/Ganath-Avinash/CodeFlux) is an early trial of the same pages in Docker.
