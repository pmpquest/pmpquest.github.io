# PMP Prep v27 — install, update and sync

## What's new in v27
- **🔄 Sync from site (optional):** adds questions from `questions.json` and your own notes from the `notes` folder on your GitHub site to any device. It only adds what's missing — it never deletes or replaces anything.
- **✔ Manual uploads still work, unchanged.** A confirmation now appears on every upload screen:
  - Home → App, phone & sync card
  - ➕ Add Questions from My Agent (paste the agent's reply)
  - 📂 Restore / import questions (file or pasted text)
  - 💾 Back up / export bank window
  - Study Hub → My study material (⬆ Choose files, 📝 Paste notes)
- Everything from v26 is kept (phone mode, install, offline, updates).

## Files in this package
| File | Purpose |
|---|---|
| index.html | The app |
| sw.js | Offline + automatic updates (updated for v27) |
| manifest.webmanifest, icons/ | Home-screen install |
| content.json | Tells Sync which files to load (edit if you rename files) |
| .nojekyll | Needed for GitHub Pages |

## Updating your site from v26
1. GitHub → your repository → **Code** tab → **Add file → Upload files**.
2. Drag in **index.html, sw.js, content.json** (and the rest if you like) → **Commit changes**.
3. Open the app on each device while online → tap **✨ Update** if it appears. Your bank and progress are kept.

## Setting up Sync (optional)
1. **Your questions:** in the app, **💾 Back up / export bank → Save backup file…**. Rename the file to **questions.json** and upload it to the repository (top level, next to index.html).
2. **Your own notes:** on your PC, make a folder named **notes** and put `PMP_Priority_Study_Notes_Combined.docx` inside it. On GitHub: **Add file → Upload files** → drag the whole **notes** folder in → **Commit changes**. (GitHub keeps the folder.)
3. If your notes file has a different name, edit **content.json** on GitHub (pencil icon) and change the name in the `notes` list.
4. On any device: Home → **🔄 Sync from site** (also in Study Hub → My study material).

**Do not upload the PMBOK Guide or PMI course handouts** — the site is public. Keep uploading those on each device with ⬆ Choose files.

## Adding questions later
- **Without GitHub:** keep using ➕ Add Questions from My Agent or 📂 Restore / import on any device — works exactly as before.
- **To share with every device:** export your bank again, save it as questions.json, upload it to GitHub (replace), then tap 🔄 Sync on each device.

## Install (first time)
- iPhone: Safari → Share → **Add to Home Screen**
- Android: Chrome → **Install app**
- PC: Edge address bar → **Install**

Progress (completed days, scores) still moves between devices with **📋 Copy progress → 📋 Paste progress**.
