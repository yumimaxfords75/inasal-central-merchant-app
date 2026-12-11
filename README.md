# INASAL CENTRAL MERCHANT — Starter v1

A responsive, Android-installable Progressive Web App (PWA) starter for INASAL CENTRAL. It is designed for Android phones and tablets. It includes a dashboard, order capture, menu, inventory, expenses, sales summaries, CSV export, and staff-role records.

## Important current limitations

- This delivery is a **PWA source package**, not a signed native Android APK.
- It starts in **local demo mode**. Records are stored in that browser/device using localStorage. They do not yet sync between devices.
- Before live restaurant use, connect a Firebase project and implement Authentication + Firestore security rules. The included `firestore-schema.md` describes the recommended cloud structure.
- GrabFood and Foodpanda orders are manually recorded. Marketplace API integration requires separate platform approval and credentials.
- The sales summary is sales minus recorded expenses, not formal net profit. Add recipe costing, platform commissions, taxes, refunds and inventory usage for accurate profit reporting.

## Run locally

Serve this folder from a local web server (service workers require HTTPS or localhost). For example, with Python installed:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Install on Android phone or tablet

1. Host the folder on an HTTPS website (for example, Firebase Hosting).
2. Open the website in Chrome on Android.
3. Open Chrome's three-dot menu and choose **Install app** or **Add to Home screen**.
4. Launch INASAL CENTRAL MERCHANT from the home screen.

For a native APK/AAB, wrap the web app with Android Studio + Trusted Web Activity (TWA) or build a native Kotlin app. A release APK must be signed with your own release key.

## Firebase cloud setup (next implementation step)

1. Create a Firebase project at https://console.firebase.google.com/.
2. Register a Web App in the project and copy its Firebase config.
3. Enable Authentication (Email/Password) and Cloud Firestore.
4. Deploy the collections and security rules described in `firestore-schema.md`.
5. Implement Firebase SDK initialization and replace local-only CRUD with authenticated Firestore operations.
6. Create an Owner account first, then invite staff accounts with restricted roles.

Do not put service-account private keys in browser code. Enforce roles in Firestore Security Rules or trusted Cloud Functions; hiding buttons in the UI is not security.

## Suggested roles

- Owner: all modules, user invitations, settings, reports, exports.
- Manager: orders, menu, inventory, expenses, reports; no owner/security settings.
- Cashier: create/update orders; view menu; no expenses, staff, or settings.
- Kitchen staff: view order queue and update preparation status only.

## Business defaults

- Business: INASAL CENTRAL
- Currency: PHP (₱)
- Channels: Walk-in, GrabFood, Foodpanda
- Device target: Android phone + tablet
- Brand palette: deep green `#173b2b`, yellow `#f5c400`, white, light neutral background.
