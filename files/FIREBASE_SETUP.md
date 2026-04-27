# FIREBASE_SETUP.md
# Making Your Admin Changes Permanent for Everyone

## Why This Is Needed

Your website is hosted on GitHub Pages, which only serves static files.
It has no database. When you save something in the admin panel, it goes into
YOUR browser's localStorage — invisible to everyone else.

Firebase Firestore is a free cloud database from Google that solves this.
Once set up, every change you make in the admin panel is saved to the cloud
and immediately visible to ALL visitors of your website.

---

## Step-by-Step Setup (Free, ~10 minutes)

### Step 1 — Create a Firebase Project

1. Go to https://console.firebase.google.com
2. Click **"Add project"**
3. Name it `ecosocial-website` (or anything you like)
4. Disable Google Analytics (not needed) → click **"Create project"**

---

### Step 2 — Create a Firestore Database

1. In your Firebase project, click **"Firestore Database"** in the left sidebar
2. Click **"Create database"**
3. Choose **"Start in test mode"** (we'll secure it later)
4. Choose the closest region (e.g. `asia-south1` for Bangladesh) → **"Enable"**

---

### Step 3 — Get Your Web App Config

1. In Firebase, click the **gear icon** → **"Project settings"**
2. Scroll down to **"Your apps"** → click **"</> Web"**
3. Register the app (name it anything) — do NOT tick Firebase Hosting
4. You'll see a config object like this:

```js
const firebaseConfig = {
  apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXX",
  authDomain: "ecosocial-website.firebaseapp.com",
  projectId: "ecosocial-website",
  storageBucket: "ecosocial-website.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef1234567890"
};
```

---

### Step 4 — Add Config to Your Site

Open `data.js` and find this section near the top:

```js
const FIREBASE_CONFIG = {
  // PASTE YOUR FIREBASE CONFIG HERE — example:
  // apiKey: "AIzaSy...",
  ...
};
```

Replace it with your actual config values:

```js
const FIREBASE_CONFIG = {
  apiKey: "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXX",
  authDomain: "ecosocial-website.firebaseapp.com",
  projectId: "ecosocial-website",
  storageBucket: "ecosocial-website.appspot.com",
  messagingSenderId: "123456789012",
  appId: "1:123456789012:web:abcdef1234567890"
};
```

---

### Step 5 — Secure Firestore (Important!)

After setup, go to **Firestore → Rules** and replace the rules with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Anyone can READ (public website)
    match /site/{document} {
      allow read: if true;
      // Only allow writes from your own domain
      allow write: if request.auth != null ||
                      request.origin == "https://YOUR-GITHUB-USERNAME.github.io";
    }
  }
}
```

For simplicity during testing, you can leave test mode (read/write open) for
30 days, then add security rules before going production.

---

### Step 6 — Commit and Push

1. Save `data.js` with your Firebase config
2. `git add data.js`
3. `git commit -m "Add Firebase integration"`
4. `git push`

That's it! Open your admin panel — the dashboard will show
**"✅ Firebase connected"** and all your changes will be permanent.

---

## How It Works After Setup

- **Admin saves something** → data writes to Firebase cloud database
- **Any visitor opens the site** → `data.js` loads Firebase config, fetches
  data from the cloud, and renders the page with the latest content
- **Fast loading**: data is also cached in localStorage so pages load
  instantly even before Firebase responds

---

## Free Tier Limits (More Than Enough)

Firebase Firestore free tier includes:
- 1 GB storage
- 50,000 reads/day
- 20,000 writes/day
- 0 cost for a small NGO website

---

## Troubleshooting

**"Firebase not configured" still showing after setup?**
→ Make sure you removed the comment slashes from the config keys in `data.js`

**Changes not appearing on the live site?**
→ Clear your browser cache (Ctrl+Shift+R) and check the admin dashboard
  shows "✅ Firebase connected"

**Firestore permission denied error in console?**
→ Check your Firestore security rules — ensure read is allowed for everyone

---

## Need Help?

Contact: eco.sd.alliance@gmail.com
