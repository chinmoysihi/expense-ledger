# Expense Ledger (installable web app)

Files: index.html (the app), manifest.webmanifest (app name, colours, icons),
sw.js (offline support), and the icon PNGs. Keep them together in one folder.

## Put it online (GitHub Pages, free)
1. github.com → New repository → name it `expense-ledger` → Public → Create.
2. "uploading an existing file" → drag in ALL files from this folder → Commit changes.
3. Settings → Pages → Source: "Deploy from a branch" → Branch: main, folder: / (root) → Save.
4. After 1–2 minutes your app is at: https://<your-username>.github.io/expense-ledger/

## Install on your phone
- Android (Chrome): open the link → ⋮ menu → "Install app" (or "Add to Home screen").
- iPhone (Safari): open the link → Share → "Add to Home Screen".

## Your data
Saved only on the device where you add it. Use "Download backup" regularly and keep
the file in Google Drive; "Restore backup" loads it on a new or reset phone.

## Updating the app later
Upload the changed files to the same repository, and change VERSION in sw.js
(e.g. ledger-v1 → ledger-v2) so installed copies pick up the update.
