# PMP Prep v26 — put it on your phone

## What's in this folder
| File | Purpose |
|---|---|
| index.html | The full app (simulator + Study Hub), unchanged features + phone mode |
| manifest.webmanifest | App name, colours and icons used when installing |
| sw.js | Lets the app open offline and update itself |
| icons/ | Home-screen and browser icons |
| .nojekyll | Needed for GitHub Pages (leave it in) |

Upload **all** of these together — the app only installs when they sit side by side at an **https** address.

## Step 1 — Publish it (GitHub Pages, free, ~10 minutes)
1. Create a free account at github.com (use a personal email).
2. Click **+ → New repository** → name it `pmp-prep` → **Public** → **Create repository**.
3. Click **uploading an existing file** → drag in everything from this folder (index.html, manifest.webmanifest, sw.js, .nojekyll and the **icons** folder) → **Commit changes**.
4. Go to **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** / **(root)** → **Save**.
5. After 1–2 minutes your link appears: `https://YOUR-NAME.github.io/pmp-prep/`

Tip: a public repository means anyone with the link can open the app. It contains only the app and starter questions — your bank, progress and uploaded study material stay on your own devices.

## Step 2 — Install on your phone
**iPhone:** open the link in **Safari** → tap **Share** ⬆︎ → **Add to Home Screen** → **Add**.
**Android:** open the link in **Chrome** → tap **Install** on the banner (or menu **⋮ → Install app**).
**PC (optional):** in Edge, click the **App available / Install** icon in the address bar.

Open **PMP Prep** from your home screen — it runs full screen and works offline.

## Step 3 — Move your data from your PC
Your PC and phone each keep their own copy. To copy everything over:
1. On the PC: **💾 Back up / export bank** → **📋 Copy backup**. Send it to yourself (e.g., email or OneNote) and on the phone **📂 Restore / import** → paste → **Add to bank**.
2. On the PC: Study Hub → **💾 Back up progress** → **📋 Copy progress**. On the phone: Study Hub → **📋 Paste progress** → **Restore**.
3. Re-upload your study material (Priority notes, PMBOK, ECO) on the phone if you want to read there.

Do this again whenever you switch devices so the latest progress travels with you.

## Updating to a new version later
Upload the new files to the same repository (replace the old ones). The app shows **"✨ A new version is ready → Update"** the next time you open it. Your bank and progress are kept.

## Phone mode
Phones automatically use **Phone mode** (3D and animated effects off for smoother scrolling and battery). Toggle it on the home screen under **📱 App & phone**.

## Notes
- Opening index.html directly from Downloads or a SharePoint preview still works, but **can't be installed** — use the https link.
- If you use a work phone, check your company allows personal web apps.
- "Open my agent" opens Microsoft 365 Copilot; copy/paste between the two apps works on phones.
