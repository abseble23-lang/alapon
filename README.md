# আলাপন (Alapon) — private meetings

Personal meeting app (not part of TQII). Up to 6 people per meeting; only people who get the
**meeting number + password** can join.

- Video call, audio-only call, chat with files/photos, screen share, background blur/replace
- Host panel: create meetings (number + password generated), share invite, lock, end, remove people, mute
- Admin: add hosts who may create meetings

## Parts
- `android/` — Android app (Kotlin, Jetpack Compose, WebRTC phone-to-phone, ML Kit backgrounds)
- `backend/api.sql` — all server rules (Postgres schema `alapon`, separate from the TQII tables)
- `backend/functions/alapon/` — Supabase edge function `alapon` (API + TURN relay + uploads + download link)
- `tools/e2e.mjs` — automatic backend check run by CI

## Download
Latest APK (always the newest): https://zbyzvzutudyxhecuytzo.supabase.co/functions/v1/alapon?download

Every push to `main` builds a signed APK with GitHub Actions (`.github/workflows/alapon.yml`)
and publishes it as release `alapon-v1.0.N`. Build + backend reports are written to the `alapon-ci` branch.

## History
Moved here on 2026-12-20 from the `alapon` branch of `tqii-live-class` (commit history kept).

### Still to do after the move
- Add repo secrets `NEW_KEYSTORE_BASE64` and `NEW_KEYSTORE_PASSWORD` (the 2027 key). Alapon is signed with that key only; phones with an older build must reinstall once.
- The edge function now reads releases from this repo. GitHub only serves release downloads without login
  from a **public** repo, so either make this repo public or host the APK elsewhere, then redeploy the `alapon` function.
  Until the function is redeployed, the download link keeps serving the old releases from `tqii-live-class`.
