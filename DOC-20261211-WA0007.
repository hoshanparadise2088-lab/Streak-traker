# Streak Tracker v2

## Included
- Google sign-in with Firebase Authentication.
- Private Firestore document per user (`users/{uid}`).
- Automatic cloud save after habit changes.
- First-login merge of local habits with cloud habits.
- JSON export and import.
- Existing habit, check-in, streak and monthly calendar functionality.

## Deploy
1. Extract this ZIP.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the root of your existing GitHub repository, replacing the old files.
3. In Firebase Console → Firestore Database → Rules, publish the contents of `firestore.rules`.
4. Confirm Google sign-in is enabled and your GitHub Pages domain is authorized.
5. Wait for GitHub Pages to redeploy and test Google sign-in.

## Notes
- Friend requests and mutual sharing are not included in this version; they are the next development stage.
- Keep Firestore in production mode. Never use open/test rules.
- Cloud sync requires internet. Local data remains on the device when signed out.
- Firebase web config is client-side configuration; Firestore security rules protect user data. Never expose service-account private keys.
- Keep JSON backups as an additional recovery option.
