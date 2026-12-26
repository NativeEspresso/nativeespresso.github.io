# Agents Guide Reference

Please refer to the primary guide: [AGENT.md](file:///c:/Projects/Web/Native-Espresso/AGENT.md).

### Core Policies at a Glance:
1. **Project Hierarchy & Editing Scope**:
   * **Primary / Core Project**: `C:\Projects\Web\Native-Espresso` (`NativeEspresso/nativeespresso.github.io`) — The core Native Espresso Web Portal. Read and write freely; no per-change approval needed.
   * **Linear Secondary Projects (Editable Only With Explicit Acknowledgement)**:
     * **Cloud Backend (Azure)**: `C:\Projects\Azure\Native-Espresso-Backend` (`NativeEspresso/Native-Espresso-Backend`) — Serverless backend deployed via Azure Functions.
     * **Admin / Administrative App (WinUI 3)**: `C:\Projects\WinUI\Native-Espresso` (`ChTalhaArain/Native-Espresso`, `master` branch) — Typically updated only when the Azure backend changes.
     * **Declare the intended change first and wait for explicit acknowledgement before writing.** Approval is per change, never standing.
   * **Consumer Product Projects (`[READ_ONLY]` — never written)**:
     * `C:\Projects\Android\Trans-Title` `[READ_ONLY]` (Android Multimedia Suite & AI Studio)
     * `C:\Projects\WinUI\Trans-Title` `[READ_ONLY]` (Windows Desktop WinUI 3 App)
     * `C:\Projects\KMP\Echo-Cleaner` `[READ_ONLY]` (Kotlin Multiplatform / Android Audio Engine)
     * `C:\Projects\Android\Android-Download-Manager` `[READ_ONLY]` (VeloLoad — Android download & torrent manager)
     * `C:\Projects\KMP\Caption-Studio` `[READ_ONLY]` (Auto Captions — KMP captioning R&D, not on the portal yet)
     * `C:\Projects\Android\FFmpeg-Android`, `C:\Projects\KMP\Native-Espresso-Ads` `[READ_ONLY]` (shared SDKs consumed as GitHub Packages)
     * These are products the portal merely displays. Never edit, stage, build, or run git operations there. If a change there is truly unavoidable, ask for explicit permission for that specific file first — and expect that it is usually not needed.
2. **Multi-Platform Status Matrix**:
   * Platforms: `Android`, `Windows`, `iOS`, `macOS`, `Linux`
   * Lifecycle States: `Published`, `Planning`, `Development`, `Testing Queue / Beta Waitlist`, `Closed-Testing`, `Production Approved`
   * **Current Matrix** (as of 2026-12-09):
     * **Trans-Title**: `Android: Published on Google Play (v1.0.21 · Closed Testing ended)` | `Windows (WinUI 3): Development` | `iOS: Roadmap` | `macOS: Roadmap` | `Linux: Roadmap`
     * **Echo Cleaner**: `Android: Closed Testing Active (v0.0.1 · cycle started 2026-12-04)` | `Windows: Planning` | `iOS: Planning` | `macOS / Linux: Hidden until scheduled`
     * **VeloLoad**: `Android: Closed Testing Active (v0.0.1 · cycle started 2026-12-09)` | `Windows / iOS / macOS / Linux: Hidden (not planned)`
   * **The `dbo.Apps` row overrides the static page and the `APP_CONFIG` fallback on every load.** Any status change must be applied in Studio Control Center → Apps & Links too, or visitors keep seeing stale lifecycle state, expired countdowns, and enrollment widgets for already-published apps.
   * **Published apps render as products, not test tracks.** `isPubliclyAvailable()` (`Published` / `ProductionApproved`) swaps the tester version banner for a `Latest Release · vX` changelog with a single Play CTA, and ignores `?checkin=` engagement links entirely. Apps still in queue or closed testing keep the tester flow.
3. **Strict IP Protection (IP Cloaking Rule)**:
   * **NEVER** expose internal library names or models (`FFmpeg`, `ONNX`, `DeepFilterNet`, `Whisper`, `GGML`, `ML Kit`, `JNI`, etc.) in public user-facing text.
   * **Numbers count as disclosure**: never publish per-tier model sizes, file names, hashes, or download hosts. An exact size set identifies the underlying checkpoints as clearly as naming them. Keep sizes in the app, where the user needs them before a download; on the site say "from tens of megabytes up to a couple of hundred, shown in-app".
   * Always use proprietary, benefit-driven terms (e.g. *Proprietary On-Device Neural Engine*, *Hardware-Accelerated DSP*, *4-Tier Speech Accuracy*).
   * Only promise behaviour the consumer app source actually implements (e.g. VeloLoad has no boot receiver, so no "resumes after reboot" claim).
4. **Modular Styling Systems**:
   * Company Homepage has its own styling system (`assets/company.css`).
   * Each app maintains its own app-like font family, color scheme, and distinct identity (`assets/trans-title.css`, `assets/style.css`, `assets/veloload.css`), layered on the shared `assets/spatial-ui.css` components.
5. **Light & Dark Theme Systems & Typography**:
   * **Company Hub**: `Space Grotesk` (Display), `Plus Jakarta Sans` (Body), `JetBrains Mono` (Code/Stats).
   * **Trans-Title**: `Bree Serif` (Wordmark), `Plus Jakarta Sans` (Titles), `Inter` (Body), `Share Tech Mono` (Telemetry).
   * **Echo Cleaner**: `Orbitron` (Logo), `Archivo` (Headings), `Manrope` (Body), `Fira Code` (Numeric).
   * **VeloLoad**: `Outfit` (Wordmark/Headings), `Inter` (Body/Filenames), `IBM Plex Mono` (Speeds/Sizes/ETAs/Hashes).
   * Zero-flash synchronous theme bootloader in `<head>` and dynamic toggle on all pages.
6. **Google Play Profile Branding Assets**:
   * Developer Website URL: `https://nativeespresso.github.io/`
   * Assets at `assets/branding/`: `developer-icon.png` (512x512, 24-bit RGB), `header-image.png` & `header-image.jpg` (4096x2304, 16:9, <1MB).
7. **Cloud Architecture, Multi-App Registry & Studio Control Center**:
   * Isolated Private Backend (`C:\Projects\Azure\Native-Espresso-Backend` -> `NativeEspresso/Native-Espresso-Backend`): C# **.NET 10 (LTS)** Isolated Worker deployed on Azure Functions Flex Consumption (Ubuntu 24.04) with 6-hour `TesterEngagementTimer` automation.
   * Azure SQL Database (Free Tier Serverless): `dbo.Apps` (5-platform lifecycle statuses `AndroidStatus`/`WindowsStatus`/`IosStatus`/`MacosStatus`/`LinuxStatus`, closed testing countdown, `LatestVersion` update notes & links), `dbo.Testers` (install confirmation, Day-2 engagement & version tracking), `dbo.IssueReports`, and `dbo.AppReviews` (moderated reviews & official replies).
   * Azure Blob Storage (`sharedstoragepool/support-attachments`): Error screenshots, diagnostic logs, and short video clips up to 15 MB.
   * Dual-Email Cascade: Resend (Primary: 100/day free) + Brevo (Active Fallback: 300/day free, verified sender `native.espresso@gmail.com`).
   * Frontend Client (`assets/cloud-client.js`): Auto-hydrates 5-platform badges, update alerts (`v1.0.21`), countdowns, reviews, and ISO/IEC 18004 QR passes, plus 1-click `?checkin=` install/Day-2/update engagement tracking.
   * Admin / Administrative Studio Control Center (`C:\Projects\WinUI\Native-Espresso` -> `ChTalhaArain/Native-Espresso`, `master` branch): Native WinUI 3 (.NET 10) packaged app managing Overview, Closed Testing Queue (install tracking & Day-2 reminders), Support Issues, Reviews & Comments, and 5-platform Apps & Links + Update Broadcasts via `/api/studio/*`.
