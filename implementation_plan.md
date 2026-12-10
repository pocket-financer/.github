# Revamping Pocket Financer: Global & Indian Multi-Channel Alert + Apple Pay Architecture

## Codebase Ownership & Craft Mandate

For the execution of this plan, **the coding agent acts as the end-to-end owner of all three repositories** ([`pocket-financer-intelligence`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/AGENTS.md), [`pocket-financer-android`](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/AGENTS.md), and [`pocket-financer-ios`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/AGENTS.md)) with full responsibility for architectural coherence, UX polish, data migration safety, and **closing every small operational loop**—not merely wiring happy paths:

1. **Preserve & Extend Radical Processing Transparency:** Keep every transparency surface that makes Pocket Financer special (`LiveEngineInspectorSheet` real-time decoded token stream on Android and stage progression on iOS, `"What Happened"` / `AlertProcessingDetailView` decision-trace timelines, hash-chained revisions, body-free tombstones on non-transactions, Android stage progress notifications, and iOS Live Activities / Dynamic Island via [`SyncLiveActivityManager.swift`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Services/SyncLiveActivityManager.swift))—extending them cleanly to cover **App Notifications**, **Apple Wallet taps**, and **Bank SMS**.
2. **Close Every Unfinished Background & Notification Loop:**
   - **Android Model Download System Notification (All Entry Points):** Right now, [`SettingsViewModel.kt`](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/app/src/main/java/com/pocketfinancer/ui/settings/SettingsViewModel.kt#L390-L453) launches `modelDownloader.download(...)` inside `viewModelScope`, meaning manual downloads from Settings show no system progress notification and die if the ViewModel clears. We will unify **all** model downloads (`ONBOARDING`, `SETTINGS`, `UPGRADE`) behind a dedicated foreground `ModelDownloadService` posting live `%`, `MB / Total MB`, `MB/s`, `ETA`, and an inline **`Cancel`** action to a dedicated notification channel, surviving backgrounding and auto-loading safely on completion.
   - **Self-Notification Loop Immunity:** `FinancialNotificationListenerService` ignores `sbn.packageName == context.packageName` at entry so Pocket Financer's own download, parsing, and daily-sync notifications can never feed back into the ingestion pipeline.
   - **Global Zero-SMS Health State:** Completely decouple app readiness, Home status banners, and `Sync` controls from assuming SMS is used—when a global user leaves `Bank SMS` disabled, `READ_SMS` / `RECEIVE_SMS` are never requested, `SmsReceiver` stays inert, and zero `"Missing SMS permission"` warnings ever appear.

---

## Goal Description

Indian banks have stopped sending transactional SMS alerts for low-value UPI payments (`< ₹500`), while global users (US, UK, EU, Canada, Australia, Singapore) receive transaction confirmations primarily via **app push notifications** (Google Wallet, Samsung Wallet, neobanks, traditional bank apps, P2P apps) and **Apple Pay** rather than SMS.

This two-stage plan revamps Pocket Financer from an India-only SMS tracker (`pocketfinancer.sms-pipeline/1`) into a **global + Indian, 100% on-device financial tracker (`pocketfinancer.alert-pipeline/2`)**:

- **Stage 1 (Core Multi-Channel Revamp, UX Alignment & Both Native Apps):**
  - **`Merchant` → `Counterparty` System-Wide Unification:** Align Android and iOS UI, domain models, search, Monthly Statement, and the 4-Field Tap-Word Grounded Editor with `pocket-financer-intelligence`'s canonical `Counterparty` terminology (accurately representing P2P transfers, salaries, refunds, and merchants alike).
  - **Automatic Account Creation & Payment-App Account Fallback:** Remove the friction gate that forced every newly encountered account number into `Needs Review`. Auto-create accounts when grounded digits/VPAs appear (`HDFC ··4821`, `Visa ··1234`), and when a notification omits digits (such as 1:1 neobanks like `Monzo` or Indian UPI apps like `Google Pay` / `PhonePe`), record the **source app directly in the `Account` slot** (`Account = "Monzo"` or `Account = "Google Pay"`), automatically upgrading a generic payment-app account (`"Google Pay"`) to the exact bank/card account (`"HDFC ··4821"`) whenever a companion bank SMS/push/email alert pairs with it.
  - **Preserve the 4-Field Tap-Word Grounded Editor ("the puzzle"):** Keep the exact `2×2` word-tapping Review & Edit flow (`Counterparty`, `Amount`, `Direction` + `Debit | Credit` switch, `Account`), adapted seamlessly for notifications by including `[<App Name>]` in the tappable evidence text so every field—including `Account`—remains word-selectable.
  - **4-Signal Variable-Delay Cross-Source Deduplication:** Handle companion alerts (e.g., `Google Wallet + Bank Push` abroad, `Apple Pay + Bank Push/SMS`, or `GPay + Bank SMS/Email` in India) whether they arrive **2 seconds apart or 12+ hours apart** without blind fixed-timer false merges.
  - **Android & iOS Native Implementations:** Add `:notifications` (`NotificationListenerService`) alongside optional disable-able `:sms` + `Qwen3-0.6B Q4_K_M` (~385 MB) on Android; add deterministic `ImportWalletTransactionIntent` (Apple Pay NFC taps) + iOS 26 `Notification` Shortcut support on Apple Foundation Models on iOS.
- **Stage 2 (Deep Global Notification Dataset Research & Custom Tiny SLM Fine-Tuning):**
  - Catalog notification formats & hard negatives across 40+ Indian and global financial apps, build a template-disjoint & unseen-app-holdout synthetic corpus (+ local encrypted real-trace sanity check), and run QLoRA fine-tuning in `pocket-financer-intelligence` for a compact ~200–380 MB GGUF model.

---

## User Review Required

> [!IMPORTANT]
> **Key Product & Architecture Decisions Locked In**
> 1. **`Counterparty` & `Account` Semantics:** `Merchant` is renamed to **`Counterparty`** across every screen, receipt, filter, and editor on Android and iOS. Digit-less app notifications auto-save with the source app in the **`Account`** field (e.g., `Account: Monzo` or `Account: Google Pay`), never under `Counterparty`. If a companion bank alert with digits (`XX4821`) pairs with a `payment_app` (`Google Pay`) transaction, `Account` upgrades automatically to `HDFC ··4821` while retaining both raw alerts in the receipt's Local Evidence section.
> 2. **Auto-Create Accounts (No Forced Review for New Accounts):** Valid `posted` alerts automatically create new `Account` + `AccountAlias` records on first sight. Alerts only enter `Needs Review` on genuine model uncertainty (`abstain`), malformed/ungrounded extraction, same-source duplicate suspicion, or ambiguous multi-hour delayed cross-source collisions.
> 3. **4-Field Tap-Word Grounded Editor Retained:** The existing `2×2` tap-word grounded Review & Edit flow (`Counterparty`, `Amount`, `Direction`, `Account`) stays intact for both SMS and Notifications.
> 4. **Completely Disable-able SMS Channel:** `Bank SMS` can be turned completely **OFF** (the default for non-India locales, and toggleable anytime in Onboarding & Settings). When off, the app runs 100% on App Notifications (plus Apple Pay on iOS) with zero SMS permissions or SMS UI banners.

Please note one migration boundary across all three repositories:

> [!WARNING]
> **Contract & Database Migration Boundary (`sms-pipeline/1` → `alert-pipeline/2`)**
> Syncing `pocketfinancer.alert-pipeline/2` updates SHA-256 digests in [`release-manifest.json`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/release-manifest.json). All historical transactions and operations settled under `pocketfinancer.sms-pipeline/1` remain untouched in **Room v10** (Android) and **PocketFinancerSchemaV8** (iOS), preserving full schema migration test pass rates (`V1..V8` on iOS, `v1..v10` on Android).

---

## Architecture Overview

### Multi-Channel Single-Alert SLM Pipeline & Cross-Source Merger

Each incoming SMS or Notification runs **independently through one unified single-alert SLM prompt** (never waiting to stitch two alerts into one prompt). Apple Pay NFC taps bypass the SLM via structured Wallet fields. Cross-source pairing runs deterministically in the persistence store whenever a transaction settles.

```mermaid
flowchart TD
    subgraph Intake["Independent Opt-In Intake Channels"]
        N1["Android NotificationListenerService (Primary Global + India)"]
        S1["Android SMS Receiver/Reader (Optional Toggle — Off for Global)"]
        I1["iOS 26 Shortcuts Notification Trigger (Global + India Apps)"]
        I2["iOS Shortcuts Apple Wallet Transaction Trigger (Apple Pay NFC)"]
        I3["iOS Shortcuts Message Trigger (Optional SMS)"]
        M1["Manual + Entry Sheet (Cash / Edge Cases)"]
    end

    N1 --> ENV["Canonical Single-Alert Text ('[Google Pay]\nPaid ₹650 to Swiggy' or raw SMS)"]
    S1 --> ENV
    I1 --> ENV
    I3 --> ENV

    ENV --> PRE["1. Fail-Open Alert Prefilter (alert-prefilter/2)"]
    PRE -->|"exclude (OTP, promo, summary, OS-redacted)"| T1["tombstoned_excluded (body erased)"]
    PRE -->|"pass"| ANA["2. Deterministic Structural Analyzer (UTR, embedded time, currency/risk cues)"]
    ANA --> SLM["3. Single-Alert Local SLM (llama.cpp GGUF on Android / Apple FM on iOS)"]
    SLM --> VAL["4. Strict JSON + Unicode-Scalar Grounding + Global Money Parser"]

    VAL -->|"valid none"| T2["tombstoned_none (body erased)"]
    VAL -->|"abstain / invalid / runtime error"| REV["Needs Review (4-Field Tap-Word Grounded Editor)"]
    VAL -->|"valid posted (account span optional)"| DEDUP["5. Auto-Account Resolution + 4-Signal Cross-Source Merger"]

    I2 --> WAL["Deterministic Wallet Parser (Amount + Counterparty + Card Name)"]
    WAL --> DEDUP

    DEDUP -->|"Confident cross-source match"| MERGE["Merge Into Single Txn (Upgrade Account + Attach Linked Evidence)"]
    DEDUP -->|"Ambiguous multi-hour match"| REV_DUP["Needs Review (1-Tap Merge vs Separate + Tap-Word Editor)"]
    DEDUP -->|"Distinct new transaction"| SAVE["Atomic Save to Ledger (Auto-Create Account if New)"]
    M1 --> SAVE
```

### 4-Signal Cross-Source Deduplication (Handling `2 Seconds` to `24+ Hours` Delay)

Because time gaps between a Wallet/UPI notification and a Bank SMS, Bank App push, or Email alert can range from **2 seconds** to **several hours** (carrier lag, airplane mode, background email fetch), deduplication relies on **evidence strength** rather than a single rigid clock window:

```mermaid
flowchart TD
    IN["Incoming Valid Posted Event (Channel C1)"] --> SAME{"Same source connector & app as prior?"}
    SAME -->|"Yes (within 5 min, identical fields)"| REV_SAME["Needs Review (duplicate_possible — never silently drop same-source)"]
    SAME -->|"No (Cross-Channel: Wallet/UPI vs Bank Push vs SMS vs Email)"| SLOT{"Candidate prior txn (exact amount + currency + direction) has open slot for C1?"}
    SLOT -->|"No candidate or C1 slot already filled"| NEW["Persist as Distinct New Transaction"]
    SLOT -->|"Candidate found"| UTR{"Signal 1: Both carry 12-digit UTR / Ref ID?"}
    UTR -->|"Same UTR (up to 7 days apart)"| MERGE["Auto-Merge & Enrich Account/Counterparty"]
    UTR -->|"Different UTRs"| NEW
    UTR -->|"UTR only on one or neither"| EMB{"Signal 2: Embedded timestamp in delayed SMS/Email text?"}
    EMB -->|"Embedded event time within ±5 min of prior txn (up to 48h delivery lag)"| MERGE
    EMB -->|"No embedded time"| GAP{"Delivery time gap?"}
    GAP -->|"Signal 3: ≤ 5 minutes & compatible account"| MERGE
    GAP -->|"Signal 4a: 5 min – 24h & Counterparty tokens match & compatible account"| MERGE
    GAP -->|"Signal 4b: 5 min – 6h & Counterparty differs/missing"| ASK["Needs Review: 1-Tap 'Merge With Earlier' vs 'Keep Separate'"]
    GAP -->|"> 6h without UTR, embedded time, or counterparty match"| NEW
```

---

## Operational Nuances, Lifecycle & Edge-Case Loops (Mandatory Checklist)

Because this revamp touches background services, OS notification hooks, encrypted storage lifecycles, and multi-channel state transitions across both platforms, implementation **must explicitly close every one of these system nuances**:

1. **Self-Notification Infinite-Loop Prevention (Both Android & iOS):**
   - **Android:** `FinancialNotificationListenerService` drops `sbn.packageName == context.packageName` at entry so Pocket Financer's own model-download, stage-progress, and daily-sync notifications never enter ingestion.
   - **iOS:** [`DailySyncNotificationManager.swift`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Services/DailySyncNotificationManager.swift#L90-L115) posts local outcome banners (`"Transaction saved"`). If an iOS 26 user accidentally configures a Shortcuts `Notification` trigger including Pocket Financer, [`ImportTransactionAlertIntent.swift`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Intents/ImportTransactionAlertIntent.swift) immediately rejects `sourceApplication` matching `"Pocket Financer"` or the app's bundle identifier.
2. **`Erase All Local Financial Data` vs. Live `NotificationListenerService` Race:**
   - On Android, [`LocalFinancialEraseBoundary.kt`](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/app/src/main/java/com/pocketfinancer/ui/settings/LocalFinancialEraseBoundary.kt) wipes Room inside a non-cancellable critical section, while an OS-bound `NotificationListenerService` stays alive in the process. `FinancialNotificationListenerService` must check the durable erase-in-progress marker / `deletionEpoch` fence before admitting any notification so a push arriving mid-wipe cannot recreate an `Account` or insert an orphan source row.
3. **Deleted Merged Transactions Must Never Resurrect on 7-Day Resync:**
   - When a user deletes a transaction that merged two sources (e.g. `Google Pay Notification` + `HDFC Bank SMS`), **every linked `sourceId`** in `transaction_linked_sources` / `TransactionLinkedAlert` must be marked deleted/tombstoned—otherwise tapping Android's 7-day `Sync` scan would re-read the secondary SMS from Telephony and resurrect the deleted transaction.
4. **Human Edits Beat Late Background Enrichment:**
   - If the user has already manually edited a transaction (`isEdited == true`, e.g., renamed `Counterparty` or explicitly assigned an `Account`), a delayed companion SMS/email arriving hours later still attaches its local evidence card to prevent a duplicate row, **but never overwrites user-edited `Counterparty` or user-chosen specific `Account` fields** (enforced via optimistic `currentRevisionId` checks).
5. **Android `Sync` Button & Active Shade Harvesting When SMS Is Disabled:**
   - Currently, the header `Sync` button triggers a 7-day SMS `ContentProvider` scan (requiring `READ_SMS`). When `Bank SMS` is disabled (Global Mode), `Sync` instead harvests any currently visible allowlisted notifications sitting in the shade via `NotificationListenerService.getActiveNotifications()` and drains any queued `Daily Prompt` candidates—zero SMS permissions touched. Also run `getActiveNotifications()` once immediately when the user first grants Notification Access so alerts already in their shade are captured on the spot.
6. **Processing Mode Parity (`Instant` vs. `Daily Prompt`) & Airplane-Mode Burst Coalescing:**
   - Notifications on Android respect `Instant` vs. `Daily Prompt` ([`SmsParserWorker.kt`](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/pipeline/src/main/java/com/pocketfinancer/pipeline/SmsParserWorker.kt)) identically to SMS: in `Daily Prompt` mode, `FinancialNotificationListenerService` commits encrypted admission in `<20 ms` without loading the GGUF model into RAM, deferring SLM inference until the scheduled daily batch.
   - When waking from Airplane Mode / overnight Wi-Fi reconnect (15–30 notifications arriving in 1 second), run allowlist + in-place debounce + `alert-prefilter/2` **before** acquiring an `SlmRuntime` lease so promos/summaries tombstone in `<5 ms` with zero model load, and drain remaining eligible alerts sequentially under **one shared `SlmRuntime` lease** (reusing the prefix KV cache and updating a single `Syncing 1 of N alerts…` notification / iOS `SyncProgressLiveActivity` Dynamic Island progress bar).
7. **Before-First-Unlock (`BFU`) & Reboot / App-Update Listener Recovery:**
   - **Android:** Keep `FinancialNotificationListenerService` `directBootAware="false"` so Android does not deliver notifications before first user unlock when Keystore-backed SQLCipher keys in [`AppDatabase.kt`](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/data/src/main/java/com/pocketfinancer/data/db/AppDatabase.kt#L84-L102) are still locked. Register a `MY_PACKAGE_REPLACED` / app-startup health check calling `requestRebind(ComponentName)` so MIUI/OneUI/ColorOS don't silently drop notification binding after an APK update.
   - **iOS:** Before first unlock after reboot (`NSFileProtectionCompleteUntilFirstUserAuthentication`), `ImportWalletTransactionIntent` and `ImportTransactionAlertIntent` fail closed with `localStoreUnavailable` without creating empty store files.
8. **Model Download Resilience, Disk Headroom & Atomic Rollback (Android):**
   - Unify `ONBOARDING`, `SETTINGS`, and `UPGRADE` downloads behind foreground `ModelDownloadService` with live notification `% / MB / speed / ETA / Cancel`, **preflight `StatFs` free-space verification** (`requiredBytes + 250 MB` headroom so `.part` files never starve SQLite of disk space), seamless HTTP `Range` resume across network switches, graceful `POST_NOTIFICATIONS`-denied fallback, and automatic rollback to the prior working GGUF pin if a new model fails native load.
9. **Dual-Currency FX Notifications & Multi-Currency Ledger Isolation:**
   - International cards and neobanks (Revolut, Monzo, Wise, travel credit cards) frequently post dual-currency alerts (`"Spent $20.00 (approx ₹1,710.40)"` or `"£10.00 / €11.85"`). Explicitly instruct the SLM in `alert-extractor/2` prompts (backed by golden vectors) to select **only the single primary billed amount span** so [`extractor.py`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/src/pocketfinancer_sms/extractor.py#L829-L831) (`len(numbers) == 1`) never trips on dual-currency lines. Ensure `CashFlowHeatmapCard` and `MonthlyStatementSheet` surface the currency switcher pill automatically whenever `> 1` currency exists, never summing raw minor units across currencies.
10. **Lock-Screen Financial Privacy Across Progress Notifications & Live Activities:**
    - System progress banners (Android `AlertNotificationHelper`, iOS [`DailySyncNotificationManager.swift`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Services/DailySyncNotificationManager.swift) and [`SyncProgressLiveActivity.swift`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancerWidgets/SyncProgressLiveActivity.swift)) must never print extracted currency amounts, account suffixes, or counterparty names on a locked screen (`"Transaction saved locally"` / `"Processing 1 of 2 alerts"`).

---

## Proposed Changes

### Stage 1A: `pocket-financer-intelligence` — `alert-pipeline/2` Contracts, Global Money, Auto-Account & 4-Signal Merger

#### [MODIFY] [sms-extractor-input.schema.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/schemas/sms-extractor-input.schema.json) & [sms-extractor.schema.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/schemas/sms-extractor.schema.json)
- Bump contracts to `pocketfinancer.alert-extractor-input/2` and `pocketfinancer.alert-extractor/2`.
- Canonicalize `message` as a single UTF-8 string so **every token—including the source app header—has exact zero-based Unicode-scalar offsets** for both SLM grounding and the 4-Field Tap-Word Grounded Editor:
  - Plain SMS: raw SMS body unchanged (`"Rs. 650.00 debited from A/c XX4821 to Swiggy"`).
  - App / Email Notification:
    ```text
    [Google Pay]
    Paid ₹40 to Sharma Tea
    ```
    or with distinct notification title and body:
    ```text
    [Google Wallet]
    Starbucks
    $5.75 · Visa ••1234
    ```
- Add metadata properties on `alert-extractor-input/2`: `source_channel` (`"sms" | "app_notification" | "email_notification"`), `source_app_id` (package/bundle ID or `null`), and `source_app_display_name` (e.g. `"Google Pay"`, `"Monzo"`).
- Make `account` nullable on `posted` in `alert-extractor/2` (`oneOf: [{"$ref": "#/$defs/account"}, {"type": "null"}]`), and update [`apple-fm-flat.schema.json`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/schemas/apple-fm-flat.schema.json) (`pocketfinancer.apple-fm-flat/2`) so empty `account*` flat strings project cleanly to `"account": null`.

#### [MODIFY] [persistence-policy.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/profiles/persistence-policy.json) & [account-resolution.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/profiles/account-resolution.json)
- Update `pocketfinancer.persistence-policy/2` for friction-free auto-account creation:
  ```json
  {
    "contract": "pocketfinancer.persistence-policy/2",
    "requires_unique_existing_account": false,
    "allows_automatic_account_creation": true,
    "allows_source_app_account_fallback": true,
    "same_source_duplicate_window_ms": 300000,
    "cross_source_tight_window_ms": 300000,
    "cross_source_extended_window_ms": 86400000,
    "cross_source_ambiguous_review_window_ms": 21600000,
    "cross_source_utr_window_ms": 604800000
  }
  ```
- Define `AccountKind` hierarchy in `pocketfinancer.account-resolution-profile/2`:
  - `bank_account` / `card` / `vpa` (**Specific Instrument** — created/matched from grounded `suffix:4821` or `vpa:user@bank`, or `wallet_pass:chase sapphire`)
  - `payment_app` (**App-Level Account / Hub** — created/matched from `app:com.google.android.apps.nbu.paisa.user` → display name `"Google Pay"`, or `app:co.uk.getmondo` → display name `"Monzo"` when an alert carries no card/account suffix).
  - **Upgrade Precedence Rule:** `bank_account | card > wallet_pass > payment_app`. When a `payment_app` transaction (`Account = "Google Pay"`) merges with a companion bank SMS/push/email carrying `suffix:4821`, its `Account` upgrades automatically to `"HDFC ··4821"` (`bank_account` / `card`). For 1:1 neobanks (`"Monzo"`), no separate bank SMS exists, so `Account = "Monzo"` stays as the permanent, accurate account!

#### [MODIFY] [currency.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/profiles/currency.json), [currency.py](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/src/pocketfinancer_sms/currency.py), & [core-en.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/profiles/core-en.json)
- Expand `ISO_MINOR_UNITS` from 10 to 33+ global currencies (`AED, AUD, BRL, CAD, CHF, CNY, CZK, DKK, EUR, GBP, HKD, HUF, IDR, ILS, INR, JPY, KRW, MXN, MYR, NOK, NZD, PHP, PLN, RON, SAR, SEK, SGD, THB, TRY, TWD, USD, VND, ZAR`).
- Support European comma-decimals (`12,50 €`, `1.250,50 €`, `1 250,50`) alongside dot-decimals (`$1,250.50`, `₹1,25,000.00`) and regional currency prefixes (`S$`, `A$`, `C$`, `HK$`, `NZ$`, `R$`, `Fr.`).

#### [MODIFY] [prefilter.py](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/src/pocketfinancer_sms/prefilter.py), `analyzer.py`, & [extractor.py](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/src/pocketfinancer_sms/extractor.py)
- **`prefilter.py` (`alert-prefilter/2`):** Exclude Android 15/16 `"Sensitive notification content hidden"` placeholders (`os_sensitive_redacted`) and bare count-only group summaries (`"3 new notifications"`, `notification_group_summary`); make collect-request and completed-guard patterns currency-neutral (`$`, `€`, `£`, `₹`, ISO codes).
- **`analyzer.py` (`alert-analysis/3`):** Deterministically extract advisory `reference_ids` (12-digit UPI Ref / RRN / UTR, explicit `Ref No` / `Txn ID` tokens) and `embedded_timestamps` (`dd-MM-yy HH:mm:ss`, `dd MMM yyyy, hh:mm a`, ISO timestamps) for the 4-signal deduplicator—without ever letting the SLM invent timestamps.
- **`extractor.py`:** Allow `account = null` on `posted`; allow `[Google Wallet]` / `[Samsung Wallet]` / `[Apple Wallet]` header spans to ground `Direction.DEBIT` on verb-free tap banners (`Starbucks · $5.75 · Visa ••1234`) when no credit/refund/decline cue is present; allow `[<App Name>]` spans to ground `Account` when selected in the 4-Field Tap-Word Grounded Editor!

#### [NEW] `src/pocketfinancer_sms/reconciliation.py` & `configs/sms_processing/profiles/app-catalog.json`
- Implement pure, conformance-tested 4-signal `CrossSourceMerger` (`Signal 1: UTR`, `Signal 2: Embedded Timestamp`, `Signal 3: ≤5m Tight Window`, `Signal 4: 5m–24h Counterparty-Corroborated / 5m–6h Ambiguous Review`).
- Add `app-catalog.json` mapping 50+ known global & Indian package/bundle IDs to clean human display names (`com.google.android.apps.nbu.paisa.user` → `"Google Pay"`, `com.phonepe.app` → `"PhonePe"`, `com.google.android.apps.walletnfcrel` → `"Google Wallet"`, `co.uk.getmondo` → `"Monzo"`, `com.revolut.revolut` → `"Revolut"`, `com.chase.sig.android` → `"Chase"`, etc.) and app categories.
- Update [`prompts/sms-extractor.txt`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/prompts/sms-extractor.txt), `prompts/apple-fm-sms-extractor.txt`, `grammars/sms-extractor.gbnf`, [`sync_native_assets.py`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/scripts/sync_native_assets.py), and add `evaluations/global-alerts-v1.json` (300+ synthetic India + Global notification & SMS vectors).

---

### Stage 1B: `pocket-financer-android` — `:notifications`, Optional `:sms`, Closed Download/Progress Loops & `Counterparty` UX

#### [NEW] `:notifications` Module & [MODIFY] [settings.gradle.kts](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/settings.gradle.kts)
- Create `:notifications` with `FinancialNotificationListenerService`:
  - **Strict Self & Allowlist Gate:** Drops `sbn.packageName == context.packageName`, ongoing notifications, `FLAG_GROUP_SUMMARY` summary headers, and any package not enabled in `MonitoredAppsRepository`.
  - **Rich Payload Extraction & Coalescing:** Reads `EXTRA_TITLE` + `EXTRA_BIG_TEXT` (falling back to `EXTRA_TEXT`, and parsing `Notification.MessagingStyle` messages when needed); debounces in-place notification updates by `(packageName, sbn.key, contentHash)`; detects localized Android 15/16 `redacted_notification_message` via `Resources.getSystem()` and increments a health diagnostic counter in Settings.
  - **Play-Store-Safe App Discovery:** Uses `<queries>` with `ACTION_MAIN` + `CATEGORY_LAUNCHER` (**zero `QUERY_ALL_PACKAGES`**), auto-enabling installed apps matched in `app-catalog.json` on first grant while letting users toggle any installed app in Settings.
  - **OEM Listener Health & Rebind:** Monitors `NotificationManagerCompat.getEnabledListenerPackages` + active service binding (`requestRebind`) so OEM battery kills surface an inline recovery pill in Settings/Home.

#### [NEW] `ModelDownloadService.kt` & [MODIFY] [SettingsViewModel.kt](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/app/src/main/java/com/pocketfinancer/ui/settings/SettingsViewModel.kt) / [SmsNotificationHelper.kt](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/pipeline/src/main/java/com/pocketfinancer/pipeline/SmsNotificationHelper.kt)
- **Close the Model Download Notification Loop:**
  - Add `MODEL_DOWNLOAD_CHANNEL_ID = "slm_model_download_channel"` (`IMPORTANCE_LOW`) in `SmsNotificationHelper` (generalized to `AlertNotificationHelper`).
  - Route **all** model downloads—initial setup, `SettingsViewModel.downloadSelectedModel()`, and recommended upgrades—through foreground `ModelDownloadService` (`foregroundServiceType="dataSync"`), updating a system progress notification (`Downloading Qwen3-0.6B Q4_K_M · 42% (162 / 385 MB) · 18.4 MB/s · 12s left` + **`Cancel`** PendingIntent) throttled cleanly at ~500 ms intervals, and posting a terminal completion/error notification if the app is backgrounded.
- **Close the Multi-Channel Parsing Progress Loop:**
  - Generalize `SmsNotificationHelper`, `RootLiveEngineViewModel`, and `LiveEngineInspectorSheet` so live stage transitions and `llama.cpp` decoded token streams display provenance (`App Notification · Google Pay` vs `Bank SMS · AX-HDFCBK`) with zero duplicate cards across Home and Transactions.

#### [MODIFY] [SlmSelector.kt](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/hardware/src/main/java/com/pocketfinancer/hardware/SlmSelector.kt)
- Add `QWEN3_0_6B_Q4_K_M` (~`385 MB`, `minRamGb = 2.2f`) and promote to `DEFAULT_ONBOARDING_SLM` once validated on `global-alerts-v1`, cutting onboarding download nearly in half.

#### [MODIFY] [AppDatabase.kt](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/data/src/main/java/com/pocketfinancer/data/db/AppDatabase.kt) (`Room v9 → v10`), `:data`, & `:pipeline`
- Add `MIGRATION_9_10`:
  - Add `sourceChannel`, `sourceAppPackage`, `sourceAppDisplayName`, `sourceTitle` to `sms_admitted_sources`.
  - Add `accountKind` (`'bank_account' | 'card' | 'vpa' | 'payment_app' | 'wallet_pass'`) to `accounts` so auto-created payment-app accounts (`"Google Pay"`, `"Monzo"`) and specific instrument accounts (`"HDFC ··4821"`) are cleanly typed for upgrade precedence and Account management.
  - Add `transaction_linked_sources` table storing all merged alerts (`GPay Notification` + `HDFC Bank SMS`) per transaction, plus `monitored_apps` table.
- Update `GroundedAccountResolver` and `SmsProcessingStore` with auto-account creation (including sender/bank-prefix inference e.g. `AX-HDFCBK` + `XX4821` → `"HDFC ··4821"`), `CrossSourceMerger` (4-signal matching + account upgrade), and `alert-pipeline/2` validator parity.

#### [MODIFY] Android `:app` UI & UX (`Counterparty` Rename, Disable-able SMS, Tap-Word Review, Accounts Merge, Manual `+`)
- **System-Wide `Merchant` → `Counterparty` Rename:** Update `TransactionsScreen` (`"Counterparty, amount, account…"`), `MonthlyStatementSheet` (`"Top Outflow Counterparties"`), `VerifiedLedgerReceiptSheet`, and the Unified 4-Field Tap-Word Grounded Editor (`Counterparty`, `Amount`, `Direction`, `Account`).
- **4-Field Tap-Word Grounded Editor for Notifications & Delayed Duplicates:**
  - Render `[<App Name>]\n<Title>\n<Body>` as tappable monospace word chips so tapping `Google` + `Pay` grounds `Account` (`green`) just like tapping `HDFC` + `XX4821` in an SMS.
  - When a `Needs Review` case is `possible_delayed_duplicate` (Signal 4b), display a crisp top comparison banner showing the earlier transaction (`₹450 · Swiggy · 14:02`) with 1-tap **`Same Transaction (Merge)`** vs **`Save as Separate`** buttons right above the editor.
- **Global-Friendly Onboarding & Settings (`Alert Sources`):**
  - **App Notifications** toggle (primary everywhere) + `"Monitored Apps (N active)"` sheet.
  - **Bank SMS** toggle (**completely optional**—defaults `OFF` outside India and can be disabled anytime in India; disabling stops all SMS checks, hides SMS sync buttons, and removes all SMS permission health warnings).
  - **Accounts Management Sheet (in Settings):** Lists all auto-created accounts (`HDFC ··4821`, `Chase ··1234`, `Google Pay`, `Monzo`), letting users rename an account or **Merge Two Accounts** (retroactively reassigning transactions & combining aliases so future alerts route to the merged account).
  - **Fast `+` Manual Entry Sheet:** Compact Rams Counterbalance sheet on Home/Transactions for logging cash or unnotified spends in 5 seconds.
  - **`VerifiedLedgerReceiptSheet` Multi-Source Evidence:** When a transaction was enriched from 2 channels (e.g. `Google Pay Notification` + `HDFC Bank SMS`), render both encrypted local evidence cards cleanly with timestamps and channel badges.

---

### Stage 1C: `pocket-financer-ios` — Apple Pay Intent, iOS 26 Notification Shortcuts, `Counterparty` UX & SwiftData V8

Maintains strict iOS invariants: **iOS 26+, Swift 6 strict concurrency, Apple Foundation Models (`0 MB` download), zero `URLSession`/`Network`, zero CloudKit, zero third-party packages.**

#### [NEW] `PocketFinancer/Intents/ImportWalletTransactionIntent.swift`
- Dedicated background-safe AppIntent (`Import Wallet Transaction`) for Apple Shortcuts' **`Transaction` (Wallet)** trigger (`When I tap → Run Immediately`):
  - Parameters: `amountText: String`, `counterparty: String?` (titled `"Counterparty / Merchant"` in Shortcuts so iOS users immediately recognize Wallet's `Merchant` variable), `cardOrPassName: String?`, `currencyCode: String?`.
  - **Zero-LLM deterministic path:** Parses `amountText` (`"$5.75"`, `"12,50 €"`, `"₹450.00"`), safely ignores `"0"` / empty Wallet quirk payloads, auto-creates or matches the `cardOrPassName` `Account` (`kind = wallet_pass`, e.g. `"Chase Sapphire"` or `"Axis Magnus"`), runs the 4-signal `CrossSourceMerger` so a companion bank SMS/notification arriving seconds or hours later merges cleanly without double-counting, and updates `DailySyncNotificationManager` / widgets immediately in background!

#### [MODIFY] [ImportTransactionAlertIntent.swift](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Intents/ImportTransactionAlertIntent.swift)
- Add `@Parameter(title: "Notification Title") var title: String?` alongside `body`, `sender`, `receivedAt`, and `sourceApplication` for **iOS 26 Shortcuts `Notification` triggers** (GPay, PhonePe, Paytm, Bank apps, Apple Wallet online checkouts, Mail/Gmail).
- Format `[<sourceApplication>]\n<title>\n<body>` canonically into `InboxAlert.rawBody` so `FoundationSmsExtractor`, `AlertProcessingDetailView` (`"What Happened"`), and [`UnifiedGroundedEditorSheet.swift`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Features/Transactions/UnifiedGroundedEditorSheet.swift) (the 4-Field Tap-Word Grounded Editor) work identically across Notifications and SMS!
- Preserve full processing transparency across [`SyncLiveActivityManager.swift`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Services/SyncLiveActivityManager.swift) (Dynamic Island / Lock Screen Live Activity during queue drain), `LiveEngineInspectorSheet`, and `DecisionTraceTimeline`, labeling channel provenance (`Wallet Tap`, `App Notification`, `SMS`, `Manual`).

#### [MODIFY] [PocketFinancerSchema.swift](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Data/PocketFinancerSchema.swift) (`V7 → V8`), Services, & SwiftUI Views
- Add `PocketFinancerSchemaV8` lightweight migration (`sourceChannelRawValue`, `accountKindRawValue`, and `TransactionLinkedAlert` model for multi-source local evidence cards), keeping `V1..V7` untouched.
- Sync `alert-pipeline/2` assets via `sync_native_assets.py --target ios` and update `FoundationSmsExtractor` (behind a runtime-agnostic `AlertExtracting` protocol), `SmsExtractorValidator`, `GroundedAccountResolver` (auto-account creation + payment-app account fallback), and `SmsProcessingStore` (4-signal `CrossSourceMerger`).
- Rename `Merchant` → **`Counterparty`** across `TransactionsView`, `MonthlyStatementSheet`, `VerifiedLedgerReceiptSheet`, [`UnifiedGroundedEditorSheet.swift`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Features/Transactions/UnifiedGroundedEditorSheet.swift), and `ManualAlertImportView`.
- Add **Accounts Rename & Merge** view in Settings (so an iOS user can merge Apple Pay's `"Chase Sapphire"` pass account with `"Chase ··1234"` from notifications/SMS in 2 taps), fast **`+` Manual Transaction Sheet**, delayed-duplicate 1-tap Merge banner in Review, and visual in-app setup guides for **Apple Pay**, **iOS 26 App Notifications**, and **Optional Bank SMS** (updating [`shortcuts-setup.md`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/docs/shortcuts-setup.md)).

---

### Stage 2: `pocket-financer-intelligence` — Deep Notification Dataset Research & Tiny SLM Fine-Tuning

Executed once Stage 1 is running and baseline accuracy of `Qwen3-0.6B Q4_K_M` and `Apple Foundation Models` on `global-alerts-v1` is measured:

1. **Deep Online Notification Taxonomy (`docs/NOTIFICATION_TAXONOMY.md`):** Catalog exact `packageName`, `title`, `text`, and `bigText` templates + hard negatives (declines, collect requests, `$1` pre-auth holds, autopay reminders, reward points, dual-currency FX lines, truncated Gmail snippets) across 40+ Indian and global UPI, Wallet, Neobank, Bank, P2P, and Mail apps.
2. **Disjoint Synthetic Corpus + Local Device Sanity Cohort (`src/pocketfinancer_sms/dataset/`):** Generate schema-validated (`CanonicalLabelV2` → `project_extractor_target`) synthetic datasets with strict **template-component-disjoint** and **unseen-app holdout** pools, paired with a small local-only encrypted device trace sanity set (~50–100 alerts, evaluated strictly via aggregate counts per [`AGENTS.md`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/AGENTS.md)).
3. **Model-Agnostic QLoRA Fine-Tuning & GGUF Quantization (`src/pocketfinancer_sms/training/`):** Train and quantize compact ~200–380 MB `Q4_K_M` GGUF candidates (`Qwen3-0.6B` and sub-500M architectures), promoting a fine-tuned model only when it outperforms prompted `Qwen3-0.6B Q4_K_M` on unseen-app holdouts with zero hallucinated spans.

---

## Verification Plan

### Automated Tests

1. **`pocket-financer-intelligence`:**
   ```bash
   cd /Users/toji/Projects/pocket-financer/pocket-financer-intelligence
   python scripts/check_repo_safety.py
   python scripts/sync_native_assets.py --check --target all
   python -m ruff check .
   python -m ruff check --select E4,E7,E9,F src scripts tests
   python -m pytest -v
   ```
   - Tests for: 33-currency + comma-decimal + dual-currency FX `parse_money` / span rules, nullable `account` + `[App]` span grounding, auto-account creation & `payment_app → bank_account` upgrade precedence, human-edited field lock preservation during late cross-source enrichment, and all 4 deduplication signals (`7-day UTR match`, `4-hour delayed SMS with embedded timestamp`, `≤5m Wallet+Bank pair`, `12-hour counterparty-corroborated pair`, `ambiguous delayed Review prompt`, and `2 back-to-back identical purchases kept separate`).

2. **`pocket-financer-android`:**
   ```bash
   cd /Users/toji/Projects/pocket-financer/pocket-financer-android
   ./gradlew testDebugUnitTest --no-daemon --stacktrace
   ./gradlew compileDebugAndroidTestKotlin assembleDebugAndroidTest --no-daemon --stacktrace
   ./gradlew lintDebug --no-daemon --stacktrace
   ./gradlew :app:assembleDebug --no-daemon --stacktrace
   ```
   - Tests for: `RoomMigration9To10Test`, `FinancialNotificationListenerServiceTest` (self-package drop, erase-in-progress fence drop, non-allowlisted drop, `FLAG_GROUP_SUMMARY` drop, `EXTRA_BIG_TEXT` / `MessagingStyle` extraction, Android 15/16 sensitive-redaction detection, in-place update debounce, `getActiveNotifications()` harvest on `Sync` when SMS is off, Airplane-Mode burst prefilter before `SlmRuntime` lease), `ModelDownloadServiceTest` (`StatFs` disk-headroom check, system progress notification updates, background survival across ViewModel clear, inline `Cancel` action), multi-source delete tombstone permanence across 7-day SMS resync, zero-SMS global mode health tests, and merged-manifest check asserting **`QUERY_ALL_PACKAGES` is absent** and **`directBootAware` is false**.

3. **`pocket-financer-ios`:**
   ```bash
   cd /Users/toji/Projects/pocket-financer/pocket-financer-ios
   scripts/format.sh --lint
   scripts/build.sh
   scripts/test.sh
   python ../pocket-financer-intelligence/scripts/sync_native_assets.py --check --target ios
   ```
   - Tests for: `SchemaMigrationV7ToV8Tests`, `ImportWalletTransactionIntentTests` (Apple Pay currency symbols, `"0"` quirk rejection, BFU `localStoreUnavailable` fail-closed handling, auto-account creation, cross-source merge with delayed SMS/notification), `NotificationShortcutIngestionTests` (self-app `"Pocket Financer"` loop rejection, `[App]\nTitle\nBody` grounding in `UnifiedGroundedEditorSheet`), multi-source delete tombstone permanence, Account merge tests, lock-screen Live Activity / notification privacy assertions, and CI check verifying zero `URLSession` / `Network` / `CloudKit` imports.

### Manual Verification

1. **Android Physical Device (Global Mode & India Dual Mode):**
   - **Global Mode (SMS Off):** Complete onboarding enabling *only* App Notifications; verify `ModelDownloadService` shows live `% / MB / speed / Cancel` in the Android notification shade even when switching apps; verify Home shows zero SMS warnings; send synthetic Google Wallet (`$5.75`) + Chase (`$5.75 · card 1234`) notifications 10s apart and confirm 1 merged transaction (`Counterparty: Starbucks`, `Account: Chase ··1234`) with both local evidence cards and live token streaming in `LiveEngineInspectorSheet`.
   - **India Mode (`< ₹500` UPI & Delayed SMS):** Send digit-less GPay notification (`"Paid ₹45 to Sharma Tea"`) → verify instant auto-save with `Counterparty: Sharma Tea`, `Account: Google Pay`; send delayed HDFC SMS 2 hours later carrying `"14:02"` timestamp or matching UPI Ref + `A/c XX4821` → verify automatic upgrade to `Account: HDFC ··4821` with zero duplicate entry.
   - **4-Field Tap-Word Grounded Editor:** Open `Edit` on a notification-backed transaction and verify tapping `[Google Pay]`, `₹45`, `Paid`, and `Sharma Tea` highlights and updates `Account`, `Amount`, `Direction`, and `Counterparty` identically to SMS.
2. **iOS 26+ Physical iPhone (Apple Pay + Notification Shortcuts):**
   - Tap Apple Pay with phone locked (`Transaction` Shortcut → `Import Wallet Transaction`): verify instant background ledger save (`Account: <Card Name>`, `Counterparty: <Merchant>`).
   - Receive a banking/UPI/Wallet push notification (`Notification` Shortcut → `Import Transaction Alert`): verify background SwiftData enqueue, Live Activity / stage transparency on foreground Apple FM drain, and Account Merge in Settings (`"<Apple Pay Card Name>"` + `"Bank ··1234"`).
