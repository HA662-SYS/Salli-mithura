# Salli Mithura (සල්ලි මිතුරා) — Bilingual Offline PWA

A mobile-first personal budget planner for Sri Lankan spending in LKR. The interface supports Sinhala and English, light/dark themes, and local offline storage.

## Install on Android using your phone
1. Extract the ZIP.
2. Upload **all files** to the root of a GitHub repository. Keep `index.html`, `app.js`, `widget.html`, `sw.js`, `manifest.webmanifest`, and `icon.svg` together.
3. In GitHub, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Open the published HTTPS URL in Chrome on Android.
5. Chrome menu (⋮) → **Add to Home screen** / **Install app**.
6. Open the app and allow notifications when you choose to enable reminders. Use the Home screen quick view link to open the compact dashboard page.

The service worker caches the app shell and quick-view page after the first online load. Core budgeting, transactions, goals, reports and local backups work offline. Google Fonts are optional and fall back to system fonts.

## Added features (5–12)
- **SMS transaction parser:** paste a bank/provider message; tries to identify amount, merchant, credit/debit direction and date; shows an editable review before saving; prevents re-importing the same message text.
- **Bills and reminders:** one-time, weekly and monthly due dates; reminder lead time; paid/overdue/due-soon status; bill payments are written to transaction history.
- **Smart budget alerts:** configurable bucket usage thresholds (defaults 50%, 75%, 90%) and a daily spending limit; optional browser notifications while the app is open.
- **Saving Garden:** five tree-growth stages, contribution progress, milestone badges and estimated monthly saving needed to meet a goal date.
- **Advanced reports:** year selector, income/expense/savings comparison, annual totals, net cash flow, category breakdown, full-history CSV export and printable PDF.
- **Loans, leasing and seettu:** repayment/contribution progress, due dates, reminders, optional annual interest rate estimate and optional seettu payout date. Interest values are estimates, not lender statements or an amortisation schedule.
- **Home screen quick view:** a compact `widget.html` page and PWA app shortcut for quick access to safe-to-spend, monthly spending and savings.
- **Voice entry:** uses browser speech recognition where available; English and Sinhala locale choices are provided. Speech is inserted into the quick-entry field for the user to review before saving.

## Important platform limitations
- The SMS parser is **manual paste + review**. A normal PWA cannot silently read the Android SMS inbox. Automatic inbox reading requires a native Android app, sensitive SMS permissions and compliance with Google Play policies.
- Browser notifications are checked while the app is open/active. Reliable notifications while the app is completely closed require native Android scheduling or a push-notification backend.
- `widget.html` is a home-screen shortcut / quick-view page, **not a true Android home-screen widget**. A real resizable Android widget requires a native Android companion app.
- Voice input depends on browser support, microphone permission and the device's speech-recognition language support. It may require an internet connection and may not work offline.
- The optional loan interest amount is a simple monthly estimate. It does not replace the lender's official repayment schedule, fees or reducing-balance calculations.
- Month-end rollover preference is stored, but automatic transfer of unused budget between months is not yet implemented.
- Cloud sync, biometric unlock and strong PIN-gated encryption are not implemented. The existing PIN preference is not an app security boundary. Financial data remains in this browser's local storage; export JSON backups regularly.

## Storage and compatibility
App data is saved in browser `localStorage` under `salli-mithura-v1`. This update migrates the existing saved state in place, keeps the same storage key and upgrades the service-worker cache to `salli-mithura-v4`. Clearing Chrome site data can erase local records.

## Checks performed
- JavaScript syntax checks (`node --check`) for the app and service worker.
- HTML/manifest/SVG parsing, duplicate-ID scan, required DOM selector scan and local-asset checks.
- Corrected month-aware transaction edits, income entries, loan payment logging, weekly payment dates, no-spend checks and notification retry bookkeeping.
- A full Android Chrome/device acceptance test could not be completed in this environment. Test the published PWA on your phone before relying on it for real financial records.
