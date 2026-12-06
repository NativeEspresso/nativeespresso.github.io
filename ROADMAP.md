# Native Espresso — Web Portal Enhancement Roadmap (Proposal)

> [!IMPORTANT]
> **Status: PROPOSAL ONLY — NOT IMMEDIATE WORK ITEMS**  
> **Core Production Priority:** Native mobile and desktop applications (**Trans-Title**, **Echo Cleaner**, and **VeloLoad**) are the primary products. The web portal currently fulfills its primary objectives: hosting Google Play Closed Testing flows, dynamic platform matrices, privacy policies, terms of service, and direct tester communication.  
> Snapshot as of 2026-12-07: Trans-Title is **live on Google Play at v1.0.21**, Echo Cleaner is **mid Closed Testing** (cycle opened 2026-12-04), and VeloLoad is **recruiting closed testers** at `/veloload/`. Portal status only stays accurate while `dbo.Apps` matches — see AGENT.md §8.
> The items below represent cataloged feedback, low-effort refinements, and future marketing enhancements to be implemented incrementally over time as app releases stabilize.

---

## Strategic Philosophy

1. **Apps First, Web Second:** Engineering bandwidth is strictly prioritized for native on-device performance, Play Store compliance, and rock-solid audio/video processing.
2. **Zero Distraction:** Web changes should only be made if they directly protect brand credibility, unblock tester onboarding, or take negligible effort.
3. **Strict IP Protection:** All future web copy, tutorials, and changelogs must continue to follow the studio IP Cloaking rule (no exposure of internal model names, libraries, or engine architectures).

---

## 📋 Cataloged Improvement Proposals

```mermaid
flowchart TD
    subgraph Current ["Current Focus (100% Bandwidth)"]
        A["Trans-Title (Published on Google Play · v1.0.21)"]
        B["Echo Cleaner (Closed Testing Active · v0.0.1)"]
        C["VeloLoad (Recruiting Closed Testers)"]
    end

    subgraph ProposedWeb ["Proposed Web Roadmap (Phased Over Time)"]
        P1["Tier 1: Quick Trust & Transparency Clarifications"]
        P2["Tier 2: Lightweight Technical SEO & Indexing"]
        P3["Tier 3: Post-Launch Visual Assets & Demos"]
        P4["Tier 4: Long-Term Portal Architecture Evolution"]
    end

    Current -.->|"Post-Launch Downtime"| ProposedWeb
```

---

### Tier 1: Quick Trust & Transparency Clarifications
*Low effort, high value — eligible for quick maintenance passes.*

* [ ] **Support Ticket vs. On-Device Privacy Nuance**:
  * **Context:** The studio promises 100% on-device processing with zero cloud surveillance. However, the general support form allows users to optionally upload diagnostic logs and screenshots (stored in Azure Blob Storage).
  * **Proposal:** Add a single, clear explanatory note above the ticket submission dropzone:
    > *"App media processing is 100% on-device and never transmitted. Information and attachments submitted through this support form are strictly opt-in and used solely to diagnose your reported issue."*
* [ ] **Platform Badge Terminology ("Hidden" Flag Cleanup)**:
  * **Context:** In platform status matrices, unannounced platforms should not show internal technical statuses like `"Hidden"`.
  * **Proposal:** Ensure unannounced platforms either remain completely unrendered (`hidden` attribute) or consistently display consumer-friendly copy such as `"On Roadmap"` or `"Planned"`.
* [ ] **Quick Scan Bullet Points on Product Cards**:
  * **Proposal:** Optionally supplement product card paragraphs with 3–4 concise bullet highlights (e.g. *Offline Transcription*, *Millisecond Lip-Sync*, *Dual Acoustic Engines*) for faster mobile scanability.

---

### Tier 2: Lightweight Technical SEO & Search Discovery
*Low effort passive enhancements — to be added in a single quick pass when convenient.*

* [ ] **Search Engine Indexing Files**:
  * Create `robots.txt` allowing standard search crawlers with a reference to the sitemap.
  * Generate `sitemap.xml` cataloging the studio hub (`/`), Trans-Title suite (`/trans-title/`), Echo Cleaner studio (`/echo-cleaner/`), VeloLoad (`/veloload/`), and all legal pages.
* [ ] **Social Graph & Open Graph Metadata (`og:image`)**:
  * Add dedicated `<meta property="og:image">` and Twitter card tags pointing to existing brand assets (`assets/branding/header-image.jpg`) so shared links on Discord, LinkedIn, X, and forums render rich preview cards.
* [ ] **Structured Data (JSON-LD)**:
  * Add lightweight `Organization` and `SoftwareApplication` schema markup to `index.html` to assist Google Search with rich studio snippet detection.

---

### Tier 3: Post-Launch Visual Marketing Assets
*Medium effort — strictly deferred until applications achieve public Google Play release and visual lock.*

* [ ] **VeloLoad Real Device Screenshots (Replaces Placeholders)**:
  * `assets/media/veloload/01-active-queue` … `06-settings` are labelled SVG placeholders (`.svg`, 1080×2280). Capture genuine device screenshots and drop them in with the same base names, then update `data-shot-src` / `data-lightbox-src` extensions and remove the "placeholder" wording from `veloload/index.html` and the hub card.
* [ ] **Short Product Demonstration Videos (30–60s)**:
  * Record short, high-frame-rate UI clips once UI layouts are frozen:
    * **Trans-Title:** 4-studio workflow showcase (Transcribe → Translate → Cross-Play Lip-Sync → Wave Player).
    * **Echo Cleaner:** Before/after real-time neural echo removal and voice clarity enhancement.
    * **VeloLoad:** Split-connection download racing to completion, then a magnet link resolving into a selective file pick.
  * Host lightweight WebM/MP4 clips or silent looping UI previews to avoid third-party video tracker bloat.
* [x] **Public Store Badges & Version Changelogs**:
  * **Done for Trans-Title (v1.0.21):** the enrollment widget now resolves to a direct **Get it on Google Play** install path, and the nav/hero CTAs link to the store listing.
  * Still open for Echo Cleaner (mid Closed Testing) and VeloLoad (queue) — replace their widgets with Play badges on production approval.

---

### Tier 4: Long-Term Portal Architecture Evolution
*High effort / conceptual — only to be considered if studio traffic or product count expands significantly.*

* [ ] **Dedicated Support Subpage (`/support/`)**:
  * If the homepage ever requires a strictly streamlined conversion focus, move the full ticket submission and tracking portal to a dedicated subpage (`/support/index.html`), leaving only a compact help link on the homepage.
* [ ] **Expanded Studio Craft & Philosophy Story**:
  * Enhance `#studio` with a concise engineering brief highlighting the philosophy of native 120Hz responsiveness, hardware-accelerated local DSP, and offline independence without adding unnecessary personal biography.

---

## 🚫 Explicitly Rejected Proposals (What NOT to Do)

* **NO Generic SaaS / Fintech Redesign:** Do not adopt generic crypto/fintech agency templates (giant morphing floating phones, neon glass gradients). Native Espresso has a distinct, mature on-device software identity that should be preserved.
* **NO Third-Party Redesign Engagements:** Do not hire external agencies or accept unsolicited freelance redesign pitches while core products are in closed testing.
* **NO Exposure of Internal Tech Specs:** Never mention underlying third-party engine or model names (e.g., Whisper, GGML, ONNX, FFmpeg, DeepFilterNet) in public marketing copy.
