# Cloud To-Do (Firebase + Vanilla JS)

A simple real-time To-Do web app using Firebase Firestore (v9 modular). Tasks are stored in Firestore and sync in real-time across devices.

## Features
- Add tasks
- Mark tasks done / undone (real-time)
- Delete tasks
- Simple, minimal UI — ready to push to GitHub

## Files
- `index.html` — main UI
- `style.css` — styles
- `script.js` — Firebase + app logic

## Setup (quick)
1. Create a Firebase project at https://console.firebase.google.com/
2. Add a new *Web App* and copy the config object.
3. Enable **Firestore** (start in test mode while developing).
4. Replace the `firebaseConfig` object in `script.js` with your config.
5. Serve locally (recommended):
   - Option A: use a simple http server:
     ```bash
     # Python 3
     python -m http.server 8000
     # then open http://localhost:8000
     ```
   - Option B: use VSCode Live Server extension.

## Optional: Deploy with Firebase Hosting
1. Install Firebase CLI:
   ```bash
   npm install -g firebase-tools
   firebase login
   firebase init hosting
