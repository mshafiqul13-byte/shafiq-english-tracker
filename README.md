# Shafiq's English Tracker (GitHub Pages PWA)

Monthly Teaching, Class Tracking & Lesson Plan Management app for **Md. Shafiqul Islam**, Assistant Teacher (English), **Ashta Mahamaya Pathsala High School**.

## How to Upload to GitHub Pages
1. Create a new public repository on GitHub (for example: `english-tracker`).
2. Upload **all files** from this folder directly into the root of the repository:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `icon-maskable-192.png`
   - `icon-maskable-512.png`
   - `apple-touch-icon.png`
   - `favicon.png`
   - `logo.png`
   - `README.md`
3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
4. Select **Branch: `main`**, folder **`/ (root)`**, and click **Save**.
5. Wait ~1 minute and open your live link: `https://<your-username>.github.io/<repo-name>/`

## How to Install on Android (With Your Own Logo in Recent Apps)
1. Open the GitHub Pages link in **Google Chrome** on your Android phone/tablet.
2. Tap the **Install App** button inside the top header (or Chrome menu **⋮ → Install app / Add to Home screen**).
3. Wait a few seconds for Chrome to build the **WebAPK** package.
4. Launch the app from your **Home Screen icon** (not from Chrome tab).
   - It will open fullscreen as a standalone app (`display: standalone`).
   - Your **custom emerald & gold logo** will appear in **Android Recent Apps** instead of the Chrome logo!

## Data Storage & Backup
- All schedules, statuses, notes, and settings are saved locally in your browser (`localStorage`).
- Uploaded lesson plans (PDF, images, TXT, or written text) are stored in **IndexedDB** so larger files work smoothly.
- Use **Backup** regularly to download a JSON backup file of your schedule and notes.
