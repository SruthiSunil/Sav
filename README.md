# Our ₹1 Lakh Challenge – 2027

A mobile-friendly shared savings tracker for two people. It uses Firebase Authentication (anonymous sign-in) and Cloud Firestore for live syncing between phones.

## What is included
- 100-box board totaling exactly ₹1,00,000.
- Live shared board and savings history.
- Record each completed box with the contributor's name and date.
- Random box suggestion.
- Progress, completed boxes, and remaining target.
- Installable PWA shell.

## Important: one-time Firebase setup is required for shared syncing
This folder is the app source, not a hosted app. To use it on both phones, publish it to a static HTTPS host after configuring Firebase.

### 1. Create a Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. Add a Web App in Project Overview.
3. Copy the Firebase web configuration.
4. In `index.html`, replace the four placeholder values in `firebaseConfig`:
   - `PASTE_API_KEY`
   - `PASTE_PROJECT.firebaseapp.com`
   - `PASTE_PROJECT_ID`
   - `PASTE_APP_ID`

### 2. Enable sign-in and database
1. Firebase Console → Authentication → Get started → Sign-in method → enable **Anonymous**.
2. Firestore Database → Create database.
3. Start in production mode, then publish the rules in `firestore.rules`.

### 3. Publish Firestore rules
The included rules allow signed-in anonymous users to read/write a room document. A room code is a shared access key, not strong identity verification. Use a hard-to-guess code and do not post it publicly. For stronger privacy, add explicit member invitations and stricter rules before storing sensitive information.

### 4. Host the app
Deploy the folder to any static HTTPS host, such as Firebase Hosting:
1. Install Firebase CLI on a computer: `npm install -g firebase-tools`
2. Run `firebase login`
3. In this folder run `firebase init hosting` and choose your existing project; set public directory to `.` and configure as a single-page app: **No**.
4. Run `firebase deploy --only hosting`
5. Open the resulting HTTPS URL on both phones.

You can also use another static HTTPS host, provided it serves `index.html`, `manifest.webmanifest`, and `sw.js` from the same folder.

### 5. Join on both phones
- Open the hosted URL on phone 1, enter a room code of at least 6 characters and your name.
- On phone 2, open the same URL and enter the exact same room code, plus the other person's name.
- Add the app to the home screen from the browser menu if desired.

## Savings board maths
The original sequence ₹20, ₹40, …, ₹2,000 totals ₹1,01,000. This version uses ₹20 through ₹1,980 (99 boxes) and a final ₹1,000 box. Total = ₹1,00,000.

## Notes / current limitations
- This is a starter implementation. Firebase setup and hosting are required; this chat cannot publish it into your personal Firebase account.
- The board is designed for the 2027 calendar year, but it does not block entries outside 2027.
- Each completed box is one recorded contribution. To record a week's savings, choose a person and tap one or more boxes whose values add up to the amount saved that week.
- The included anonymous access + room-code approach is convenient for a private couple challenge but is not equivalent to verified named accounts. Do not use it for confidential financial records.
