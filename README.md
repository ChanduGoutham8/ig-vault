# ⚡ IG Vault — Complete Setup Guide

Organize your saved Instagram reels into personal collections with ratings, badges, notes, and real embed previews.

---

## 📦 What's in This Package

```
ig-vault-complete/
├── index.html       ← Main PWA app (your vault)
├── manifest.json    ← Makes it installable as an app
├── sw.js            ← Makes it work offline
└── extension/       ← Chrome extension for one-click saving
    ├── manifest.json
    ├── popup.html
    ├── popup.js
    └── content.js
```

---

## 🚀 PART 1 — Deploy PWA to GitHub Pages

### Step 1 — Create a GitHub account
Go to **github.com** and sign up (it's free).

### Step 2 — Create a new repository
1. Click the **+** button (top right) → **New repository**
2. Name it: `ig-vault`
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the 3 PWA files
1. In your new repo, click **Add file** → **Upload files**
2. Upload these 3 files: `index.html`, `manifest.json`, `sw.js`
3. Click **Commit changes**

> ⚠️ **Important**: You also need icon files. For now, the app works without them but Chrome may show a generic icon. You can add any 192×192 and 512×512 PNG images named `icon-192.png` and `icon-512.png` later.

### Step 4 — Enable GitHub Pages
1. Go to your repo → click the **Settings** tab (top)
2. In the left sidebar, click **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Branch: `main` | Folder: `/ (root)`
5. Click **Save**

### Step 5 — Your app is live!
After about 1 minute, it will be at:
```
https://YOUR-USERNAME.github.io/ig-vault/
```

---

## 📱 PART 2 — Install as PWA on OnePlus Pad

### Step 1 — Open in Chrome
Open the URL above in **Chrome** on your OnePlus Pad.

### Step 2 — Install it
- Tap the **3-dot menu** (top right in Chrome)
- Tap **"Add to Home Screen"** or **"Install app"**
- Tap **Install**

✅ It now appears on your home screen like a real app!

### Step 3 — Enable Share from Instagram
When you're watching a reel in the Instagram app:
1. Tap the **Share** button (paper plane icon)
2. Tap **More** (the three dots or "More" option)
3. Find **IG Vault** in the list → tap it
4. The app opens with the reel URL pre-filled
5. Select your collection and save!

> **Note**: IG Vault appears in Android's share sheet automatically because of the `share_target` in the manifest. This works once the app is installed via Chrome.

---

## ☁️ PART 3 — Google Drive Backup (Free)

### Step 1 — Get a Google API Key (one-time setup)
1. Go to **console.cloud.google.com**
2. Click **Select a project** → **New Project** → name it "ig-vault" → **Create**
3. In the search bar, type **"Drive API"** → Click **Google Drive API** → Click **Enable**
4. Go to **Credentials** (left sidebar) → **Create Credentials** → **API Key**
5. Copy the key that appears

### Step 2 — Connect Drive in IG Vault
1. Open IG Vault
2. Click the **phone icon** (top right toolbar) → Drive modal opens
3. Paste your API Key
4. (Optional) Add a folder ID if you want backups in a specific folder
5. Click **Save Config** → then **Test Connection**

### Step 3 — Backup & Restore
- Click **Backup to Drive** → saves `ig-vault-backup.json` to your Drive
- Click **Restore from Drive** → restores from that file
- The sidebar shows when you last backed up

---

## 🔌 PART 4 — Chrome Extension (PC/Tablet Chrome)

### Step 1 — Load the extension
1. Open Chrome on your PC or tablet
2. Go to `chrome://extensions` in the address bar
3. Toggle **Developer mode** ON (top right)
4. Click **Load unpacked**
5. Select the `extension` folder from this package

### Step 2 — Set up the extension
1. Click the IG Vault extension icon (puzzle piece → pin IG Vault Saver)
2. First time: Enter your IG Vault URL (e.g. `https://username.github.io/ig-vault/`)
3. Click **Save**

### Step 3 — Sync collections
1. Open your IG Vault website in a Chrome tab
2. The extension will automatically sync your collections from it

### Step 4 — Save reels
1. Go to any public Instagram reel in Chrome
2. Click the IG Vault extension icon
3. Your collections appear → select one → click **Save to IG Vault**

> The reel gets saved to extension storage and synced back to IG Vault next time you open it.

---

## ✨ Features

| Feature | Details |
|---|---|
| **Instagram Embed Previews** | Full embed like Notion (public reels only) |
| **Collections** | Unlimited, with emoji icons |
| **Ratings** | 1–10 star rating per reel |
| **Priority Badges** | Custom emoji badges (🔥 Hot, ⭐ Fav, etc.) |
| **Personal Notes** | Add your thoughts to each reel |
| **Sort** | Date Added / A–Z / Top Rated / My Priority |
| **Search** | Search across all reels and collections |
| **Move** | Move reels between collections |
| **Inline Edit** | Click any title to rename it |
| **Export/Import** | JSON backup — never lose your data |
| **Google Drive** | One-tap cloud backup (free, 15GB) |
| **PWA Install** | Works as a home screen app on Android |
| **Share Target** | Share reels directly from Instagram app |
| **Chrome Extension** | One-click save from Instagram in Chrome |
| **Offline** | App loads even without internet |

---

## 💾 Data Storage

| Where | What |
|---|---|
| **Browser localStorage** | Primary storage — instant, works offline |
| **Google Drive** | Cloud backup — tap to backup/restore |
| **JSON Export** | Manual backup file — download anytime |
| **Extension Storage** | Chrome extension keeps a local copy |

---

## ❓ Common Questions

**Q: Why isn't the embed preview showing?**
The reel must be from a **public** account. Private accounts can't be embedded — that's Instagram's restriction (same for Notion).

**Q: The share sheet doesn't show IG Vault?**
Make sure you installed it via Chrome's "Add to Home Screen", not just bookmarked it. PWA share target only works when the app is properly installed.

**Q: Can I use this on my phone too?**
Yes! Open the GitHub Pages URL on your phone's Chrome and install it the same way.

**Q: Is my data private?**
Yes. Everything stays in your browser. Google Drive backup only uploads when you tap the backup button.
