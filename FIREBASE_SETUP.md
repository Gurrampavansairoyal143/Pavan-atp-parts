# Enable live team sync

The app's Google/Firebase connection is ready, but shared sync does not turn on
until a Firebase project is created and configured. The Firebase web config is
public app metadata; access to business data is protected by Firestore rules.
Never replace the Firestore rules with public read/write access.

## Create and configure Firebase

1. Sign in at [Firebase Console](https://console.firebase.google.com/) and
   create a project for ATP Parts. Start on the no-cost Spark plan. Choose a
   Firestore location close to your team (for example, India) when asked; this
   cannot be changed later.
2. In **Project settings → General**, add a **Web app**. Copy its Firebase
   config object into `firebase-config.js`, replacing `null` with
   `window.ATP_FIREBASE_CONFIG = { ... };`. The web config is not a private
   server credential.
3. In **Authentication → Sign-in method**, enable **Google** and choose the
   support email.
4. In **Authentication → Settings → Authorized domains**, add the exact host
   used by the app (for GitHub Pages this is usually
   `gurrampavansairoyal143.github.io`; include a custom domain too if used).
5. Create the **Cloud Firestore** database. Open **Firestore → Rules** and
   publish the contents of `firestore.rules`. Replace
   `owner@example.com` with the owner's Google account email, and add each
   teammate's Google account email to the allowlist. Use exact account emails.
   Only allowlisted, Google-verified accounts can read or change records.
6. Publish the app and these files together. Each team member opens the same
   deployed URL and signs in with an allowlisted Google account.

## Move existing device data

After signing in on the device that has the current local records, open
**Import / export → Sync and sharing** and select **Copy them to the shared
data**. Check totals and key stock figures before teammates begin updating.
This operation copies records; it does not delete the original local copy.

Adding or removing a teammate requires publishing the updated
`firestore.rules`. Removing their email blocks future access; it does not erase
records they may already have viewed or exported.
