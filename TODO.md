# Native Espresso — Engineering Roadmap & Task Tracker

This file serves as the single source of truth for ongoing development, completed work, and upcoming milestones across the Native Espresso web portal and cloud architecture.

---

## 🟢 1. Completed Work

* [x] **Cadence Landing Page, Hub Card & Tester Queue (2026-12-27)**:
  * Published `cadence/index.html` (`f9f977f`) plus the hub `product-card-3d` row, footer links and `APP_CONFIG["cadence"]`, so the Play listing's Website field no longer resolves to a 404. Declared `androidStatus: TestingQueue` — the only status that keeps the tester-enrollment form rendering while claiming no live track, no version and no Play link.
  * Screen art ships as wireframes stamped **AWAITING DEVICE CAPTURE**, and the copy stays IP-cloaked: no engine names, no per-tier pack sizes. The hub line says "on the phone itself" rather than "offline", because pack downloads and ads do need a connection.
  * Corrected against the shipping app before the store listing goes live: Cadence has **three** accuracy tiers — **Fast, Balanced, Studio** — not the four *Fair / Better / High / Superior* names carried over from Trans-Title. Fixed the landing-page meta description, workflow step 02, the tier grid (now a new `.cols-3`), the hub card, and `assets/media/cadence/02-new-project.svg` (three tiles with the app's own detail lines, Fast selected as the app defaults). `assets/cadence.css` cache-busted to `?v=20261227b` on all three Cadence pages.
  * **Still required on the owner's side:** the Studio Control Center → **Apps & Links** row for Cadence (the live `dbo.Apps` record overrides this fallback on every load), and flipping `TestingQueue` → `ClosedTesting` with a real start date + `latestVersion` in the same change that rolls the first AAB out.

* [x] **VeloLoad Closed Testing Opened (2026-12-09)**:
  * Flipped VeloLoad from recruiting to a live cycle: `APP_CONFIG["veloload"]` now reads `androidStatus: ClosedTesting`, `closedTestingStartDate: 2026-12-09T00:00:00Z`, `pill: Active`, and badge `Android: Closed Testing Active (v0.0.1)`, so the hero countdown strip (`data-hero-countdown="veloload"`) ticks real elapsed/remaining days instead of staying hidden.
  * Reworded the static fallbacks to match: hub card pill `Closed Testing Active`, `/veloload/` platform tag, hero note, and the `#beta-queue` section (kicker **Closed Testing Live**, lede stating the cycle is open now at v0.0.1, milestone 02 marked as the current step). Recruitment stays open during the cycle, so the enrollment widget and both `Join` CTAs are unchanged.
  * `cloud-client.js` cache-busted to `?v=20261209a` across hub + all three app pages; `AGENT.md` §2/§8, `Agents.md`, and `ROADMAP.md` snapshots updated.
  * **Still required on the owner's side:** Studio Control Center → **Apps & Links** must set `AndroidStatus = ClosedTesting` and the closed-testing start date, otherwise `GET /api/apps` re-overrides this fallback with the old queue state on every load.

* [x] **Trans-Title Production Graduation, Echo Cleaner Live Cycle & VeloLoad Portal Onboarding (2026-12-07)**:
  * Corrected stale lifecycle copy site-wide: Trans-Title now reads **Published on Google Play (v1.0.21)** with direct store CTAs (`trans-title/index.html` nav + hero + release section), and Echo Cleaner reads **Closed Testing Active** (`androidStatus: ClosedTesting`, cycle start `2026-12-04T00:00:00Z`) so the hero countdown shows real elapsed/remaining days instead of an expired window.
  * Added **VeloLoad** as portfolio App #3: new `veloload/` folder (`index.html`, `privacy.html`, `terms.html`), bespoke `assets/veloload.css` theme (Outfit / Inter / IBM Plex Mono, deep-teal `#101414` ↔ `#F7FAF8` palette), `assets/media/veloload/` brand mark plus six labelled screenshot placeholders, a `product-card-3d` hub row, and an `APP_CONFIG["veloload"]` entry with `androidStatus: TestingQueue` so the tester-enrollment widget is live for recruiting.
  * Taught the client to suppress un-planned platforms: `formatWindowsStatus()` now returns a `hidden` flag for `Hidden`, and `syncProductHeroPlatformBadges()` honours it, so VeloLoad shows Android only instead of a misleading "Windows (WinUI 3) In Planning" pill. `cloud-client.js` cache-busted to `?v=20261207f` across all four app/hub pages.
  * Wrote VeloLoad legal pages from the app's own policy source, with explicit BitTorrent disclosure (peer/tracker/DHT IP exposure and piece upload) and terms that put content responsibility on the user. Copy stays IP-cloaked and avoids unimplemented claims (no reboot-resume, no ads or purchases).
  * Refreshed `AGENT.md` (§2 tree, §3 routing, §4 new-app protocol incl. cloud registration + DB mirroring, §7 read-only boundaries, §8 status matrix + "the database wins" warning, §10 typography) and mirrored it in `Agents.md`.
  * Re-framed published apps as products instead of test tracks: `isPubliclyAvailable()` now drives `renderVersionUpdateBannerHtml()` (→ `Latest Release · v1.0.21` / `New in Trans-Title v1.0.21` / single *Get it on Google Play* CTA, no `✓ I Updated` self-report button) and skips `?checkin=` engagement POSTs and the `Activity Logged` toast, so visitors to a live store app never see tester-queue telemetry. Check-in handling moved after `fetchCloudApps()` so the decision uses hydrated status. Verified in-browser on all three states; `cloud-client.js` cache-busted to `?v=20261207g`.
* [x] **Full Android Lifecycle, Single-Source Links, Recurring Check-In Reminders & Bulk Play Console Import**:
  * Added Android `Development` state (`Planning` -> `Development` -> `TestingQueue` -> `ClosedTesting` -> `TestingExtended` -> `ProductionApproved` -> `Published`), exact countdown start date+time + `Start Now` button, `ClosedTestingStarted` / `CountdownStarted` transition prompts on Save, and `AutoRemindersEnabled` + `ReminderIntervalDays` (default every 2 days) recurring engagement checks (`TesterEngagementTimer` + `LastReminderSentAt` / `ReminderCount` in Azure SQL).
  * Upgraded WinUI **Closed Testing Queue** to pull Web & Android links directly from **Apps & Links** (zero re-typing on approve), added **Bulk Import Play Console Testers** (`POST /api/studio/testers/bulk-import`), replaced placeholder `X` icons with `Assets/StudioIcon.png`, and added multi-platform status chips (`Win`, `iOS`, `macOS`, `Linux`) to **Overview** app cards.
* [x] **Closed Testing Intelligence, FAQ Polish & 5-Platform Live WinUI Sync**:
  * Added install confirmation, Day-2 active engagement tracking, `?checkin=installed|engaged|updated` URL deep links, and live `LatestVersion` update alert banners in `assets/cloud-client.js`, paired with `TesterEngagementTimer` (6h), `POST /api/testers/engagement`, `POST /api/studio/testers/send-reminders`, and `AppUpdateApproved` Brevo broadcasts.
  * Added live `IosStatus`, `MacosStatus`, and `LinuxStatus` controls across Azure SQL (`dbo.Apps`), WinUI 3 `AppsPage`, and `assets/cloud-client.js` (syncing all 5 platform pills cleanly without manual HTML edits).
  * Fixed `.faq summary::after` rounded-square `−`/`+` icon alignment (`assets/trans-title.css`, `assets/style.css`), added exclusive `<details>` accordion toggle in `assets/main.js`, and documented the native WinUI 3 transition over the earlier JavaFX prototype.
* [x] **3D Spatial Product Showcase, Interactive Studio Workbench & Community Reviews Ecosystem**:
  * Copied real product icons & screenshots from `Trans-Title` and `Echo-Cleaner` into `assets/media/` and rebuilt `index.html`, `trans-title/index.html`, and `echo-cleaner/index.html` with product-first identity lockups (`Bree Serif` & `Orbitron`), above-the-fold Platform & Development Lifecycle Matrices, cursor-reactive **3D Tilt Phone Stages** with Lightbox zoom (`assets/spatial-ui.css`, `assets/main.js`), dual-angled 3D product cards on the Company Hub, interactive Studio Deck / Acoustic Workbench switchers, collapsible Support & FAQ drawers, and the fixed `.floating-dock` command dock.
  * Built the end-to-end **Community Reviews & Official Studio Reply** workflow across Azure Functions (`dbo.AppReviews`, `ReviewFunctions.cs`, `GET/POST /api/reviews`, `/api/studio/reviews/*`, Brevo email alerts), the WinUI 3 Studio Control Center (`Pages/ReviewsPage.xaml`), and `assets/cloud-client.js` (`[data-reviews-widget]`, 5-star picker, platform filters, `Pending Approval` local feedback, and indented `Official Reply` threads).
* [x] **Atelier Glass & Ambient Light Luxury UI/UX Overhaul (All 7 Pages)**:
  * Upgraded Company Hub (`index.html`, `assets/company.css`), Trans-Title showcase (`trans-title/`, `assets/trans-title.css`), Echo Cleaner showcase (`echo-cleaner/`, `assets/style.css`), and all legal pages with specular glassmorphism, ambient light orbs, architectural grid veils, channel-strip section notches, cursor-reactive spotlight sheen, magnetic CTA micro-interactions, top scroll-progress filament, staggered scroll choreography, smooth theme-switch icon transitions, active legal TOC highlighting, and theme-aware oscilloscope rendering in `assets/main.js`.
  * Updated Company Hub navbar & favicon mark to the authentic "Extracted Shot" crema + lightning emblem and synchronized IP-cloaked product highlights with the latest Android/KMP release notes.
  * Added live top-of-hero Closed Testing telemetry strips (`[data-studio-live-banner]`, `[data-hero-countdown]`) displaying real-time 1-second running & remaining cycle timers and one-click `+ Join Running Cycle` enrollment for active and follow-up testing windows.
* [x] **Company Hub & Portal Architecture**:
  * Root `index.html` as the studio portal with app showcases, technology philosophy, and multi-platform status matrix.
  * Dedicated app directories (`trans-title/` and `echo-cleaner/`) with independent `index.html`, `privacy.html`, and `terms.html`.
  * Verified Google Search Console ownership file (`googlec843c5927d99b442.html`).
* [x] **IP Cloaking & Strict Protection Rule**:
  * Sanitized all public copy of internal toolset names (0 mentions of FFmpeg, ONNX, DeepFilterNet, Whisper, GGML, JNI, etc.).
  * Documented proprietary benefit-driven terminology in `AGENT.md` and `Agents.md`.
* [x] **Production Typography & Color Palettes**:
  * Inspected `[READ_ONLY]` app repositories and extracted verified fonts and tokens:
    * **Company Hub**: Space Grotesk (Headings), Plus Jakarta Sans (Body), JetBrains Mono (Code).
    * **Trans-Title**: Bree Serif (Wordmark), Plus Jakarta Sans (Titles), Inter (Body), Share Tech Mono (Telemetry).
    * **Echo Cleaner**: Orbitron (Logo), Archivo (Headings), Manrope (Body), Fira Code (Telemetry).
* [x] **Light & Dark Theme Engine**:
  * Synchronous zero-flash inline bootloader in `<head>` of all 7 HTML pages.
  * Accessible `.theme-toggle` button in navigation on desktop and mobile viewports.
  * Cohesive CSS variables and smooth transitions across dark and light palettes.
* [x] **Google Play Developer Profile Branding Assets**:
  * Generated 512×512 non-transparent 24-bit RGB Developer Icon (`assets/branding/developer-icon.png`).
  * Generated 4096×2304 16:9 widescreen Header Image (`assets/branding/header-image.png` and `assets/branding/header-image.jpg` <1MB).
* [x] **Closed Testing Queue & Client State Engine (`assets/cloud-client.js`)**:
  * Multi-app tab switcher on homepage (`[ Trans-Title ]` vs. `[ Echo Cleaner ]`).
  * Target platform selector pills (`[ Android (Closed Testing) ]` vs. `[ Windows (WinUI 3 Beta) ]`).
  * In-browser zero-dependency vector SVG QR Code generator for Android camera scanning with viewfinder reticles.
  * Local state hydration with `localStorage` (`ne_tester_tickets`).
  * Instant status preview toggle (`data-preview-approved` / `data-toggle-preview`) allowing instant toggling between "Pending Queue" and "Approved VIP Tester Pass" for testing.
* [x] **Self-Service Support & Issue Diagnostic Portal (`#support`)**:
  * Interactive clickable Symptom Pills (`Windows Store Stuck`, `Play Store Track`, `Audio Permissions`, `App Crashes`, `General Feedback`).
  * Instant self-service diagnostic instructions (`wsreset.exe`, `winget`, Android CDN propagation, offline DSP rationale).
  * Direct web-based issue reporting form as a fail-safe for when in-app forms crash or store downloads fail.
  * Auto-detect OS, screen resolution, browser language, and device environment helper.
  * Drag-and-drop file attachment dropzone with thumbnail preview, size check (5MB), and Base64 encoding.
  * Ticket status lookup form (`NE-XXXXXXXX`) for returning users.
* [x] **C# .NET 10 Isolated Worker Azure Functions Backend (Isolated Private Repo)**:
  * Repository: `https://github.com/NativeEspresso/Native-Espresso-Backend` (Private)
  * Local Project: `C:\Projects\Azure\Native-Espresso-Backend` (Deployed via Azure Functions)
  * Upgraded to **.NET 10 (LTS)** with `Microsoft.Azure.Functions.Worker.Sdk` v2.1.0 to match Azure Flex Consumption deployment.
  * Dual-Email Cascade Service (`Resend` primary + `Brevo` fallback) for 100% cost-free operation.
  * Azure SQL database service with `schema.sql` (compatible with Azure SQL Free Tier, serverless auto-pause retry loop).
  * Azure Blob Storage service for error screenshots, diagnostic logs, and short screen-recording videos up to 15 MB in container `support-attachments`.
  * Support app reference tracking: Added `[AppName]` column and `[IX_IssueReports_AppId]` index to filter issues by Trans-Title, Echo Cleaner, or Studio/General.
  * Rest API triggers: `/api/testers/register`, `/api/testers/status`, `/api/admin/approve-tester`, `/api/support/report-issue`, `/api/health`.
  * Automated diagnostic test suite (`.\test-cloud.ps1`) verifying TCP Port 1433, Azure SQL authentication & schema, and Blob Storage read/write.
  * Verified compilation in dedicated repo: **0 errors**.
  * Decoupled from public frontend repo for maximum security and IP protection.

---

## 🟢 2. Verified Cloud Infrastructure

* [x] **Azure SQL Database (Free Tier)**:
  * Server: `native-espresso-web-server.database.windows.net`, Database: `Native-Espresso-Web-DB`
  * Auto-pause enabled, Overage billing disabled (100% free tier guarantee).
  * TCP Port 1433: **PASS**
  * Authentication: **PASS**
  * Tables: `dbo.Apps`, `dbo.Testers`, `dbo.IssueReports` verified.
* [x] **Azure Blob Storage (sharedstoragepool)**:
  * Container: `support-attachments`
  * Read/Write verification: **PASS** (test blob uploaded and cleaned up).
* [x] **Azure Function App (native-espresso-web-function)**:
  * Plan: Flex Consumption (.NET 10 LTS Isolated Worker, 512 MB, Linux Ubuntu 24.04, Central US)
  * Default Domain: `native-espresso-web-function-epbhdxbxbybte6bz.centralus-01.azurewebsites.net`
  * Code Package Deployed: **PASS** (All 13 endpoints active: public queue/apps/support/health + `/api/studio/*` authenticated admin API).
  * App Settings Synchronized: `AZURE_SQL_CONNECTION_STRING`, `BLOB_STORAGE_CONNECTION_STRING`, `STORAGE_ACCOUNT_NAME`, `BREVO_API_KEY`, `ADMIN_API_KEY` (36-char cryptographic key).
  * Live `/api/health` Check: **PASS** (`status: Healthy`, `database: connected`, `blobStorage: Configured`, `emailCascade: Configured`).
  * CORS Configured: `https://nativeespresso.github.io` allowed.
  * Frontend Web Client: Configured `DEFAULT_API_BASE` in `assets/cloud-client.js?v=20261118` with live `GET /api/apps` hydration, dual `Join via Web` + `Join via Android` links, and **verified ISO/IEC 18004 scannable QR codes** (decoded byte-for-byte via `jsQR`).
* [x] **Email Alerts (Brevo Free Tier — 300 emails/day)**:
  * Verified sender `native.espresso@gmail.com` (`active: True`) on Brevo.
  * Hardened serverless delivery (`await` / `Task.WhenAll`) for Beta Queue confirmations, Developer signup alerts, dual-link VIP Play Store approvals (`Join on the Web` + `Install on Android`), and Support Ticket notifications.
  * Live delivery confirmed **`delivered`** by Brevo SMTP relay to `native.espresso@gmail.com`.
* [x] **Dynamic Multi-App Registry (`dbo.Apps`) & WinUI 3 Studio Control Center**:
  * Authenticated endpoints (`X-Admin-Key` constant-time check): `summary`, `apps`, `apps/upsert`, `testers`, `approve-testers-bulk`, `issues`, `issues/update` (verified HTTP `401` when unauthenticated, `200` when authorized).
  * WinUI 3 Packaged Admin / Studio Control Center (`C:\Projects\WinUI\Native-Espresso`, private repo `ChTalhaArain/Native-Espresso` on `master` — linear secondary project updated as needed when backend changes): Overview, Closed Testing Queue (dynamic app filters, 1-click Play Console copy, dual-link bulk VIP approve), Support Issues inspector with attachment launcher, **Apps & Links** manager (add future apps, transition `TestingQueue` -> `ClosedTesting`, update Web & Android links anytime), and Windows Credential Locker (`PasswordVault`) settings.
* [x] **Live End-to-End Validation**:
  * Tester Registration: **PASS** (Tested with `test.verification@nativeespresso.com` -> saved in `dbo.Testers` -> verified via `/api/testers/status`).
  * Diagnostic Issue Report & Storage: **PASS** (Tested with Base64 payload -> uploaded to `sharedstoragepool/support-attachments` -> ticket `NE-DB566AF4` saved in `dbo.IssueReports` -> verified public attachment download).

---

## ⚪ 3. Optional Future Enhancements & Proposals

* [ ] **Open right now (2026-12-07) — requires Studio Control Center, not code**:
  * Apply the Apps & Links values below in Studio Control Center. Until these rows exist, the live API keeps overriding the corrected static copy for Trans-Title and Echo Cleaner, and VeloLoad signup approval emails carry no install link.

| Field | Trans-Title | Echo Cleaner | VeloLoad (new row) |
|---|---|---|---|
| `appId` | `trans-title` | `echo-cleaner` | `veloload` |
| `appName` | `Trans-Title` | `Echo Cleaner` | `VeloLoad` |
| `androidStatus` | `Published` | `ClosedTesting` | `TestingQueue` |
| `joinWebUrl` | `https://play.google.com/store/apps/details?id=com.espressonative.transtitle` | `https://play.google.com/apps/testing/com.espressonative.echocleaner` | `https://play.google.com/apps/testing/com.espressonative.adm` |
| `joinAndroidUrl` | `https://play.google.com/store/apps/details?id=com.espressonative.transtitle` | `https://play.google.com/store/apps/details?id=com.espressonative.echocleaner` | `https://play.google.com/apps/testing/com.espressonative.adm` |
| `closedTestingStartDate` | **clear / blank** | `2026-12-04` `00:00` UTC | blank |
| `closedTestingDays` | `14` | `14` | `14` |
| `statusMessage` | blank | blank | blank |
| `windowsStatus` | `Development` | `Planning` | `Hidden` ⚠ see blocker below |
| `iosStatus` | `Roadmap` | `Planning` | `Hidden` |
| `macosStatus` | `Roadmap` | `Hidden` | `Hidden` |
| `linuxStatus` | `Roadmap` | `Hidden` | `Hidden` |
| `latestVersion` | `1.0.21` | `0.0.1` | `0.0.1` |
| `latestReleaseNotes` | Full on-device localization across the app, a dedicated in-player Preferences menu with a one-tap transcription shortcut, smoother live subtitle translation setup with offline downloads, faster studio start-up, and new in-library suggestions. | First closed-testing build: dual on-device acoustic engines, live before/after waveform auditioning, and one-tap voice cleanup. | Upcoming closed-testing build: multi-connection downloads, built-in torrent engine, resumable transfers and an in-app browser. |
| `autoRemindersEnabled` | `true` | `true` | `true` |
| `reminderIntervalDays` | `2` | `2` | `2` |

  * **Blocker for the VeloLoad Windows pill:** `POST /api/studio/apps/upsert` validates `windowsStatus` against `Planning / Development / ClosedTesting / Published` only (`Functions/AdminFunctions.cs:138-141`), and the WinUI Windows dropdown (`Pages/AppsPage.xaml:428-433`) offers the same four — so `Hidden` is rejected with HTTP 400 even though `dbo.Apps.WindowsStatus NVARCHAR(32)` has no CHECK constraint and the frontend now renders `Hidden` as a suppressed pill. Two-line unblock (needs explicit approval, both are secondary projects): add `"Hidden"` to `allowedWindowsStatuses` and a `Not Planned (Hidden)` item to `WindowsStatusCombo`. Until then, leave VeloLoad Windows at `Planning` and expect the extra pill on `/veloload/`.
  * Verified version evidence (2026-12-07): the public Play listing for `com.espressonative.transtitle` reports *Updated on Dec 3, 2026* and its *What's new* text matches the `1.0.21` snippet in `Trans-Title/RELEASE_NOTE.md` verbatim, so `latestVersion: 1.0.21` is correct in both the fallback registry and the DB row. The unchecked "submit to Production" box in that same file is stale bookkeeping.
  * Replace the six labelled placeholders in `assets/media/veloload/` with real device captures (see [ROADMAP.md Tier 3](file:///c:/Projects/Web/Native-Espresso/ROADMAP.md)).
* [ ] **Cataloged Future Web Enhancements (Proposal Roadmap)**:
  * Cataloged proposed website improvements, trust clarifications, lightweight SEO indexing, and post-launch media assets in [ROADMAP.md](file:///c:/Projects/Web/Native-Espresso/ROADMAP.md).
  * *Note: Kept as non-blocking proposals only; native mobile applications remain the primary engineering priority.*
* [ ] **Custom Domain + Resend Primary Cascade (Optional)**:
  * When purchasing a custom domain (e.g., `nativeespresso.com`), optionally add `RESEND_API_KEY` (100 emails/day free) as primary alongside Brevo fallback.
