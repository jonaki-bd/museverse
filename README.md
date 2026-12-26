# Museverse v15 — DeepSeek suggestions

Single-file website. Put `index.html` in repo root → GitHub Settings > Pages > main / root. Publish/deploy: main admin only. Fake test data only — no real password in this package.

## v15 changes
- Worker PBKDF2: 600,000 rounds run in a Web Worker (page stays responsive), main-thread fallback. Old 210,000-round blobs still unlock.
- Remember CryptoKey in IndexedDB: non-extractable derived key stored as {key,saved}; old plain-key records still read. Remember ON by default + warning; Forget device deletes it.
- Chip/onboarding: group chips + first-run "Start in 3 steps" panel on Home (dismiss stored).
- One status: header badge + Accounts header vaultChip, both exact "Vault locked/unlocked · Remember ON/OFF · Sync …" with aria-label "Vault status: …", updated together.
- Sync secret: token sent in POST body only, never in URL; Apps Script doGet refuses, doPost handles push/pull, blob string/object both accepted.
- 44px touch targets: buttons, chips, nav/tab, tool summaries, search, inputs, select boxes, checkboxes.
- Home duplicate removed: Home stats no longer copy Accounts stats (accounts + not-opened only).
- Tools long-press Lock: long-press Tools tab/topnav (600ms) locks Vault; visible "Lock Vault now" button in Tools too.
- Copy toast: "Email/Password copied ✓" toast + button change; clipboard-blocked toast fallback.
- Badge verify: grep vaultChip / "Vault status" / exact badge text in index.html (see report).

## Design / features
Charcoal/amber, tabs Home/Accounts/Tools/More, accounts-first, tools collapse, one "+ Add account",
Search, provider icon secondary, honest Not opened/Opened, long name full, serial icon badge, 360px mobile,
add/edit/clone/pin/delete-multiple/max 32, local backup, encrypted Vault (AES-256-GCM, salt/IV/ciphertext only),
Sheet sync encrypted blob only via private Apps Script (Execute as Me, Access Only myself, long TOKEN).

## Limits
Website cannot isolate same-service logins — use separate browser profiles.
Screenshots are PIL renders matching HTML, not device captures. Forgot master password = unrecoverable.
