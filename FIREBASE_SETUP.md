# Enable live team sync

The app supports Firebase sign-in with Google or SMS phone OTP. Shared sync
does not turn on until Firebase Authentication and Firestore are configured.
The Firebase web config is
public app metadata; access to business data is protected by Firestore rules.
Never replace the Firestore rules with public read/write access.

## Create and configure Firebase

1. Sign in at [Firebase Console](https://console.firebase.google.com/) and
   create a project for ATP Parts. Start on the no-cost Spark plan. Choose a
   Firestore location close to your team (for example, India) when asked; this
   cannot be changed later.
2. In **Project settings → General**, add a **Web app**. Put its Firebase
   config object in `firebase-config.js`. The web config is public app
   metadata, not a private server credential.
3. In **Authentication → Sign-in method**, enable **Phone** for SMS OTP. Enable
   **Google** too only if you want to keep Google as an alternate sign-in.
4. In **Authentication → Settings → Authorized domains**, add the exact host
   used by the app (for GitHub Pages this is usually
   `gurrampavansairoyal143.github.io`; include a custom domain too if used).
5. Create the **Cloud Firestore** database. Open **Firestore → Rules** and
   publish the contents of `firestore.rules`. Replace `+910000000000` with
   each approved team phone number in full international format (for example,
   `+919876543210`), keeping every number as a separate quoted list item. If
   Google sign-in is enabled, replace `owner@example.com` and add approved
   Google account emails too. Only listed numbers/emails can read or change
   records.
6. Publish the app and these files together. Each team member opens the same
   deployed URL, enters their phone with `+` and country code, completes the
   reCAPTCHA, then enters the SMS code. Their number must be in the rules
   allowlist.

## Move existing device data

After signing in on the device that has the current local records, open
**Import / export → Sync and sharing** and select **Copy them to the shared
data**. Check totals and key stock figures before teammates begin updating.
This operation copies records; it does not delete the original local copy.

Adding or removing a teammate requires publishing the updated
`firestore.rules`. Removing their phone/email blocks future access; it does not
erase records they may already have viewed or exported.
