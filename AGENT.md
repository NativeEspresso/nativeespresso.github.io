# Native Espresso — Agent Guide & Architecture Reference

This document serves as the operational manual and architectural guide for AI agents, developers, and maintainers working on the **Native Espresso** web portal and its associated mobile application landing pages.

---

## 1. Company Identity & Philosophy

* **Company / Studio Name**: Native Espresso
* **Public / End-User Facing Email**: `native.espresso@gmail.com`
* **Official Website**: [https://nativeespresso.github.io/](https://nativeespresso.github.io/)
* **GitHub Repository**: [NativeEspresso/nativeespresso.github.io](https://github.com/NativeEspresso/nativeespresso.github.io)
* **Core Engineering Focus**:
  * **100% On-Device Processing**: Deep neural engines, speech recognition models, and high-performance audio/video DSP kernels execute strictly on the client device.
  * **Zero Cloud Surveillance**: No telemetry, no behavioral profiling, and no uploading user audio, video, or documents to remote servers.
  * **Native Performance**: Modern Android architecture powered by Jetpack Compose, Kotlin Coroutines, and native low-level silicon acceleration for maximum efficiency and 120Hz responsiveness.

---

## 2. Company & Project Level Hierarchy

The website utilizes a clean, folder-based static architecture hosted on **GitHub Pages**, providing independent URL routing for each application under the studio umbrella:

```text
nativeespresso.github.io/
│
├── index.html                   <-- LEVEL 1: Studio / Company Hub (Native Espresso)
├── AGENT.md                     <-- Developer & Agent instructions (this file)
├── googlec843c5927d99b442.html  <-- Google Search Console ownership verification
│
├── assets/                      <-- Shared Design System
│   ├── company.css              <-- Company Hub Atelier theme
│   ├── trans-title.css          <-- Trans-Title Studio Console theme
│   ├── style.css                <-- Echo Cleaner Acoustic Studio theme
│   ├── veloload.css             <-- VeloLoad Bandwidth Console theme
│   ├── spatial-ui.css           <-- 3D Tilt Phone Stage, Studio Workbenches, Reviews & Floating Dock
│   ├── media/                   <-- Verified product icons & high-res mobile screenshots
│   ├── main.js                  <-- Shared animations, 3D tilt, workbenches, accordion & Lightbox
│   └── cloud-client.js          <-- Dynamic Apps/Platforms, Closed Testing Intelligence, Reviews & Support
│
├── echo-cleaner/                <-- LEVEL 2: App #1 (Echo Cleaner)
│   ├── index.html               <-- App landing page + interactive signal demo
│   ├── privacy.html             <-- App-specific Privacy Policy (Google Play requirement)
│   └── terms.html               <-- App-specific Terms of Service
│
├── trans-title/                 <-- LEVEL 2: App #2 (Trans-Title)
│   ├── index.html               <-- App landing page + feature overview
│   ├── privacy.html             <-- App-specific Privacy Policy (Google Play requirement)
│   └── terms.html               <-- App-specific Terms of Service
│
├── veloload/                    <-- LEVEL 2: App #3 (VeloLoad — Closed Testing active)
│   ├── index.html               <-- App landing page + tester recruitment queue
│   ├── privacy.html             <-- App-specific Privacy Policy (Google Play requirement)
│   └── terms.html               <-- App-specific Terms of Service
│
└── [future-app-name]/           <-- LEVEL 2: Any new app follows this exact folder pattern
    ├── index.html
    ├── privacy.html
    └── terms.html
```

---

## 3. URL Routing on GitHub Pages

GitHub Pages natively serves directory roots, enabling clean URLs for marketing and Google Play compliance:

| Target | URL Endpoint | File Path |
| :--- | :--- | :--- |
| **Studio Portal** | `https://nativeespresso.github.io/` | `/index.html` |
| **Echo Cleaner Showcase** | `https://nativeespresso.github.io/echo-cleaner/` | `/echo-cleaner/index.html` |
| **Echo Cleaner Privacy Policy** | `https://nativeespresso.github.io/echo-cleaner/privacy.html` | `/echo-cleaner/privacy.html` |
| **Echo Cleaner Terms** | `https://nativeespresso.github.io/echo-cleaner/terms.html` | `/echo-cleaner/terms.html` |
| **Trans-Title Showcase** | `https://nativeespresso.github.io/trans-title/` | `/trans-title/index.html` |
| **Trans-Title Privacy Policy** | `https://nativeespresso.github.io/trans-title/privacy.html` | `/trans-title/privacy.html` |
| **Trans-Title Terms** | `https://nativeespresso.github.io/trans-title/terms.html` | `/trans-title/terms.html` |
| **VeloLoad Showcase** | `https://nativeespresso.github.io/veloload/` | `/veloload/index.html` |
| **VeloLoad Privacy Policy** | `https://nativeespresso.github.io/veloload/privacy.html` | `/veloload/privacy.html` |
| **VeloLoad Terms** | `https://nativeespresso.github.io/veloload/terms.html` | `/veloload/terms.html` |

---

## 4. Protocols for Adding a New App

When adding a new application to the portfolio (e.g., `voice-scribe`), adhere to the following workflow:

1. **Create the Folder**:
   Create a new folder at the repository root using lowercase kebab-case (e.g., `voice-scribe/`).

2. **Scaffold the App Files**:
   * `index.html`: Product showcase, features, workflow, and tester recruitment queue. Reference the app's own theme (`../assets/<app>.css`) **plus** `../assets/spatial-ui.css` and `../assets/main.js`, and add `../assets/cloud-client.js` on `index.html` only. Include the synchronous theme bootloader, a `?v=YYYYMMDD[x]` cache-buster on every asset, and a breadcrumb link to the company hub (`../index.html`).
   * `privacy.html`: Legal disclosure tailored for Google Play Store policies. Disclose offline/on-device processing, third-party SDKs (AdMob, Play Billing), network-level exposure (IP addresses, peers, trackers), and data deletion contact (`native.espresso@gmail.com`).
   * `terms.html`: App-specific terms of service, including any protocol behaviour users must consent to (e.g. torrent seeding uploads).
   * `assets/media/<app>/`: App icon plus real device screenshots. If captures are unavailable yet, ship clearly labelled placeholder art and state that on the page.

3. **Register on the Company Hub**:
   Add a `<article class="product-card-3d reveal" data-product-row="<app-id>">` card to the product list in root `index.html` — icon, `pc3d-plat-pill` matrix (`data-platform-android` / `-windows` / `-ios` / `-macos` / `-linux`, with unsupported platforms `hidden`), description, actions to `<app-id>/` and `<app-id>/#beta-queue`, and the `pc3d-shot` preview pair. Add the app to the footer Products and Legal columns and to the support hint.

4. **Register in the Cloud Client (`assets/cloud-client.js`)**:
   Add an `APP_CONFIG["<app-id>"]` entry (`name`, `pageUrl`, `subtitle`, `badge`, `androidStatus`, per-platform statuses, `accent`, `platforms`, `joinWebUrl`, `joinAndroidUrl`, `closedTestingStartDate`, `closedTestingDays`, `latestVersion`, `latestReleaseNotes`, `pill`). This is the offline fallback the pages hydrate from, and for an app with no database row it is the only source of truth. Bump the `?v=` suffix on `cloud-client.js` across every page that loads it afterwards.

5. **Mirror in the Database**:
   Create/refresh the `dbo.Apps` row (Studio Control Center → **Apps & Links**, or `/api/studio/*`) with the same values. **The live API overrides `APP_CONFIG` on every load**, so skipping this step leaves the portal showing stale status, an expired countdown, or an enrollment widget for a published app.

6. **Verify Contact & Links**:
   * Ensure all user-facing contact buttons and emails reference `native.espresso@gmail.com`.
   * Test relative paths for styles (`../assets/<app>.css`), scripts (`../assets/main.js`), media, and navigation links.
   * Load each page from a local static server and confirm hydration, hidden platform pills, and that no `404`s appear in the network log.
   * Public copy must obey the IP Cloaking Rule (§9) and must not promise behaviour the source does not implement.

---

## 5. Google Play Console Integration Rules

1. **Developer Identity Verification**:
   * Google Play requires domain verification through **Google Search Console**.
   * The root verification file `googlec843c5927d99b442.html` must remain at the repository root to maintain verified ownership of `https://nativeespresso.github.io`.

2. **Public Store Listing**:
   * **Developer Email**: `native.espresso@gmail.com`
   * **Developer Website**: Use the app-specific URL (e.g., `https://nativeespresso.github.io/echo-cleaner/`) or the studio root `https://nativeespresso.github.io/`.
   * **Privacy Policy URL**: Always use the direct HTTPS link to the app's policy (e.g., `https://nativeespresso.github.io/echo-cleaner/privacy.html`).

---

## 6. Local Toolchain & Environment Runtimes

The host environment has verified access to the following runtimes in `PATH`:
* **Node.js** (`node`): Available for modern web workflows, package management, and asset pipelines.
* **Python** (`python`): Available for automation, model conversion, and data scripting.
* **FFmpeg** (`ffmpeg`): Available for audio/video manipulation, DSP testing, and codec processing.
* **Java / OpenJDK** (`java`): Available for Android Gradle builds, Kotlin scripting, and bytecode analysis.

---

## 7. Project Hierarchy: Core, Linear Secondary & `[READ_ONLY]` Secondary Projects

### Primary / Core Project
* `C:\Projects\Web\Native-Espresso` (`NativeEspresso/nativeespresso.github.io`)
  * **Native Espresso Web Portal**: The actual core / primary project hosting the studio hub, product showcase pages, legal policies, and client integrations.

### Linear Secondary Projects (Editable As Needed)
* `C:\Projects\Azure\Native-Espresso-Backend` (`NativeEspresso/Native-Espresso-Backend`)
  * **Cloud Backend (Azure)**: Private .NET 10 Isolated Worker serverless API deployed via Azure Functions, powering the web portal and admin tooling.
* `C:\Projects\WinUI\Native-Espresso` (`ChTalhaArain/Native-Espresso`, `master` branch)
  * **Admin / Administrative App (WinUI 3 Studio Control Center)**: Linear secondary desktop administrative project. **Allowed to be edited as needed, but not always** — typically updated only when the Azure backend changes (e.g., new endpoints, DTOs, or admin workflows).

### Associated Source Projects (`[READ_ONLY]` Secondary Projects)

The following local repositories are secondary reference projects containing the production source code and development assets for the applications showcased on this web portal. AI agents and developers may read, analyze, and inspect these directories for technical context, feature sets, audio/AI pipelines, and privacy compliance requirements, but **MUST NOT modify, create, or delete** any files within them from this web repository:

* `C:\Projects\Android\Trans-Title` `[READ_ONLY]`
  * **Trans-Title (Android)**: Native Android source code for on-device transcription, subtitle generation (SRT/VTT), multi-track Cross-Play orchestration, and Media3 players.
* `C:\Projects\WinUI\Trans-Title` `[READ_ONLY]`
  * **Trans-Title (Windows Desktop / WinUI 3)**: Native Windows App SDK / WinUI 3 desktop application source code for high-performance media playback, offline voice processing, and local media indexing.
* `C:\Projects\KMP\Echo-Cleaner` `[READ_ONLY]`
  * **Echo Cleaner**: Kotlin Multiplatform / Android source code for on-device neural audio enhancement, acoustic de-reverberation, and noise suppression.
* `C:\Projects\Android\Android-Download-Manager` `[READ_ONLY]`
  * **VeloLoad**: Native Android (Kotlin / Jetpack Compose / Material 3) source for the multi-connection download engine, built-in torrent stack, in-app browser and file library. Package `com.espressonative.adm`.
* `C:\Projects\KMP\Caption-Studio` `[READ_ONLY]`
  * **Captions-Studio (Auto Captions)**: Kotlin Multiplatform caption generation and translation engine. Not yet published on this portal — R&D only.
* `C:\Projects\Android\FFmpeg-Android`, `C:\Projects\KMP\Native-Espresso-Ads` `[READ_ONLY]`
  * **Shared SDKs consumed by the products** (native media/audio processing and ads+consent). Published as GitHub Packages artifacts; never edited from this workspace.

> [!IMPORTANT]
> **Strict Read-Only Access**: Every consumer product repository listed above is a `[READ_ONLY]` reference. Do not run write, edit, stage, or git operations against those project paths from the `Native-Espresso` web workspace. If a website change genuinely requires editing a consumer app, stop and request explicit, separate permission for that specific file change first.
>
> The two first-party projects (`Native-Espresso-Backend`, WinUI `Native-Espresso`) **may** be edited when necessary, but only after declaring the intended change and receiving explicit acknowledgement — never silently.

---

## 8. Application Lifecycle & Multi-Platform Status Matrix

Every application in the Native Espresso portfolio may support one or multiple platforms:
* **Platforms**: `Android`, `Windows`, `iOS`, `macOS`, `Linux`

Each supported platform tracks its own independent publication lifecycle status:
1. **Published**: Live, publicly available on the official store (e.g. Google Play Store, Microsoft Store, App Store).
2. **Unpublished**: In progress towards public release, categorized under distinct phases:
   * **`Planning`**: Concept, product specification, architecture design, and feasibility testing.
   * **`Development`**: Active engineering, UI implementation, and internal alpha builds.
   * **`Closed-Testing`**: Active pre-release testing under store-gated programs (e.g., Google Play Closed Testing).
   * **`Testing Queue / Beta Waitlist`**: Public invitation stage where users and visitors are recruited to join active closed testing cohorts by submitting their email.

### Current Portfolio Platform Statuses:
* **Trans-Title**:
  * `Android`: **`Published`** (Live on Google Play production at `v1.0.21`; Closed Testing ended — direct install, no invite gate)
  * `Windows (WinUI 3)`: **`Development`** (Native Windows desktop app at `C:\Projects\WinUI\Trans-Title`, replacing an earlier JavaFX player prototype)
  * `iOS`: **`Roadmap`** (Planned after Apple Mac hardware provisioning)
  * `macOS`: **`Roadmap`** (Planned alongside iOS on Mac hardware)
  * `Linux`: **`Roadmap`** (Planned as engineering capacity allows)
* **Echo Cleaner**:
  * `Android`: **`Closed-Testing`** (Active since 4 December 2026, `v0.0.1`; recruitment stays open during the cycle)
  * `iOS`: **`Planning`**
  * `Windows / Others`: **`Planning`**
* **VeloLoad**:
  * `Android`: **`Closed-Testing`** (Live since 9 December 2026, `v0.0.1`; recruitment stays open during the cycle)
  * `Windows / iOS / macOS / Linux`: **`Hidden`** (Not planned — the pill is suppressed rather than shown as "Roadmap")
* **Captions-Studio (Auto Captions)**: Internal R&D only — not represented on the portal yet. When it graduates, add the folder, an `APP_CONFIG` entry, and a hub card together.

> [!IMPORTANT]
> **The database wins.** `assets/cloud-client.js` merges `GET /api/apps` over the built-in `APP_CONFIG` fallback on every page load, so a stale `dbo.Apps` row silently overrides correct static copy. Any status change here must also be applied in Studio Control Center → **Apps & Links** (or via `/api/studio/*`), otherwise visitors keep seeing the old lifecycle, an expired countdown, and a live tester-enrollment widget.

**Published apps are products, not test tracks.** `isPubliclyAvailable(cfg)` (`androidStatus` of `Published` or `ProductionApproved`) gates out tester-program chrome: the version banner renders as a product changelog (`Latest Release · vX` + `New in <App> vX` + a single *Get it on Google Play* CTA) instead of `Approved Update Live` / `✓ I Updated to vX`, and `?checkin=` engagement links neither POST to `/api/testers/engagement` nor show the `Activity Logged` toast. Keep that separation when adding surfaces — a visitor who has never heard of the tester program should never see their own imagined queue state. Apps in `TestingQueue` / `ClosedTesting` / `TestingExtended` keep the full tester flow.

---

## 9. Modular Styling Architecture (Company vs. App-Level Themes)

To ensure the studio brand feels unified yet each app feels bespoke and prominent:
1. **Company Portal Theme (`assets/company.css`)**:
   * Has its **own authoritative styling system** distinct from individual apps.
   * Typography: Display font `"Space Grotesk"`, body font `"Plus Jakarta Sans"`, monospace `"JetBrains Mono"`.
   * Color Palette: Obsidian dark space (`#05070d`), warm espresso gold (`#f59e0b`), electric cyan (`#22d3ee`), and cobalt blue (`#4f7cff`).
   * Tailored for executive showcase: Project spotlights, platform matrices, testing queues, and engineering principles.
2. **App-Specific Styling Systems**:
   * Each app keeps its own app-like font family, color scheme, and unique visual identity:
     * **Echo Cleaner** (`assets/style.css`): Tailored for acoustic sound engineering — cyan (`#22d3ee`), electric emerald (`#a3e635`), interactive signal waveform canvas, and acoustic dB readouts.
     * **Trans-Title** (`assets/trans-title.css`): Tailored for cinematic media and creative studios — OLED black canvas (`#04060b`), vivid neon magenta (`#f43f7b`), electric cyan (`#22d3ee`), and cinema violet (`#8b5cf6`).
   * *Rule*: App styling can evolve independently whenever needed to highlight prominent features, as long as it remains cohesive and functional.

---

## 9. Strict Intellectual Property Protection (IP Cloaking Rule)

> [!CAUTION]
> **Zero Disclosure of Internal Implementation Toolsets**:
> Never reveal low-level internal toolchains, specific third-party libraries, underlying neural network model architectures, or internal extraction/JNI mechanics to the public on any website page, landing page, badge, or FAQ.

### Why This Rule Exists:
Publicly documenting our exact stack (e.g., specific open-source neural checkpoints, audio DSP libraries, and JNI bridges) gives competitors and scrapers an exact blueprint to clone our products.

### Forbidden Words in Public User-Facing Text:
* **DO NOT USE**: `FFmpeg`, `ONNX`, `ONNX Runtime`, `DeepFilterNet`, `Whisper`, `GGML`, `tiny-q5`, `base-q5`, `small-q5`, `medium-q5`, `ML Kit`, `JNI`, `16kHz PCM`, `Librosa`, `PyTorch`.

### Numbers Are Identifiers Too
Naming the stack is not the only way to disclose it. **Never publish per-tier model-pack sizes, file names, hashes, or download hosts** on any page. An exact size set maps one-to-one onto specific quantized checkpoints and identifies the engine as reliably as the forbidden words above — a draft Cadence legal page once listed "31 MB, 55 MB, 181 MB", which alone was enough to recognise the tiers. The app may show a pack's size, because the user needs to know what is about to hit their storage; the website says only that packs run "from tens of megabytes up to a couple of hundred, shown in-app before download".

The same discipline applies to screenshots and showcase copy: describe what the feature does for the user, never what runs underneath it.

### Permitted User-Facing Proprietary Terms:
Replace all technical implementation details with benefit-driven, high-level, proprietary phrasing:
* *Instead of "FFmpeg DSP"* → **"Studio-Grade Audio Engine"** or **"Hardware-Accelerated DSP Pipeline"**
* *Instead of "DeepFilterNet + ONNX Runtime"* → **"Proprietary On-Device Neural Voice Filter"** or **"Edge Neural Denoising"**
* *Instead of "Whisper / Speech AI JNI"* → **"High-Precision On-Device Speech Recognition"** or **"Neural Transcription Engine"**
* *Instead of "Model tiers (tiny-q5, base-q5...)"* → **"Accuracy Tiers: Fair, Better, High, and Superior"**
* *Instead of "Downloading model / extracting 16kHz audio"* → **"Preparing…"**
* *Instead of "C++ / Rust / JNI"* → **"Native Hardware Acceleration"** or **"Bare-Metal Silicon Optimization"**

---

## 10. Multi-Theme Architecture (Light & Dark Mode) & Typography Tokens

The website supports instant light and dark mode switching across all 9 pages with persistent user preferences (`localStorage`) and system scheme fallback (`prefers-color-scheme`).

### Typography & Palette Mapping by Context:

| Project | Role | Font Family | Dark Mode Primary Tokens | Light Mode Primary Tokens |
| :--- | :--- | :--- | :--- | :--- |
| **Native Espresso** *(Company Hub)* | Display / Headings<br>Body Copy<br>Monospace | `"Space Grotesk"`<br>`"Plus Jakarta Sans"`<br>`"JetBrains Mono"` | Bg: `#05070D`<br>Surface: `#0A0E1A`<br>Espresso Gold: `#F59E0B`<br>Text: `#EDF2FC` | Bg: `#F8FAFC`<br>Surface: `#FFFFFF`<br>Espresso Amber: `#D97706`<br>Text: `#090D16` |
| **Trans-Title** *(Multimedia Suite)* | Wordmark<br>Headings / Titles<br>Body / Metadata<br>Readouts / Stats | `"Bree Serif"`<br>`"Plus Jakarta Sans"`<br>`"Inter"`<br>`"Share Tech Mono"` | Bg: `#0C0C0E` (OLED)<br>Surface: `#141416`<br>Primary: `#9B72E8` (Lavender)<br>Secondary: `#4FD1C5` (Teal) | Bg: `#F8F9FA`<br>Surface: `#FFFFFF`<br>Primary: `#7A45C4` (Purple)<br>Secondary: `#0E9C90` (Deep Teal) |
| **Echo Cleaner** *(Acoustic Studio)* | App Logo<br>Headings / Titles<br>Body / Controls<br>Telemetry / dB | `"Orbitron"`<br>`"Archivo"`<br>`"Manrope"`<br>`"Fira Code"` | Bg: `#0D1117`<br>Surface: `#161B22`<br>Primary: `#22D3EE` (Acoustic Cyan)<br>Noise: `#34D399` | Bg: `#F3F6F9`<br>Surface: `#FFFFFF`<br>Primary: `#0891B2` (Deep Cyan)<br>Noise: `#10B981` |
| **VeloLoad** *(Bandwidth Console)* | Wordmark / Headings<br>Body / Filenames<br>Speeds / Sizes / Hashes | `"Outfit"`<br>`"Inter"`<br>`"IBM Plex Mono"` | Bg: `#101414`<br>Surface: `#1c2020`<br>Primary: `#80D5CB` (Console Teal)<br>Verified: `#62DF7D` (Mint) | Bg: `#F7FAF8`<br>Surface: `#FFFFFF`<br>Primary: `#005C55` (Deep Teal)<br>Verified: `#006E2D` |

### Zero-Flash Theme Bootstrapping:
Every HTML document includes a synchronous, render-blocking `<script>` inside `<head>`:
```html
<script>(()=>{const t=localStorage.getItem("theme")||(window.matchMedia("(prefers-color-scheme: light)").matches?"light":"dark");document.documentElement.setAttribute("data-theme",t)})();</script>
```
This guarantees zero flicker when loading or navigating across pages.

---

## 11. Google Play Developer Profile & Store Presence

### Developer Profile Specifications:
* **Developer Name**: Native Espresso
* **Public Account Details**:
  * Address: `Street # 16, Kajoor Wala Chonk, Sargodha, Islampura - 40100, Pakistan (PK)`
  * Phone Number: `+923087337850`
  * Developer Email: `native.espresso@gmail.com`
* **Developer Website**: `https://nativeespresso.github.io/`
* **Featured App**: `TransTitle: Translate Subtitle`
* **Promotional Text** *(Max 140 chars)*:
  * Primary: `"High-performance Android apps and on-device AI tools. 100% local processing, zero data collection, studio-grade performance."` (120 chars)

### High-Resolution Branding Assets:
Stored in `assets/branding/` for developer page upload:
1. `developer-icon.png` (512x512, 24-bit RGB PNG, non-transparent): Minimalist, iconic studio espresso cup with acoustic/neural steam curves and high-contrast typography.
2. `header-image.png` & `header-image.jpg` (4096x2304, 16:9 ratio, non-transparent): Cinematic widescreen studio banner featuring deep obsidian background, sweeping neural audio waveforms, and bold branding. Tested under 1 MB for Google Play Console compatibility.

---

## 12. Cloud Integration, Multi-App Registry, Email Alerts & WinUI 3 Control Center

### Isolated Private Serverless Backend (`C:\Projects\Azure\Native-Espresso-Backend`):
* **Role**: Linear secondary project deployed via Azure Functions.
* **Repository**: `https://github.com/NativeEspresso/Native-Espresso-Backend` (Private, `main` branch — completely decoupled from the public GitHub Pages repo).
* **Runtime**: C# **.NET 10.0 (LTS)** Isolated Worker Model on **Azure Functions Flex Consumption** (Linux Ubuntu 24.04, 512 MB instance, Central US).
* **Live Base URL**: `https://native-espresso-web-function-epbhdxbxbybte6bz.centralus-01.azurewebsites.net` (CORS whitelisted for `https://nativeespresso.github.io`).
* **Database**: Azure SQL Database (Free Tier Serverless, overage billing disabled, auto-pause wake-up retry loop) with 4 tables:
  * `dbo.Apps`: Dynamic multi-app registry (`AppId`, `AppName`, `AndroidStatus` including `Development` and `TestingQueue` -> `ClosedTesting`, `WindowsStatus`, `IosStatus`, `MacosStatus`, `LinuxStatus`, `ClosedTestingStartDate`, `ClosedTestingDays`, `AutoRemindersEnabled`, `ReminderIntervalDays`, `LatestVersion`, `LatestReleaseNotes`, `JoinWebUrl`, `JoinAndroidUrl`, `MicrosoftStoreUrl`).
  * `dbo.Testers`: Closed testing waitlist, bulk-imported Play Console tester lists (`POST /api/studio/testers/bulk-import`), approval state, installation confirmation (`InstallConfirmed`, `InstalledVersion`), recurring check-in tracking (`LastEngagedAt`, `Day2ReminderSentAt`, `LastReminderSentAt`, `ReminderCount`), and update alert tracking (`LastUpdateVersionNotified`).
  * `dbo.IssueReports`: Multi-app support tickets (`AppId`, `AppName`, `Platform`, `Category`, `AttachmentUrl`, `Status`, `AdminNotes`).
  * `dbo.AppReviews`: Community star ratings, platform tags, moderation state (`Pending`, `Approved`, `Rejected`), pinning, and official studio replies (`DeveloperReply`, `RepliedAt`).
* **Background Automation**: 6-hour `TesterEngagementTimer` (`0 0 */6 * * *`) checks active closed-testing cohorts with `AutoRemindersEnabled = 1`, dispatching initial 24h install/check-in reminders and recurring check-ins every `ReminderIntervalDays` (default 2 days) during live countdown windows (skipping recently engaged testers).
* **Cloud Storage**: Azure Blob Storage (`sharedstoragepool`, container `support-attachments`) for error screenshots, logs, and short video recordings up to 15 MB.
* **Dual-Email Cascade Strategy**:
  * **Primary**: Resend API (100 free/day — optional once a custom domain is configured).
  * **Active Provider / Fallback**: Brevo API (300 free/day, 9,000/month — verified sender `native.espresso@gmail.com`).
  * Serverless-safe awaited dispatch (`await` / `Task.WhenAll`) for Beta Queue confirmations, Developer alerts, dual-link VIP Play Store approvals, `ClosedTestingStarted` / `CountdownStarted` transition broadcasts, recurring every-2-days check-in reminders, new version update announcements (`AppUpdateApproved`), review reply notifications, and Support Ticket receipts.

### Frontend Client, 3D Spatial Stage & Reviews (`assets/cloud-client.js`, `assets/main.js`):
1. **3D Interactive Showcase & Floating Command Dock**:
   * All primary pages feature above-the-fold product identity lockups, live **5-Platform Matrices**, cursor-reactive **3D Tilt Phone Stages** with fullscreen zoom lightbox, interactive tabbed **Studio / Acoustic Workbenches**, exclusive accordion FAQs, expandable Support drawers, and a frosted glass `.floating-dock`.
2. **Dynamic Multi-App Closed Testing Queue & Engagement Intelligence**:
   * Automatically fetches live app configs (`GET /api/apps`) so new apps, 5-platform statuses (`Android`, `Windows`, `iOS`, `macOS`, `Linux`), closed-testing countdowns, and approved app update alerts (`LatestVersion`) hydrate without frontend HTML edits.
   * Uses `localStorage` (`ne_tester_tickets`) plus automatic cloud checks (`GET /api/testers/status`, `POST /api/testers/register`, `POST /api/testers/engagement`) and `?checkin=installed|engaged|updated` URL deep links.
   * When an approved tester unlocks access, displays dual Google Play links, **ISO/IEC 18004 QR Code**, an interactive **Install & Day-2 Engagement Tracker**, and an alert banner whenever a newer build version is approved.
3. **Community Reviews & Official Studio Replies (`[data-reviews-widget]`)**:
   * Publicly renders moderated `Approved` reviews (`GET /api/reviews`) with indented **Official Reply · Native Espresso Studio** cards and submits new 1–5 star reviews (`POST /api/reviews`).
4. **Support & Issue Diagnostic Portal**:
   * Independent web fail-safe for when in-app Android/Windows reporting is unreachable or store downloads fail.
   * Instant self-service advice (`wsreset.exe`, `winget`, Play Store cache), OS auto-detect, drag-and-drop image/log/video upload (up to 15 MB), and direct submission to `POST /api/support/report-issue` with explicit `appId` + `appName`.

### Native Desktop Admin / Studio Control Center (`C:\Projects\WinUI\Native-Espresso`):
* **Role**: Linear secondary administrative project — editable as needed, though not on every web update (usually synced when the Azure backend is updated).
* **Repository**: `https://github.com/ChTalhaArain/Native-Espresso` (Private, `master` branch).
* **Framework**: Packaged WinUI 3 (.NET 10, Mica backdrop) authenticating against `/api/studio/*` using constant-time `X-Admin-Key` validation stored in **Windows Credential Locker (`PasswordVault`)**.
* **Modules**: **Overview** (live cloud health, KPIs, Studio/App icons, multi-platform status pills), **Closed Testing** (dynamic app filters, install/engagement/reminder badges, 1-click Play Console copy, **Bulk Import** Play Console lists, zero-re-type single-source approvals, install mark & recurring reminder dispatcher), **Support Issues** (master-detail triage + blob attachment launcher), **Reviews & Comments** (pin/approve/reject + Official Studio Reply & Brevo notification), **Apps & Links** (`Development`/`TestingQueue`/`ClosedTesting` states, exact start date+time + `Start Now`, every-N-days auto-reminder toggle, transition email prompts, 5-platform statuses, `LatestVersion`, Play Store & Microsoft Store links), and **Settings**.





