# SteadyPulse 60 — Phone-Ready PWA with Google Drive Sync

A standalone, offline-capable Progressive Web App (PWA) for your 4-day, 60-minute blood-pressure-safe adaptive workout plan (Endurance, Agility & Mobility · RPE ≤ 7).

## Files Included
- `index.html` — Complete standalone app (built-in Light/Dark theme, 222 BP-safe exercise variations, smart randomizer, 6-week progression, live guided timer, step-by-step form guides + movement diagrams, per-exercise weight & reps progress charts, BP log, and Google Drive sync).
- `manifest.webmanifest` — Enables **"Add to Home Screen"** full-screen app mode on iPhone & Android.
- `sw.js` — Service Worker for offline caching (works at the gym even without cell signal).
- `icon.svg`, `icon-192.png`, `icon-512.png` — Home screen icons.

---

## Step 1: Host It Free Over HTTPS (1 Minute)

Mobile browsers require an HTTPS URL for Home Screen installation, persistent storage, and Google Drive sign-in. Two free options:

### Option A — Netlify Drop (Fastest, No Git Required)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop the entire `steadypulse60` folder onto the page.
3. You immediately get a permanent HTTPS link like `https://your-site-name.netlify.app`.

### Option B — GitHub Pages (Free Forever)
1. Create a new GitHub repository (e.g., `steadypulse60`).
2. Upload all files inside `steadypulse60/` to the repository root.
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `root`)**.
4. Your app will be live at `https://<your-username>.github.io/steadypulse60/`.

---

## Step 2: Install on Your Phone

- **iPhone (Safari):** Open your hosted HTTPS URL in Safari → tap the **Share** button → **Add to Home Screen** → **Add**.
- **Android (Chrome):** Open your hosted HTTPS URL in Chrome → tap **⋮ (Menu)** → **Add to Home screen / Install app**.

---

## Step 3: Enable Automatic Google Drive Sync (3 Minutes, One-Time Setup)

The app uses Google's least-privilege `drive.file` scope — it can **only** read and write its own `steadypulse60-data.json` file in your Google Drive (it cannot see any of your other Drive files).

1. Open [console.cloud.google.com](https://console.cloud.google.com/) and create a new project (e.g., `SteadyPulse 60`).
2. Go to **APIs & Services → Library**, search for **Google Drive API**, and click **Enable**.
3. Go to **APIs & Services → OAuth consent screen**:
   - Choose **External** → click **Create**.
   - Fill in App name (`SteadyPulse 60`) and your Gmail address.
   - Under **Scopes**, click **Add or Remove Scopes** and add `https://www.googleapis.com/auth/drive.file`.
   - Under **Test users**, click **Add Users** and add your Gmail address (no app verification review is needed for personal use!).
4. Go to **APIs & Services → Credentials → Create Credentials → OAuth client ID**:
   - Application type: **Web application**.
   - Under **Authorized JavaScript origins**, click **Add URI** and paste your hosted app's origin (e.g., `https://your-site-name.netlify.app` or `https://your-username.github.io` — **no trailing slash or path**).
   - *(Tip: The app's **Google Drive Sync** card displays your exact origin with a **Copy** button!)*
   - Click **Create** and copy the generated **Client ID** (ends in `.apps.googleusercontent.com`).
5. Open your hosted SteadyPulse 60 app → tap **Drive Sync** (or go to **Progress & BP → Google Drive Cloud Sync**):
   - Paste your Client ID and tap **Save Client ID**.
   - Tap **Sign in & Sync with Google Drive**.
   - *(Optional)* You can also paste your Client ID into `const PRESET_GOOGLE_CLIENT_ID = '...'` near the top of `index.html` so every device has it pre-filled automatically.

### How Sync Works Across Devices
- **Local-first & Offline-safe:** Every log is saved instantly to your device first. If you're offline at the gym, it queues safely and syncs once you're back online.
- **Smart Two-Way Merge:** Logs recorded on your phone and computer merge cleanly by unique ID (so nothing is overwritten), and deleted entries stay deleted across devices.
- **Backup file location:** Stored as a clean readable JSON file named `steadypulse60-data.json` right in your Google Drive.
