# Museverse v14 — production final

Single-file website. Put `index.html` in repo root → GitHub Settings > Pages > main / root. Publish/deploy: main admin only.

## Design
Charcoal/amber, no teal. Tabs Home / Accounts / Tools / More (mobile bottom, desktop top bar).
Accounts collapse tools, one "+ Add account" in header, Search on Accounts, provider icon secondary,
honest "Not opened / Opened" chip (Ready), long name full, serial only icon badge, true 360px mobile.

## Real features (localStorage)
Add/edit/clone (login never copied)/pin/delete-multiple/max 32, search + All/Work/Personal/Labour,
open official service, collapsed tools (planner/prompts/broadcast/title/focus), local backup export/import.

## Vault
More → Vault. Setup/lock/wrong/unlock/forgot/sync/import states.
PBKDF2-SHA256 600,000 (old 210,000-round blobs still unlock; new saves 600,000) + AES-256-GCM in browser; only salt/IV/ciphertext saved;
master password never sent/stored; Remember ON on this device by default + warning; Forget device turns it off; Forget device;
auto-lock countdown; Show 15s; Copy status; badge Locked/Unlocked · Remember · Sync.
Forgot master = unrecoverable. Account cards show encrypted email/password with Copy/Show only while Vault is unlocked; locked cards show no secret. Add/edit account saves email/password only into the encrypted Vault.

## Sheet sync (private Apps Script)
Encrypted blob only. Create a Sheet, Extensions > Apps Script, paste `apps-script.gs`,
set a long TOKEN, Deploy > Web app > Execute as: Me, Access: Only myself.
Paste the /exec URL + token in Vault sync. Treat URL+token as secret.
Empty URL = sync not set up; paste the private Apps Script URL + token to enable sync.

## Limits
Website cannot isolate same-service logins — use separate browser profiles.
Screenshots are PIL renders matching HTML (headless Chromium blocked in VM), not device captures.
