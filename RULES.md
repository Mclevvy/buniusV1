# Realtime Database rules — path assumptions

Deploy: `firebase deploy --only database --project <PROJECT_ID>` (project matching `VITE_FIREBASE_DATABASE_URL`; for multi-DB/named instances use `firebase target:apply database default <instance>` first). Validate locally with `firebase database:rules:validate database.rules.json` or test in the console Rules Playground before deploying.

- Root: deny all reads/writes; only the paths below are granted, everything else is denied.
- `deviceTokens/{uid}/{token}` — read/write only when `auth.uid === uid` (`src/lib/pushNotifications.ts`). No FCM sender exists in this repo; any future sender must use Admin SDK/Cloud Function, which bypasses rules.
- `fermentation/currentBatch/**`, `fermentation/history/**`, `sensorArchive/**` — read/write for any signed-in operator (`Dashboard.tsx`, `FermentationTracker.tsx`, `ReportsAnalytics.tsx`, `PredictiveInsights.tsx`, `seedDemoBatch.mjs` signs in with email/password).
- `sensors/**` (`current`, `sugar/current`, `history/*`, `sugar/history/*`) — read by signed-in app; write requires `auth != null`. ASSUMPTION: the ESP32/sensor firmware writes for `sensors/current` and `sensors/history/*`; if it writes anonymously, it must authenticate as a Firebase user (or write via a trusted Admin/legacy database secret); otherwise its writes will be denied after deploy.
- `deviceControl/**` — client writes `deviceControl/sugarMonitor` and the device reads it; signed-in only.
- `deviceStatus/**` — app reads `deviceStatus/sugarMonitor`; firmware writes it and must authenticate.
- `system/bottle_filler/live/**`, `reports/bottling/**` — read by `BottleFillingPage.tsx`; signed-in write allowed for the filler writer to keep working (it must authenticate).
- `notifications/**` — any signed-in operator can list/create/dismiss notifications (`NotificationCenter.tsx`, `Dashboard.tsx`, `DeviceControl.tsx`). Rule cannot scope per-user because notifications are global; any app user can delete them (accepted for an operator-only app).
- Note: PIN lock remains localStorage-only (out of scope, unchanged); RTDB security relies on the Firebase Auth session, not the PIN.
