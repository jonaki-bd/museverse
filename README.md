# Museverse v16 — simple
Single-file website. Put index.html in repo root, GitHub Settings > Pages > main/root.
Publish/deploy: main admin only. Fake test data only in this package — no real password.

## How it works
- ONE super-admin password locks the whole app. No separate vault page/tab.
- Profile cards show email + masked password with Show (15s) / Copy email / Copy password, right on the card.
- Everything (profiles, email/password, tools) is encrypted together: PBKDF2-SHA256 600,000 rounds (Web Worker) + AES-256-GCM. Only salt/IV/ciphertext is stored. Old 210,000-round blobs still unlock; new saves use 600,000.
- Spreadsheet sync: only the encrypted blob goes to your Google Sheet via private Apps Script (apps-script.gs: Execute as Me, Access Only myself, change TOKEN to a long random value, paste URL+token in More). Token travels in POST body only. Auto-import on open, conflict-safe (nothing overwritten silently).
- Remember this device (simple checkbox, ON by default): non-extractable CryptoKey in IndexedDB auto-unlocks this browser profile. Warning shown; Forget this device removes it.
- Removed: vault chip, onboarding panel, status badge. Tabs Home/Accounts/Tools/More, charcoal/amber, 360px mobile, 44px targets, Search, one "+ Add account", tools collapse, add/edit/clone (login never copied)/pin/delete-multiple/max 32, encrypted backup export/import, copy toast, auto-lock 10 min.

## Limits
- Cookie limit: a website cannot keep separate cookies/logins for the same service. Two Muse accounts here share the same browser login — use a separate browser profile per login needed at the same time.
- Forgot super-admin password = encrypted data cannot be recovered. The spreadsheet cannot help.
- Screenshots are PIL renders matching the HTML, not device captures.
