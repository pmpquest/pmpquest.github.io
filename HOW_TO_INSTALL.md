# PMP Prep v31 — split-word fix + 🎮 Game Arcade

v31 keeps everything from v30 (shared link, 🔊 Listen, Sync from site, owner-only ☁️ GitHub backup, install/offline)
and adds:

## 1. Split words fixed automatically
PDFs (like the PMBOK Guide) sometimes store letters in separate pieces, so words showed up as
"wo rk" or "f inance". v31 rejoins them:
- **Already-uploaded material is fixed automatically** every time it loads — no need to re-upload.
  Your reading progress, studied ticks and notes are kept.
- New uploads are fixed as they're read.
- It only joins a piece when that piece rarely appears on its own in your material and the joined
  word appears elsewhere, so real phrases like "in to" are left alone.
- A rare split may remain if the full word never appears anywhere else in your files.

## 2. 🎮 Game Arcade (Home → 🎮 Game Arcade → ▶ Play)
| Game | How it works |
|---|---|
| ⚡ Lightning Round | 90 seconds, 3 lives, combo bonus. Uses your question bank; misses go to 🔁 Retry my missed. |
| 🃏 Term Match | Match 6 PMP terms to their meanings — fastest time wins. |
| 🧮 Formula Blitz | 60 seconds of earned value math: CPI, SPI, CV, SV, EAC, ETC, VAC — shows the formula after each answer. |
| ⚠️ Risk or Issue? | 10 quick calls: future risk or current issue — with what a PM should do next. |
Every game earns XP toward your level and keeps a personal best. Available on the shared link too.

---------------------------------------------------------------
## Update your site (5 minutes)
1. Unzip **PMP_Prep_v31_PhoneApp.zip**.
2. GitHub → **pmpquest.github.io** → **Code → Add file → Upload files**.
3. Drag in **index.html** and **sw.js** → **Commit changes**.
   (Leave icons, the note folder, questions.json and content.json as they are.)
4. Wait 1–3 minutes, open **https://pmpquest.github.io/** → tap **✨ Update** (or close and reopen).
5. Check: Home shows a **🎮 Game Arcade** card; your Study Hub reading shows whole words.
6. On your phone, open the app while online → **✨ Update**.

Haven't done the v28–v30 setup yet? Those steps are unchanged:
- Personal link (once per device): `https://pmpquest.github.io/?owner=God%20is%20love`
  — or in the installed app tap the **PMP EXAM SIMULATOR** title 5 times and type the words.
- Private repository **pmp-backup** + fine-grained token (Contents: Read and write, pmp-backup only).
- ☁️ card → ⚙️ Set up → Test connection → Save settings → ☁️ Save to GitHub / ☁️ Load from GitHub.
