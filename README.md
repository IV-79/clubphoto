# Club Photo Tain-Tournon

Official website of the **Club Photo Tain-Tournon**, a French amateur photography club. It covers both the public showcase and the members' area.

🌐 **Live:** [www.clubphototournontain.fr](https://www.clubphototournontain.fr/)

> **About this project:** I built and maintain this site as a volunteer for the club. It was developed with substantial AI assistance (Claude Code). My role covered the product decisions, architecture, security rules, cost and GDPR trade-offs, CI/CD, and the review and testing of every change.

---

## Features

**Public site**
- Home page with a hero photo (fixed, or the winning photo of the monthly theme), club news, calendar, and galleries
- Member gallery with public or members-only profile visibility
- Static content pages (club presentation, contact, legal notice) editable from the admin panel

**Members' area**
- **Monthly themes** with photo submission and a voting period
- **Challenges, outings, workshops, exhibitions, and "OneShot" events**, with per-member photo limits
- Personal portfolio, comments and likes (with replies), and notifications for new photos

**Administration**
- Dashboard to manage members, events, content, and site configuration
- Storage maintenance: re-encoding of oversized photos and recalculation of denormalized counters

## Tech stack

| Area | Technologies |
|---|---|
| Front-end | Angular 22 (standalone components), TypeScript, RxJS, Angular Material, PrimeNG |
| Back-end (BaaS) | Firebase Authentication, Cloud Firestore, Cloud Storage, Firebase Hosting |
| Security | Firestore and Storage security rules (role-based: visitor / member / admin) |
| CI/CD | GitHub Actions: `develop` → DEV, `master` → PROD |
| Testing | Vitest |

## Design highlights

- **Cost-aware data access.** The site has no live listeners except on the portfolio. It refreshes local state after each write, caches photos, and keeps denormalized counters (`photoCount`, `nbInscrits`, …) to keep Firestore reads within the free quota.
- **Client-side image processing.** Photos are compressed and converted to WebP in the browser before upload, and downscaled from 4K to 2K if they are still too large. A size limit is enforced on uploads.
- **GDPR.** Member emails live in a separate `users_private` collection that only the owner and admins can read, while public profiles stay in `users`. Before uploading a photo that contains a GPS location in its EXIF data, the member is asked whether to keep or remove it.
- **No secrets in the repository.** Environment files are generated at build time from GitHub Secrets (`set-env.js`).
- **Refactoring.** Comment handling for 5 event types was consolidated into a single reusable `CommentaireService`, which is covered by unit tests.

See [CHANGELOG.md](CHANGELOG.md) for the detailed history of changes.

---

## Local development

```bash
npm install
npm start        # ng serve → http://localhost:4200/
npm test         # vitest run
npm run build    # production build in dist/
```

Environment files are required. See [Configure environment files](#2-configure-environment-files) below.

## Deploying to Firebase Hosting

> **License notice:** this project is proprietary software (see [LICENSE](LICENSE)).
> Reusing or deploying it requires prior written permission from the author.
> To request permission: pralong.yves@gmail.com

The instructions below are for reference only, for anyone who has obtained permission to deploy their own instance.

### Prerequisites

- [Node.js 20+](https://nodejs.org/) and npm
- [Firebase CLI](https://firebase.google.com/docs/cli): `npm install -g firebase-tools`
- A [Firebase account](https://console.firebase.google.com/)

### 1. Create a Firebase project

1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Enable the following services:
   - **Authentication** → Email/Password sign-in method
   - **Firestore Database** → start in production mode
   - **Storage** → start in production mode
   - **Hosting** → register a web app and note the SDK config values

> **Billing notice:** Firebase Storage requires the **Blaze (pay-as-you-go)** plan, and Firebase will prompt you to upgrade when you enable it. The free quota is generous and this app is designed to keep reads and storage low, so charges for a small club should remain negligible.

### 2. Configure environment files

Copy the example file and fill in your Firebase project values:

```bash
cp src/environments/environment.example.ts src/environments/environment.ts
cp src/environments/environment.example.ts src/environments/environment.prod.ts
```

Edit both files with the values from the Firebase console (**Project settings → Your apps → SDK setup and configuration**):

```typescript
export const environment = {
  production: false, // true in environment.prod.ts
  firebase: {
    apiKey: '...',
    authDomain: 'YOUR_PROJECT_ID.firebaseapp.com',
    projectId: 'YOUR_PROJECT_ID',
    storageBucket: 'YOUR_PROJECT_ID.firebasestorage.app',
    messagingSenderId: '...',
    appId: '...',
    measurementId: '...',
  },
};
```

### 3. Update Firebase project references

Edit `.firebaserc` with your own project ID:

```json
{
  "projects": {
    "default": "YOUR_PROJECT_ID"
  }
}
```

Edit `firebase.json` and set `hosting.site` to your Firebase Hosting site name:

```json
"hosting": {
  "site": "YOUR_HOSTING_SITE_NAME",
  ...
}
```

### 4. Deploy rules and build

```bash
firebase login
firebase deploy --only firestore,storage   # Firestore rules/indexes + Storage rules
npm install
npm run build
firebase deploy --only hosting
```

Your site will be live at `https://YOUR_HOSTING_SITE_NAME.web.app`.

### 5. Create the first admin user

Sign up through the app's login page, then manually set `role: "admin"` on your user document in the Firestore console (`users/{uid}`). Subsequent members can be invited from the admin panel.

---

## CI/CD pipeline (GitHub Actions)

Two GitHub Actions workflows build and deploy the site automatically on every push.

| Branch | Workflow | Target |
|---|---|---|
| `develop` | `deploy-dev.yml` | DEV Firebase project |
| `master` | `deploy-prod.yml` | PROD Firebase project |

### How it works

On push, the workflow:

1. installs the dependencies;
2. runs `node set-env.js` to generate the Angular environment files from GitHub Secrets, so no secrets are committed;
3. builds the app;
4. deploys to Firebase Hosting using a service account.

### Setting up the secrets

In your GitHub repository, go to **Settings → Secrets and variables → Actions** and add the following secrets:

| Secret | Description |
|---|---|
| `FIREBASE_API_KEY` | Firebase web API key |
| `FIREBASE_AUTH_DOMAIN` | e.g. `your-project.firebaseapp.com` |
| `FIREBASE_PROJECT_ID` | Firebase project ID |
| `FIREBASE_STORAGE_BUCKET` | e.g. `your-project.firebasestorage.app` |
| `FIREBASE_MESSAGING_SENDER_ID` | Sender ID from the Firebase console |
| `FIREBASE_APP_ID` | App ID from the Firebase console |
| `FIREBASE_MEASUREMENT_ID` | Analytics measurement ID (optional) |
| `FIREBASE_SERVICE_ACCOUNT_CLUBPHOTOPJ` | Service account JSON (see below) |

For the PROD workflow, duplicate the secrets above with a `_PROD` suffix and add `FIREBASE_SERVICE_ACCOUNT_PROD`.

### Generating a service account

1. Firebase Console → **Project settings → Service accounts**
2. Click **Generate new private key** and download the JSON file
3. Paste the entire JSON content as the `FIREBASE_SERVICE_ACCOUNT_*` secret value

---

© 2026 Yves Pralong. All rights reserved.
