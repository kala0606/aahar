# Aahar

Aahar is a vegetarian family meal planner for deciding breakfast, lunch, evening snack, and dinner without the nightly blank-stare session.

It is a static HTML app with Firebase Auth + Firestore sync:

- pick meals quickly or plan tomorrow
- generate a rough ingredients list
- keep recipe links for YouTube, Instagram, and other pages
- sync family recipes/history through Firebase

## Local Preview

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765/index.html`.

## Firebase

Firebase is configured for project `aahar-family-18391` on the Spark plan. Firestore access is restricted by `firestore.rules`; add family Gmail IDs there and redeploy rules when needed.

