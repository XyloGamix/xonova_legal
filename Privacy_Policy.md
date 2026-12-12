# Privacy Policy — Xonova: 3D Tic Tac Toe

**Effective Date:** December 12, 2026  
**Last Updated:** December 12, 2026  
**Application Name:** Xonova: 3D Tic Tac Toe (Launcher Name: `Xonova`)  
**Android Package / Application ID:** `com.playsphere.xonova`  
**Current Version:** `1.0.0` (`versionCode: 1`)  
**Publisher / Developer:** PlaySphere Studio  
**Privacy & Support Contact Email:** [allgames9e@gmail.com](mailto:allgames9e@gmail.com)

---

## 1. Introduction & Application Overview

Welcome to **Xonova: 3D Tic Tac Toe** ("Xonova", "the App", "we", "our", or "us"). Xonova is a fast, neon-obsidian 3D and 2D Tic Tac Toe arcade strategy game supporting Classic `3x3`, `6x6`, `9x9`, and `11x11` grids, **Infinity Mode**, **2-Player Pass-and-Play**, and an **Adaptive On-Device AI**.

We built Xonova following strict **Privacy by Design** and **Data Minimization** principles:
- **Local-First Gameplay:** Core game logic, AI decision-making, 3D rendering, and procedural sound effects execute locally on your device inside an isolated offline asset container (`https://appassets.androidplatform.net/index.html`).
- **No Mandatory Account Registration:** You can launch and play every game mode immediately without creating an account, verifying an email address, or signing in through social logins.
- **Transparent Cloud & Ad Integrations:** When your device is online, Xonova connects exclusively to our **Supabase** backend (for remote app configuration, optional AI leaderboard rankings, and pseudonymous session/abuse telemetry) and **Google AdMob** (to serve advertisements on Android).

By downloading, installing, accessing, or playing **Xonova: 3D Tic Tac Toe**, you acknowledge the practices described in this Privacy Policy. If you do not agree with this Privacy Policy, please do not use the App and uninstall it from your device.

---

## 2. Information We Do NOT Collect

Xonova does **not** ask for, collect, read, transmit, or sell:
- Real names, physical mailing addresses, or government-issued identification numbers.
- Email addresses, phone numbers, account passwords, or social media login tokens (Google Sign-In, Facebook Login, etc.).
- Payment details, credit/debit card numbers, bank accounts, or in-app purchase billing data (Xonova currently contains no in-app purchases).
- Precise GPS or fine/coarse location coordinates (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`).
- Camera feeds, photos, videos, external storage files, contacts/address books, SMS messages, or call logs.
- Microphone input or voice recordings (in-game sound effects are generated procedurally on-device via the Web Audio API; audio input is never accessed).
- Clipboard contents (the App never reads your clipboard; it only writes to the clipboard when you explicitly tap a **Copy** or **Share** action).
- Server-side generative AI prompts or cloud AI inference data (the game AI runs 100% locally in your device memory).

---

## 3. Information Stored Locally on Your Device

To provide fast startup, offline resilience, sound persistence, and local stats tracking, Xonova stores lightweight preferences and cache records inside your device's private application sandbox:

### A. Android Native Storage (`SharedPreferences: xonova_supabase_prefs`)
- `device_id`: A cached pseudonymous device identifier (`android-<ANDROID_ID>` or fallback `android-<UUID>`) used to associate anonymous session counts and optional leaderboard entries consistently on your device.
- `cached_ads_config_json`: Locally cached advertisement configuration (banner placement, cooldown timers, and enabled ad formats) fetched from our backend for fast startup.
- `cached_user_state_json`: Locally cached remote status flags (`ads_enabled`, `is_blocked`, `is_tester`, session counts) from your previous verified session.

### B. WebView / Browser Sandbox Storage (`localStorage`)
- `neon-xo-sound-muted`: Stores your Sound Effects toggle (`true` / `false`).
- `xonova_player_name_v1`: Stores your customizable leaderboard display nickname (defaults to an anonymous tag such as `Player #XXXX`, editable up to 24 characters).
- `xonova_best_stats_v1`: Locally caches your cumulative AI score, highest win streak (`levelReached`), and AI win count (`starsCount`).
- `xonova_bootstrap_cache_v1`: Locally caches remote app rules (`How to Play`, `Privacy Policy`, maintenance notices, and Play Store links) so help dialogs and settings remain accessible offline.
- `xonova_device_id_v1`: Used only when playing via a standalone web browser to store a randomly generated UUID (`crypto.randomUUID()`). On Android, the native bridge supplies the pseudonymous Android identifier instead.

> **Android Auto-Backup Note:** In [`AndroidManifest.xml`](android/app/src/main/AndroidManifest.xml), `android:allowBackup="true"` is enabled so standard Android OS backups may preserve your local sandbox preferences across app reinstalls or device transfers according to your Google Account backup settings.

---

## 4. Pseudonymous Backend & Leaderboard Data (Supabase)

When your device has an active internet connection, Xonova communicates over encrypted HTTPS (`TLS`) with our backend hosted on **Supabase** (`https://jxdggjiuhocssbdyhldj.supabase.co`).

### A. Anonymous Device Telemetry & Moderation (`public.app_users`)
To maintain app stability, enforce version/maintenance gates, prevent automated abuse, and apply remote ad controls, the App synchronizes:

| Data Field | Exact Source / Value | Purpose |
| :--- | :--- | :--- |
| `app_id` | `"com.playsphere.xonova"` | Identifies the app within our multi-game backend. |
| `device_id` | `"android-<ANDROID_ID>"` (or random UUID if unavailable / on web) | Pseudonymous device key (not your name, email, IMEI, or hardware serial). |
| `anonymous_tag` | `"Player #XXXX"` (last 4 characters of `device_id`) | Non-identifying display tag. |
| `app_version` | `"1.0.0"` | Verifies minimum supported version & update prompts. |
| `platform` | `"Android"` or `"Web"` | Platform compatibility & ad behavior handling. |
| `device_model` | `"<Manufacturer> <Model>"` on Android (up to 96 chars); truncated browser User-Agent on Web | Hardware diagnostics and performance compatibility. |
| `total_sessions` | Integer launch counter | Tracks aggregate app opens across sessions. |
| `total_playtime_minutes` | Integer foreground minutes synced on app pause (only increments once >= 1 minute has elapsed) | Aggregate engagement telemetry. |
| `ads_enabled`, `is_blocked`, `is_tester`, `status`, `last_active_at` | Remote status flags & UTC timestamp | Enables remote abuse blocking, test-mode toggling, and per-device ad disablement. |

### B. Global AI Leaderboard (`public.app_leaderboard`)
Leaderboard synchronization is triggered **after completing rounds against the AI** or when you **explicitly save your display nickname** in the Leaderboard modal:

| Data Field | Content | Visibility |
| :--- | :--- | :--- |
| `device_id` | Pseudonymous device identifier | Internal unique conflict key; never displayed as your name unless using default tag `Player #XXXX`. |
| `player_name` | User-chosen nickname (max 24 chars, default `Player #XXXX`) | **Publicly visible** to other players in the in-game Top 20 Global Leaderboard. |
| `score` | Cumulative points earned from AI victories | **Publicly visible** in Top 20 rankings. |
| `level_reached` | Highest win streak achieved | **Publicly visible** in Top 20 rankings. |
| `stars_count` | Total AI rounds won | **Publicly visible** in Top 20 rankings. |
| `updated_at` | UTC timestamp of last sync | Used strictly for tie-break ordering. |

> **Important Public Display Notice:** Please **do not enter your real full name, email address, phone number, social media handle, or other personally identifiable information** as your Leaderboard `player_name`, because top scores and player nicknames are visible to other Xonova players viewing the Global Leaderboard.

### C. Read-Only Remote Configuration Tables
On launch and foreground resume, the App fetches read-only configuration from `apps`, `app_ads_config`, `app_policies`, and `app_parameters` to check:
- Maintenance mode announcements and forced-update prompts (`min_required_version` vs installed version).
- Dynamic UI menu visibility (`How to Play`, `Share`, `Feedback`, `Rate Us`, `Privacy Policy`).
- Advertisement controls (master ad switch, banner position, cooldowns, round frequencies, test vs production unit flags).

---

## 5. Advertising & Third-Party SDKs (Google AdMob)

To keep **Xonova: 3D Tic Tac Toe** free to download and play, the Android application integrates the official **Google Mobile Ads SDK (`com.google.android.gms:play-services-ads:24.9.0`)** using **AdMob App ID `ca-app-pub-8899319406229846~3415547424`**.

### A. Ad Formats Implemented
1. **Anchored Adaptive Banner Ads:** Displayed in a dedicated native container above or below the game viewport so ads never cover gameplay tiles or interactive dock controls.
2. **App Open Ads:** May display when launching the app or returning from the background, governed by configurable cold-start timeouts and resume cooldown intervals.
3. **Interstitial Ads:** Full-screen ads displayed only at natural breaks after completed rounds according to configured round-frequency limits (during which game audio automatically mutes).
4. **Rewarded Ads:** Optional, user-initiated ad format supported by the native bridge to unlock optional in-game rewards when enabled.

### B. Data Processed by Google AdMob & Google Play Services
When ads are enabled and your device is online, Google LLC (and its certified ad technology partners) may automatically collect and process:
- **Google Advertising ID (AAID):** Accessed via the Android Advertising ID permission (`com.google.android.gms.permission.AD_ID`), resettable or deletable by you at any time in Android Settings.
- **IP Address & Coarse Location:** Used to determine approximate country/region/language for ad localization, regulatory compliance (GDPR/CCPA), and invalid-traffic filtering (we never collect precise GPS location).
- **Device & Network Signals:** Device model, OS version, screen dimensions, network type, SDK version, and language settings.
- **Ad Performance & Anti-Fraud Events:** Ad requests, impressions, viewability signals, taps, rewarded completion callbacks, app launch latency, and crash/ANR diagnostics.

Depending on your jurisdiction, device privacy settings, and AdMob consent configuration, ads served may be **personalized** (interest-based) or **non-personalized** (contextual/limited).

### C. Third-Party Links & Policies
We encourage you to review the privacy documentation of our infrastructure and advertising providers:
- **Google Privacy Policy:** [https://policies.google.com/privacy](https://policies.google.com/privacy)
- **Google Advertising & Partner Sites:** [https://policies.google.com/technologies/partner-sites](https://policies.google.com/technologies/partner-sites)
- **Google Ad Settings:** [https://adssettings.google.com](https://adssettings.google.com)
- **Supabase Privacy Policy:** [https://supabase.com/privacy](https://supabase.com/privacy)

---

## 6. Device Permissions & Hardware Capabilities

Xonova requests only the minimal Android permissions strictly required to operate:

| Android Permission | Declared Via | Why It Is Needed | Data Collected |
| :--- | :--- | :--- | :--- |
| `android.permission.INTERNET` | `AndroidManifest.xml` | Connects to Supabase (remote config & leaderboard) and Google AdMob (load ads). | Network requests over HTTPS. |
| `android.permission.ACCESS_NETWORK_STATE` | `AndroidManifest.xml` | Allows Google Mobile Ads SDK to inspect connectivity before requesting ads. | Network state only (on-device check). |
| `android.permission.VIBRATE` | `AndroidManifest.xml` | Powers subtle tactile haptic feedback via `navigator.vibrate()` on tile moves & wins. | **None** — purely local motor feedback. |
| `com.google.android.gms.permission.AD_ID` | Merged by `play-services-ads` SDK | Allows Google AdMob to read Android Advertising ID for ad serving, attribution & frequency capping (respects user opt-out/deletion). | AAID processed by Google Mobile Ads SDK. |

### User-Initiated Device Features
- **Tactile Haptics & Procedural Web Audio:** Used locally on your device during gameplay (`AudioContext` + `navigator.vibrate`).
- **System Share Sheet (`Intent.ACTION_SEND` / Web Share API):** Triggered strictly when you tap **Share** to send an invite message through an app you select.
- **Feedback Email Link (`mailto:`):** Triggered strictly when you tap **Feedback** inside Settings, opening your chosen email app addressed to our support contact.
- **Clipboard Copy (`navigator.clipboard.writeText`):** Executed strictly when you tap **Copy** next to your Device ID in Settings (or as a Share fallback if Web Share is unavailable). Xonova never reads clipboard contents.
- **External Links (`https://` / `http://` / `market:`):** Opening Google Play (`Rate Us` / `Update`) or an external privacy URL hands off to Android's external browser/Play Store rather than loading external websites inside the game WebView.

---

## 7. Google Play Console Data Safety Overview

To help you verify how Xonova handles data in alignment with **Google Play's Data Safety standards**:

| Data Category | Play Data Type | Collected / Processed | Shared with Third Parties | Purpose | Ephemeral / Deletion |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **App Activity** | Game scores, win streaks, rounds won, session count, foreground playtime minutes | Yes (Supabase) | No (first-party backend only; nicknames public on leaderboard) | App functionality (Leaderboard), Analytics, Fraud/Abuse prevention | Deletable upon email request to `allgames9e@gmail.com`. |
| **App Activity** | Ad views, clicks & reward verification | Yes (via Google AdMob SDK) | Yes (Google LLC / Ad Partners) | Advertising or marketing, Fraud prevention | Managed per Google retention policies. |
| **App Info & Performance** | Crash logs & ad SDK diagnostics | Yes (via Google AdMob SDK) | Yes (Google LLC) | Analytics, App stability & anti-fraud | Managed per Google retention policies. |
| **Device or Other IDs** | Pseudonymous `device_id` (`ANDROID_ID` / UUID), device model | Yes (Supabase) | No | App functionality, Security, Analytics & Account/Access moderation | Deletable upon email request to `allgames9e@gmail.com`. |
| **Device or Other IDs** | Google Advertising ID (AAID) | Yes (via Google AdMob SDK) | Yes (Google LLC / Ad Partners) | Advertising, Measurement, Frequency capping | User can reset/delete AAID anytime in Android Settings. |

- **Encryption in Transit:** Yes — all network communications with Supabase (`*.supabase.co`) and Google AdMob use **HTTPS / TLS** encryption.
- **Personal Financial, Health, Location (GPS), Messages, Photos/Audio/Files, Contacts:** Not collected.

---

## 8. Data Security & WebView Isolation

We apply multiple technical safeguards to protect your gameplay environment:
1. **Isolated Local Asset Serving:** Game HTML, scripts, and 3D assets are bundled inside the APK and served strictly over `https://appassets.androidplatform.net/` via `WebResourceResponse`.
2. **Restricted File Access:** WebView file and content URI access are explicitly disabled (`allowFileAccess = false`, `allowContentAccess = false`), preventing local filesystem traversal.
3. **Strict Navigation Controls:** Any external URL (`http://`, `https://`, `mailto:`, `market:`) cannot remain inside the privileged game WebView and is routed externally via Android Intents.
4. **Encrypted Transport:** Remote API requests to Supabase require HTTPS and pass scoped publishable API credentials strictly for public game-client operations (`apps`, `app_policies`, `app_ads_config`, `app_parameters`, `app_users`, `app_leaderboard`).

While we follow industry-standard practices, no internet transmission or electronic storage system is 100% immune to risk. Please refrain from entering sensitive personal details anywhere in custom leaderboard nicknames.

---

## 9. Data Retention

- **Local Device Data (`localStorage` & `SharedPreferences`):** Remains stored on your device until you clear App Storage in Android Settings or uninstall the App.
- **Supabase Leaderboard & Session Records (`app_users` & `app_leaderboard`):** Retained while Xonova operates so your leaderboard scores, best win streaks, and remote moderation preferences remain functional, or until you submit a deletion request to **[allgames9e@gmail.com](mailto:allgames9e@gmail.com)**.
- **Google AdMob Telemetry:** Retained and automatically aggregated/anonymized by Google LLC in accordance with Google's official ad-log retention policies.

---

## 10. Children's Privacy (COPPA, GDPR-K & Minor Protections)

Xonova: 3D Tic Tac Toe is designed for general audiences and puzzle-strategy players.
- We comply with applicable children's privacy standards, including the **U.S. Children's Online Privacy Protection Act (COPPA)** and **GDPR-K**.
- We do **not** knowingly collect personal contact details (real names, emails, phone numbers, home addresses, photos, or precise locations) from children under the age of 13 (or the applicable age of digital consent in your country, such as 13–16 in the EEA/UK or under 18 without parental consent where required by local law such as India's DPDPA).
- Xonova has **no voice chat, text chat, direct messaging, or photo sharing**.
- We advise parents/guardians to encourage minors not to place real names or personal identifiers inside the optional **Leaderboard Name** input.
- If you are a parent or legal guardian and believe your child has entered personal information into a leaderboard nickname or wish to have all device records erased, email **[allgames9e@gmail.com](mailto:allgames9e@gmail.com)** immediately and we will remove the record promptly.

---

## 11. Your Privacy Choices & Step-by-Step Controls

You remain in full control of your device data and advertising preferences:

### 1. Opt Out of Personalized Ads / Delete Advertising ID (Android)
1. Open your Android **Settings**.
2. Go to **Google** → **All services** (or **Privacy** → **Ads** depending on your device manufacturer).
3. Tap **Ads**.
4. Choose **Delete advertising ID** (to remove your AAID entirely) or **Reset advertising ID** (to unlink prior ad history).
5. You can also manage personalized ad settings directly at [https://adssettings.google.com](https://adssettings.google.com).

### 2. Change or Anonymize Your Leaderboard Name
1. Open Xonova and tap the **Trophy** icon on the Title Screen (or **Leaderboard** in Pause menu).
2. Enter any non-identifying alias (e.g., `Player #1001`) and tap **Save**.

### 3. Clear All Local App Data
- **On Android:** Open `Settings > Apps > Xonova > Storage & cache > Clear storage` (or uninstall Xonova).
- **On Web Browser:** Clear site data / `localStorage` for the Xonova domain in your browser settings.

### 4. Request Server-Side Data Access or Deletion (Supabase Records)
Because Xonova does not use email accounts, we identify your server record using your pseudonymous **Device ID**:
1. Open Xonova → tap **Settings** → scroll to the **Device ID** card → tap **Copy**.
2. Email **[allgames9e@gmail.com](mailto:allgames9e@gmail.com)** with the subject line **`Xonova Data Deletion Request`** (or `Data Access Request`) and paste your copied **Device ID** (e.g., `android-...`).
3. We will verify and permanently delete your `app_users` and `app_leaderboard` records from Supabase within **7–14 business days** (and always within statutory timelines).

---

## 12. Regional Privacy Rights (GDPR, UK GDPR, CCPA/CPRA & India DPDPA)

Depending on where you live, you may have specific legal rights:
- **EEA & UK Residents (GDPR / UK GDPR):** Right to access, rectify, erase ("right to be forgotten"), restrict processing, data portability, and object to processing based on legitimate interests (for diagnostics, fraud prevention, and non-personalized/consented ad delivery).
- **California Residents (CCPA / CPRA):** Right to know categories of data collected, right to request deletion, right to non-discrimination, and right to opt out of "sharing" for cross-context behavioral advertising (we do **not** sell your personal information for money; you may opt out of ad personalization by resetting/deleting your Android Advertising ID).
- **Residents of India (Digital Personal Data Protection Act — DPDPA):** Right to access information about personal/device data processing, right to correction and erasure of stored leaderboard/device entries, and right to grievance redressal through our designated contact email below.

To exercise any of these rights, contact **[allgames9e@gmail.com](mailto:allgames9e@gmail.com)** with your **Device ID**.

---

## 13. Updates to This Privacy Policy

We may update this Privacy Policy periodically to reflect new game features, Google Play policy changes, AdMob SDK updates, or legal requirements. When changes are made, we will update the **"Last Updated"** date at the top of this document and, where appropriate, update the in-app Privacy Policy notice. Continued use of Xonova after an update constitutes acceptance of the revised policy.

---

## 14. Contact Us & Grievance Redressal

If you have any questions, privacy inquiries, parental requests, bug reports, or data deletion requests regarding **Xonova: 3D Tic Tac Toe (`com.playsphere.xonova`)**, please contact:

- **Developer / Studio:** PlaySphere Studio
- **Application:** Xonova: 3D Tic Tac Toe (`com.playsphere.xonova`)
- **Email:** [allgames9e@gmail.com](mailto:allgames9e@gmail.com)
- **Expected Response Window:** Within 7 business days (statutory deletion requests fulfilled promptly)

---

*© 2026 PlaySphere Studio. All rights reserved.*
