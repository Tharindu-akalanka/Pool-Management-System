# Pool Management System

A React single-page application for managing pool-session bookings, attendance,
and pool operations for students, staff, and administrators. Firebase provides
authentication, data storage, and profile-image storage.

## Features

- Email/password sign-up and login with student, staff, and coach roles
- Date-based session booking with capacity, opening-day, and role restrictions
- Live booking and occupancy views for students and staff
- Pool closure and bilingual notice management for administrators
- QR-code attendance scanning for booked sessions
- User profiles with optional profile photos and a downloadable digital ID
- Admin views for occupancy, closures, attendance, and user management

## Tech stack

- React 19 and React Router
- Vite 7
- Tailwind CSS 4
- Firebase Authentication, Cloud Firestore, and Cloud Storage
- `html5-qrcode`, `react-qr-code`, and `html2canvas`

## Run locally

1. Install Node.js 22.12 or later.
2. Create or select a Firebase project. Enable Email/Password authentication,
   create a Cloud Firestore database, and configure Cloud Storage.
3. Configure the Firebase web app settings in `src/firebase.js`. Set up and test
   restrictive Firestore and Storage security rules before using real accounts
   or deploying; client-side role checks are not a security boundary.
4. Install packages and start the Vite development server:

   ```sh
   npm ci
   npm run dev
   ```

5. Open the local URL printed by Vite.

Run the available checks with:

```sh
npm run lint
npm run build
```

## Security and deployment notes

No Firestore or Storage security-rules files are included in this repository,
so backend authorization cannot be verified from the checked-in source. The
`Seeder` page is a development utility with an account-promotion action; remove
or restrict it before production use. Configure Firebase rules to enforce
authentication, ownership, and administrative permissions server-side.
