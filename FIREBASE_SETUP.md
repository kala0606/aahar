# Aahar Firebase Setup

This keeps Aahar on Firebase's no-cost Spark plan. Do not upgrade the project to Blaze unless you later decide you want paid Google Cloud services.

## Current Project

- Project display name: `Aahar`
- Project ID: `aahar-family-18391`
- Web app ID: `1:584805116547:web:2ac0d2403751f9546e89b6`
- Shared Firestore document: `/families/aahar-family/app/state`

## Authentication

Google sign-in is enabled in the Firebase Console on Spark:

- Provider: `Google`
- Status: `Enabled`
- Public-facing name: `Aahar`
- Support email: `agarwal.ujjwal@gmail.com`

After the site is published, add the GitHub Pages domain under Authentication > Settings > Authorized domains.

## Firestore Rules

Deploy from this folder:

```bash
npx -y firebase-tools@latest deploy --only firestore:rules --project aahar-family-18391
```

Allowed family emails live in `firestore.rules`.

## Firebase Config

The Firebase web config has already been pasted into `FIREBASE_CONFIG` in `index.html`.
The config is okay to publish. It identifies the project; the Firestore Rules protect the data.

## Publish With GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo, open Settings > Pages.
3. Publish from the branch containing `index.html`.
4. Add the GitHub Pages domain to Firebase Authentication authorized domains.

## No-Money Checklist

- Stay on Spark plan.
- Do not add a billing account.
- Do not enable Phone Auth because SMS can cost money.
- Do not use Cloud Functions, Cloud Storage, Firebase App Hosting, or paid Google Cloud APIs for this app.
- Use GitHub Pages for hosting.

Firestore free limits are far beyond this family planner, but staying on Spark is the important guardrail: no payment method means Firebase cannot silently charge you for overage.
