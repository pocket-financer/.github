# Revamping Pocket Financer: Global & Indian Multi-Channel Alert + Apple Pay Architecture

## Goal Description

Indian banks have begun dropping transactional SMS alerts for low-value UPI payments (e.g., `< ₹500`), while global users (US, UK, EU, Canada, Australia, Singapore) primarily receive real-time transaction confirmations via **app push notifications** (Google Wallet, Samsung Wallet, neobanks, traditional bank apps, P2P apps) and **Apple Pay / Wallet** rather than SMS.

This plan revamps Pocket Financer across all three repositories—[`pocket-financer-intelligence`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/README.md), [`pocket-financer-android`](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/README.md), and [`pocket-financer-ios`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/README.md)—from an **India-centric SMS pipeline (`pocketfinancer.sms-pipeline/1`)** into a **global, multi-channel, 100% on-device financial alert & wallet pipeline (`pocketfinancer.alert-pipeline/2`)**, organized into two disciplined stages:

- **Stage 1 (Core Revamp & Global Launch Readiness):**
  1. **`pocket-financer-intelligence`**: Evolve shared contracts to `pocketfinancer.alert-pipeline/2` (structured `source_app + title + body` canonicalization, optional text-grounded `account` for digit-less notifications, app-context direction grounding for payment wallets, comma-decimal & global ISO-4217 currency expansion, **4-tier account resolution + deterministic cross-source enrichment**, and a 300+ vector synthetic global + Indian notification/SMS evaluation benchmark).
  2. **`pocket-financer-android`**: Add a `:notifications` module (`NotificationListenerService` with a Play-Store-compliant app allowlist) **coexisting alongside `:sms`** (`READ_SMS` / `RECEIVE_SMS` retained for account-digit enrichment and backfill), add `Qwen3-0.6B Q4_K_M` (~380 MB) to halve onboarding download size, migrate Room `v9 → v10`, and add fast Manual `+` entry + 1-tap unassigned UPI account assignment.
  3. **`pocket-financer-ios`**: Keep **Apple Foundation Models** as the sole zero-download SLM (preserving zero-network / zero-SPM invariants behind an extensible `AlertExtracting` protocol), add a deterministic **`ImportWalletTransactionIntent`** for **Apple Pay** NFC taps (zero LLM needed), upgrade [`ImportTransactionAlertIntent.swift`](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Intents/ImportTransactionAlertIntent.swift) for **iOS 26 Shortcuts `Notification` triggers** (UPI apps, bank apps, online Apple Pay Wallet banners, Mail/Gmail) alongside SMS `Message` triggers, migrate SwiftData `V7 → V8`, and add fast Manual `+` entry.
- **Stage 2 (Research-Grounded Global Notification Dataset & Custom Tiny SLM Fine-Tuning):**
  1. Deep online format taxonomy across 40+ Indian & global payment/wallet/bank/email apps + local opt-in notification structure diagnostics.
  2. Template-component-disjoint & unseen-app holdout synthetic corpus builder + model-agnostic QLoRA fine-tuning pipeline in `pocket-financer-intelligence` targeting a ~250–380 MB `Q4_K_M` GGUF artifact verified against both synthetic and real-device sanity cohorts.

---

## User Review Required

> [!IMPORTANT]
> **How Missing Account Info Is Handled (Global 1:1 Neobanks vs. Multi-Account Indian UPI Apps)**
> Your research highlighted the core product tension: **1:1 neobank/P2P notifications abroad** (Monzo, Revolut, Starling, Venmo, Cash App) omit account digits because the app *is* the account, whereas **Indian UPI notifications** (GPay, PhonePe, Paytm, BHIM, Cred) omit account digits even though one UPI app fronts **multiple bank accounts + RuPay credit cards**.
>
> This plan solves both cleanly using a **4-Tier Account Resolution & Cross-Source Enrichment Hierarchy** (detailed in Architecture Overview below):
> 1. **Tier 1 — Explicit Digits / VPA in Text (`suffix:` / `vpa:`):** Always wins whenever present (Chase/Amex card push, Google Wallet `Visa ••1234`, Indian Bank SMS/App/Gmail push `A/c XX4821` or `Card xx9012`).
> 2. **Tier 2 — Apple Wallet Pass Alias (`wallet_pass:`):** Maps an Apple Pay card display name (`"Axis Magnus"`, `"Chase Sapphire"`) to an owned `Account` once on first tap—solving DPAN-vs-FPAN mismatches deterministically.
> 3. **Tier 3 — Cross-Source Account Enrichment (`CrossSourceReconciler`):** When an Indian user pays via GPay (no account digits) *and* a companion Bank SMS (`≥ ₹500`), Bank App push, or Gmail alert (`< ₹500`) arrives within the reconciliation window carrying `XX4821`, Pocket Financer pairs them into **one single transaction**—taking the clean merchant name from GPay and the exact `Account` (`HDFC ··4821`) from the bank alert, with **zero duplicate Review spam and zero manual taps**.
> 4. **Tier 4 — Per-App Account Policy (`AppAccountBindingPolicy`) when NO digits and NO companion bank alert arrive:**
>    - **Global 1:1 Apps (`SINGLE_BOUND_ACCOUNT`):** Pre-selected for known 1:1 neobanks/wallets (`Monzo`, `Revolut`, `Starling`, `N26`, `Wise`, `Venmo`, `Cash App`, `OneCard`). User links the app to an `Account` once in Review; all future digit-less alerts auto-save to that account (`0` taps).
>    - **Multi-Account Indian UPI Hubs (`UNASSIGNED_AUTO_LEDGER` default, user-switchable):** Pre-selected for multi-account hubs (`GPay`, `PhonePe`, `Paytm`, `BHIM`, `Cred`, `Amazon Pay`). Instead of guessing the wrong bank/credit card *or* blocking your Cash-Flow Heatmap in `Needs Review` on every ₹30 chai, verified digit-less UPI spends **auto-save directly to the Ledger with `account = Unassigned (via <App>)`**. Your **Cash-Flow Heatmap, Monthly Outflow/Inflow/Net, Top Merchants, and Timeline stay 100% automated with 0 taps**; late bank/Gmail alerts still auto-upgrade `Unassigned → HDFC ··4821` in place; and users can optionally tap an inline `Assign Account` pill (or switch the app's policy in Settings to `SINGLE_BOUND_ACCOUNT` if they only use one UPI bank, or `MULTI_ACCOUNT_REQUIRE_REVIEW` if they prefer strict pre-save review).

Please verify two additional boundary choices baked into this plan:

1. **Google Play Store Compliance Strategy (Android Dual Connector):** Because we are keeping `READ_SMS` + `RECEIVE_SMS` alongside `BIND_NOTIFICATION_LISTENER_SERVICE` in Stage 1, the Android app will declare **never** to use `QUERY_ALL_PACKAGES` (the app allowlist picker will use `<queries>` with `ACTION_MAIN` + `CATEGORY_LAUNCHER` plus a curated global/Indian financial package catalog), and onboarding will present prominent, separate opt-in disclosures for **Notification Access** and **SMS Access**. We will also isolate `:sms` cleanly behind a connector interface so cutting a notification-only Play Store flavor later takes minimal effort if Google Play review ever pushes back on dual permissions.

> [!WARNING]
> **Contract & Schema Migration Boundary (`sms-pipeline/1` → `alert-pipeline/2`)**
> Updating [`release-manifest.json`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/release-manifest.json) to `pocketfinancer.alert-pipeline/2` changes SHA-256 asset digests verified at startup by `SmsContractAssets.verify()` on both Android and iOS. Historical settled operations stored under `pocketfinancer.sms-pipeline/1` remain immutable in **Room v10** and **PocketFinancerSchemaV8** and are never re-parsed; all newly admitted alerts execute under `pocketfinancer.alert-pipeline/2`.

---

## Architecture Overview

### End-to-End Multi-Channel Pipeline (`pocketfinancer.alert-pipeline/2`)

```mermaid
flowchart TD
    subgraph Intake["Platform Intake Connectors (100% On-Device)"]
        A1["Android NotificationListenerService (Allowlisted Apps)"]
        A2["Android SmsReceiver + SmsReader (Opt-in SMS)"]
        I1["iOS 26 Shortcuts Notification + Message Triggers"]
        I2["iOS Shortcuts Apple Wallet Transaction Trigger"]
        M1["Fast Manual + Entry (Cash / Silent Edge Cases)"]
    end

    A1 --> CAN["Canonical Alert Envelope (channel, source_app, title, body, platform_received)"]
    A2 --> CAN
    I1 --> CAN

    CAN --> ADM["1. Same-Source Admission & Notification Coalescing"]
    ADM --> PRE["2. Fail-Open Alert Prefilter (alert-prefilter/2)"]
    PRE -->|"exclude (OTP, promo, summary, redacted)"| T1["tombstoned_excluded (body purged)"]
    PRE -->|"pass"| ANA["3. Advisory Structural Analyzer (alert-analysis/3)"]
    ANA --> SLM["4. Local SLM (Android llama.cpp GGUF / iOS Apple FM Flat Schema)"]
    SLM --> VAL["5. Strict JSON + Unicode-Scalar Grounding + Global Money Parser"]

    VAL -->|"valid none"| T2["tombstoned_none (body purged)"]
    VAL -->|"abstain / invalid / runtime error"| REV["Needs Review (4-Field Grounded Editor)"]
    VAL -->|"valid posted (account span optional)"| ACC["6. 4-Tier Account Resolution + CrossSourceReconciler"]

    I2 --> WAL["Deterministic Wallet Normalizer (Zero LLM)"]
    WAL --> ACC

    ACC -->|"Cross-source match enriches existing txn"| ENR["Atomic Account/Evidence Enrichment Revision"]
    ACC -->|"Resolved Account OR Unassigned Auto-Ledger"| LED["Transactions Ledger (Atomic Save)"]
    ACC -->|"New 1:1 App / Strict Review / Same-Source Dup"| REV
    M1 --> LED
```

### 4-Tier Account Resolution & Cross-Source Reconciliation Flow

```mermaid
flowchart LR
    P["Valid Posted Extraction (amount, currency, direction, counterparty?, account?)"] --> T1{"1. Explicit suffix or VPA in text?"}
    T1 -->|"Yes: 1 owned match"| SAVE["Auto-Save to Matched Account"]
    T1 -->|"Yes: 0 or 2+ matches"| REV1["Needs Review (Create/Link Alias)"]
    T1 -->|"No (account is null)"| T2{"2. Wallet Pass alias?"}
    T2 -->|"Yes: confirmed pass alias"| SAVE
    T2 -->|"Yes: unlinked pass"| REV1
    T2 -->|"No"| T3{"3. Cross-source companion alert in window?"}
    T3 -->|"Matches txn with resolved account"| MERGE["Attach Evidence & Suppress Duplicate"]
    T3 -->|"Enriches prior unassigned txn"| UPGRADE["Upgrade Unassigned Txn to Exact Account"]
    T3 -->|"No match yet"| T4{"4. Source App Binding Policy"}
    T4 -->|"SINGLE_BOUND_ACCOUNT (Monzo, Venmo, etc.)"| SAVE
    T4 -->|"UNASSIGNED_AUTO_LEDGER (GPay, PhonePe, Paytm)"| UNASS["Auto-Save as Unassigned (Upgradable)"]
    T4 -->|"MULTI_ACCOUNT_REQUIRE_REVIEW or Unknown App"| REV2["Needs Review (1-Tap Account Pill Picker)"]
```

---

## Proposed Changes

### Stage 1A: `pocket-financer-intelligence` — Shared `alert-pipeline/2` Contracts & Reference Engine

This component upgrades the canonical contracts, schemas, deterministic validators, money parser, account/reconciliation engine, and cross-repo sync script. Existing `sms_processing` package/folder paths are preserved internally where practical to minimize churn, while bumping contract IDs cleanly to `/2` (and `/3` where already at `/2` or `/3`).

#### [MODIFY] [sms-extractor-input.schema.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/schemas/sms-extractor-input.schema.json)
- Bump `$id` to `pocketfinancer.alert-extractor-input/2`.
- Keep `message` as the **single canonical UTF-8 source string** over which all zero-based half-open Unicode-scalar `SourceSpan` coordinates are indexed:
  - For `sms`: `message` is the raw SMS body (`"INR 1,250.00 debited from account XX1234."`).
  - For `app_notification` / `email_notification`: host deterministically formats `message` from non-empty notification components before admission so every visible piece of evidence (including merchant in `title` and amount in `body`) is span-addressable by both the SLM and the 4-field Tap-Word Grounded Editor:
    ```text
    [App: Google Wallet]
    Starbucks
    $5.75 · Visa ••1234
    ```
- Add structured metadata fields alongside `message`:
  - `source_channel`: `"sms" | "app_notification" | "email_notification"`
  - `source_app_id`: nullable canonical package/bundle identifier (e.g., `"com.google.android.apps.nbu.paisa.user"`, `"co.uk.getmondo"`, `null` for SMS)
  - `source_app_category`: `"payment_wallet" | "upi_hub" | "neobank_1to1" | "bank_app" | "p2p_app" | "email_client" | "messaging" | "unknown"`

#### [MODIFY] [sms-extractor.schema.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/schemas/sms-extractor.schema.json)
- Bump `$id` to `pocketfinancer.alert-extractor/2`.
- Make `account` nullable (`oneOf: [{"$ref": "#/$defs/account"}, {"type": "null"}]`) on `decision == "posted"`, matching `counterparty`:
  ```json
  "account": {
    "oneOf": [{"$ref": "#/$defs/account"}, {"type": "null"}]
  }
  ```
- When an alert contains a masked suffix (`••1234`, `XX4821`) or VPA (`merchant@icici`), the SLM must still extract and ground `account`; when a notification omits account identifiers (`"Paid ₹40 to Sharma Tea"`, `"☕ £3.50 at Pret"`), the SLM emits `"account": null` instead of abstaining.

#### [MODIFY] [apple-fm-flat.schema.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/schemas/apple-fm-flat.schema.json)
- Update descriptions for `pocketfinancer.apple-fm-flat/2`: allow `accountReference == ""`, `accountText == ""`, `accountStart == 0`, `accountEnd == 0` on `decision == "posted"` to project deterministically to `"account": null` in `project_apple_fm_flat_output(...)` (mirroring how empty `counterparty*` fields already project to `"counterparty": null` in [`extractor.py`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/src/pocketfinancer_sms/extractor.py#L901-L920)).

#### [MODIFY] [currency.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/profiles/currency.json) & [currency.py](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/src/pocketfinancer_sms/currency.py)
- Expand `ISO_MINOR_UNITS` from 10 currencies to cover major global markets (`AED, AUD, BRL, CAD, CHF, CNY, CZK, DKK, EUR, GBP, HKD, HUF, IDR, ILS, INR, JPY, KRW, MXN, MYR, NOK, NZD, PHP, PLN, RON, SAR, SEK, SGD, THB, TRY, TWD, USD, VND, ZAR`) with exact ISO-4217 minor-unit scales (`0`, `2`, `3` as applicable).
- Upgrade `parse_money` and `_MONEY_NUMBER` to deterministically handle **international number punctuation** without ambiguity:
  - Dot-decimal with comma/space grouping: `1,250.50`, `1,25,000.00` (Indian lakh), `1 250.50`
  - Comma-decimal with dot/space/narrow-no-break-space grouping (EU / LatAm): `12,50`, `1.250,50`, `1 250,50`
  - Disambiguation rule for bare `1,234` vs `12,50`: a trailing `,dd` (where fractional digits != 3, e.g. `12,50` or `9,99` in 2-decimal currencies) parses as decimal separator `12.50`; ambiguous 3-digit `1,234` without decimal fraction uses currency/profile grouping rules (thousands `1234` for `USD`/`GBP`/`INR`, fail-closed to `grounded_only` Review if profile is comma-decimal-only with 0-decimal ambiguity).

#### [NEW] `configs/sms_processing/profiles/global-wallets.json` & [MODIFY] [core-en.json](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/profiles/core-en.json)
- Add explicit disambiguated currency markers to `core-en` / regional profiles:
  - `"SGD": ["S$", "SGD"]`, `"AUD": ["A$", "AU$", "AUD"]`, `"CAD": ["C$", "CA$", "CAD"]`, `"HKD": ["HK$", "HKD"]`, `"NZD": ["NZ$", "NZD"]`, `"BRL": ["R$", "BRL"]`, `"CHF": ["CHF", "Fr."]`, `"SEK": ["kr"]` (ambiguous across `SEK`/`NOK`/`DKK` unless `primary_currency` matches).
- Create `profiles/app-catalog.json` (`pocketfinancer.app-catalog/1`): a canonical, platform-neutral registry of known financial package IDs (Android) and bundle/display names (iOS Shortcuts) categorized into `upi_hub`, `payment_wallet`, `neobank_1to1`, `bank_app`, `p2p_app`, and `email_client`, with default `AppAccountBindingPolicy` recommendations (`SINGLE_BOUND_ACCOUNT` for 1:1 neobanks; `UNASSIGNED_AUTO_LEDGER` for multi-account UPI hubs; `REQUIRE_SUFFIX_OR_REVIEW` for generic email clients).

#### [MODIFY] [prefilter.py](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/src/pocketfinancer_sms/prefilter.py)
- Evolve to `alert-prefilter/2` while keeping strict fail-open safety:
  - Add exclusions for Android/iOS OS noise before touching the SLM:
    - `os_sensitive_redacted`: exact/localized Android 15/16 `"Sensitive notification content hidden"` placeholders.
    - `notification_group_summary`: bare summary banners such as `"3 new notifications"`, `"2 new messages"` with no currency/transaction cues.
  - Broaden `_COMPLETED_GUARD` and `_COLLECT_OR_MANDATE_REQUEST` beyond `_INR_MARKER` so global collect requests (`"requested $25.00"`, `"requested £15.00"`) and global wallet completions pass/exclude symmetrically.

#### [MODIFY] [extractor.py](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/src/pocketfinancer_sms/extractor.py)
- Allow `account: null` when `decision == "posted"`.
- Update `_direction_is_grounded(direction, evidence_text, *, source_app_category)`:
  - Keep strict lexical verb grounding (`debited`, `paid`, `spent`, `received`, `refund`, etc.) for `sms`, `email_notification`, and `bank_app`.
  - For `payment_wallet` notifications that omit verbs (e.g., `[App: Google Wallet]\nStarbucks\n$5.75 · Visa ••1234`), allow `Direction.DEBIT` to ground against the `[App: Google Wallet]` / `[App: Samsung Wallet]` / `[App: Apple Wallet]` header span **only when** no refund/decline/credit cue is detected by the analyzer; credit/refund alerts must still ground an explicit credit/refund token (`Refund`, `Refunded`, `+`).
- Extract optional deterministic `reference_id` (e.g. 12-digit Indian UPI Ref / UTR `UPI Ref(?:\s*No\.?)?\s*[:#-]?\s*(\d{12})`) in the structural analyzer / normalizer for high-confidence cross-source matching without requiring the SLM to emit an extra field.

#### [MODIFY] [account_resolution.py](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/src/pocketfinancer_sms/account_resolution.py) & [NEW] `src/pocketfinancer_sms/reconciliation.py`
- Extend `AccountCatalogEntry` and `normalize_account_alias` to support four typed alias prefixes:
  - `suffix:<3..8 digits>`
  - `vpa:<normalized_vpa>`
  - `wallet_pass:<normalized_pass_label>`
  - `app:<normalized_app_id>`
- Add `AppAccountPolicy` enum:
  ```python
  class AppAccountPolicy(StrEnum):
      SINGLE_BOUND_ACCOUNT = "single_bound_account"
      UNASSIGNED_AUTO_LEDGER = "unassigned_auto_ledger"
      MULTI_ACCOUNT_REQUIRE_REVIEW = "multi_account_require_review"
  ```
- Implement `CrossSourceReconciler` (`reconciliation.py`) with pure, deterministic conformance-tested rules:
  - **Window:** `300_000 ms` (`5 min`) between real-time push/wallet/SMS channels; `1_800_000 ms` (`30 min`) when one channel is `email_notification`.
  - **Eligibility to pair two events `A` and `B`:**
    1. **Distinct source channels/apps:** `(A.source_channel, A.source_app_id) != (B.source_channel, B.source_app_id)` (two alerts from the *same* app/connector **never** auto-merge; they trigger `POSSIBLE_DUPLICATE → Review`).
    2. **Exact money & direction:** `A.minor_units == B.minor_units`, `A.currency == B.currency`, `A.direction == B.direction`.
    3. **Non-conflicting reference & account:** If both carry a 12-digit UTR, UTRs must match; if both carry resolved `account_id`s, `account_id`s must match (or one is a confirmed `wallet_pass:` alias of the same `account_id`).
    4. **1-to-1 channel slot consumption:** A transaction can link at most **one** evidence record per `(source_channel, source_app_id)`, ensuring two genuine back-to-back ₹40 purchases (`2` GPay pushes + `2` bank alerts) pair into `2` separate transactions rather than collapsing into `1`.
  - **Outcomes:**
    - `LINK_TO_EXISTING_TRANSACTION(transaction_id, enrich_account_id, enrich_merchant)`: attaches secondary source evidence, upgrades `account_id` if the existing transaction was `Unassigned` and the newly arrived alert has a Tier-1 resolved `account_id`, and auto-closes any open `account_missing` Review case.
    - `NEW_TRANSACTION`: proceeds to normal persistence (`uniquely_resolved` account or `unassigned_auto_ledger`).
    - `SAME_SOURCE_POSSIBLE_DUPLICATE`: routes to `Review` (`duplicate_possible`).

#### [MODIFY] [prompts/sms-extractor.txt](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/configs/sms_processing/prompts/sms-extractor.txt), `prompts/apple-fm-sms-extractor.txt`, & `grammars/sms-extractor.gbnf`
- Update prompt instructions and GBNF grammar for `alert-extractor/2`:
  - Teach the `[App: ...]` multi-line alert envelope alongside plain SMS.
  - Allow `"account": null` when no masked digits or VPA appear in the message.
  - Add 2 compact few-shot examples covering a global wallet/neobank notification (`"account": null` or `••1234`) and a hard negative (`declined` / `requested` → `{"decision":"none"}`).

#### [MODIFY] [sync_native_assets.py](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/scripts/sync_native_assets.py) & Golden Conformance Suites
- Add `profiles/app-catalog.json` and new conformance vector files (`reconciliation-v1.json`, `alert-extractor-vectors-v2.json`, expanded `prefilter-vectors.json`) to `sync_native_assets.py`.
- Build a **300+ synthetic multi-region evaluation suite** (`configs/sms_processing/evaluations/global-alerts-v1.json`) spanning India UPI/SMS/Gmail, US Wallet/Bank/P2P, UK/EU Neobank/comma-decimal EUR/GBP, and hard negatives (declines, requests, pre-auth notices, OTPs, summaries) to benchmark `Qwen3-0.6B Q4_K_M`, `Qwen3-0.6B Q8_0`, `Qwen3-1.7B`, `Gemma 4 E2B`, and `Apple Foundation Models`.

---

### Stage 1B: `pocket-financer-android` — `:notifications` Module, `:sms` Coexistence, `Qwen3-0.6B Q4_K_M` & Room v10

#### [NEW] `:notifications` Gradle Module & [MODIFY] [settings.gradle.kts](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/settings.gradle.kts)
- Add `include(":notifications")` to `settings.gradle.kts`.
- Create `:notifications` module containing:
  - `FinancialNotificationListenerService : NotificationListenerService`:
    - **Opt-in & allowlist-gated at the door:** Immediately ignores notifications when notification intake is disabled, when `sbn.isOngoing` is true, when `sbn.packageName == context.packageName`, or when `sbn.packageName` is **not** in the user's active `MonitoredAppsRepository` allowlist (zero WhatsApp/Slack/personal chat text is ever read or persisted).
    - **Android `StatusBarNotification` edge-case handling:**
      - Drops `Notification.FLAG_GROUP_SUMMARY` summary headers unless carrying standalone non-summary content.
      - Extracts `EXTRA_TITLE`, prefers `EXTRA_BIG_TEXT` over truncated `EXTRA_TEXT` (and reconstructs latest message text from `Notification.MessagingStyle` / `EXTRA_MESSAGES` when monitoring SMS/messaging apps).
      - Detects Android 15/16 localized `redacted_notification_message` (`"Sensitive notification content hidden"`) dynamically via `Resources.getSystem()`, dropping it cleanly with a diagnostic counter (surfacing an unobtrusive tip in Settings if Android *Enhanced Notifications* is redacting messaging alerts).
      - **In-place update debounce/coalescing:** Keyed by `(packageName, sbn.key, contentSha256)` so apps that re-post/update progress or badge counts on an already-posted notification don't re-enqueue duplicate operations.
    - Enqueues admitted encrypted source rows via `SmsWorkController` using opaque keys only (`WorkManager` `Data` never holds plaintext notification content).
  - `InstalledFinanceAppsProvider`:
    - Uses `<queries>` with `<intent><action android:name="android.intent.action.MAIN" /><category android:name="android.intent.category.LAUNCHER" /></intent>` in `:notifications/src/main/AndroidManifest.xml` (**strictly zero `QUERY_ALL_PACKAGES`**) intersected/ranked with `app-catalog.json` so users get instant one-tap toggles for installed UPI, Wallet, Bank, and Email apps plus an optional "Add another installed app" picker.
  - `NotificationListenerHealthMonitor`:
    - Checks `NotificationManagerCompat.getEnabledListenerPackages(context)` + active binder state (`requestRebind` recovery) so OEM battery kills (Xiaomi/OnePlus/Samsung/Vivo) surface a clear status pill in Settings/Home.

#### [MODIFY] [AndroidManifest.xml](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/app/src/main/AndroidManifest.xml)
- Register `FinancialNotificationListenerService` with `android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE"` and `android.service.notification.NotificationListenerService` intent filter.
- Keep `READ_SMS`, `RECEIVE_SMS`, and `SmsReceiver` intact as an independent opt-in channel (never forced if a global user only enables Notification Access!).

#### [MODIFY] [SlmSelector.kt](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/hardware/src/main/java/com/pocketfinancer/hardware/SlmSelector.kt)
- Add `QWEN3_0_6B_Q4_K_M` (~`385 MB`, `unsloth/Qwen3-0.6B-GGUF`, `minRamGb = 2.2f`) and set `DEFAULT_ONBOARDING_SLM = QWEN3_0_6B_Q4_K_M` once verified on the `global-alerts-v1` eval harness (cutting initial download size nearly in half from `700 MB` to `~385 MB` while keeping `Q8_0`, `1.7B`, and `Gemma 4 E2B` available as quality upgrades).

#### [MODIFY] [AppDatabase.kt](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/data/src/main/java/com/pocketfinancer/data/db/AppDatabase.kt), [SmsSourceIdentity.kt](file:///Users/toji/Projects/pocket-financer/pocket-financer-android/data/src/main/java/com/pocketfinancer/data/model/SmsSourceIdentity.kt), & Entities (`Room v9 → v10`)
- Add `ANDROID_NOTIFICATION_CONNECTOR = "android_notification"` and `MANUAL_ENTRY_CONNECTOR = "manual_entry"` to `SmsSourceIdentity`.
- Add Room `MIGRATION_9_10`:
  - Add `sourceChannel` (`TEXT NOT NULL DEFAULT 'sms'`), `sourceAppPackage` (`TEXT`), `sourceTitle` (`TEXT`) to `sms_admitted_sources`.
  - Add `accountResolutionState` (`TEXT NOT NULL DEFAULT 'resolved'`) and `sourceAppPackage` (`TEXT`) to `transactions` (supporting `accountId = ""` + `accountResolutionState = "unassigned"` cleanly for multi-account UPI `UNASSIGNED_AUTO_LEDGER` transactions!).
  - Add `monitored_app_policies` table (`packageName PRIMARY KEY`, `enabled`, `bindingPolicy`, `boundAccountId`, `updatedAt`).
  - Add `transaction_linked_sources` table (`id PRIMARY KEY`, `transactionId`, `sourceId`, `operationId`, `sourceChannel`, `sourceAppPackage`, `linkRole`, `createdAt`) so cross-source enriched transactions (e.g. GPay notification + HDFC Bank SMS) retain **both** raw encrypted local evidence cards in `VerifiedLedgerReceiptSheet`!

#### [MODIFY] `:pipeline` (`DefaultSmsProcessingCoordinator.kt`, `SmsExtractorValidator.kt`, `CurrencyProfileRegistry.kt`, `SmsPrefilter.kt`)
- Sync `alert-pipeline/2` assets into `pipeline/src/main/assets/sms_processing/`.
- Implement Kotlin parity for comma-decimal / expanded ISO-4217 currencies, nullable `account` on `posted`, wallet header direction grounding, 4-tier `GroundedAccountResolver`, and atomic `CrossSourceReconciler` inside `SmsProcessingStore`.

#### [MODIFY] `:app` UI (Onboarding, Settings, Home, Transactions, Grounded Review Editor)
- **Onboarding & Settings (`Ingestion & Sources`):**
  - Upgrade SMS-only onboarding into **2 independent opt-in toggles**:
    1. **Transaction Notifications (Recommended — Global & India `< ₹500`)**: Prominent Google-Play-compliant in-app disclosure sheet → opens system Notification Access → pre-selects detected finance/wallet/UPI/email apps (`MonitoredAppsSheet`) with per-app account policy (`Bound Account` vs `Auto-Save Unassigned` vs `Ask in Review`) + sideloaded APK *"Allow restricted settings"* helper note on Android 13+.
    2. **Bank SMS Alerts (Optional — India Account Suffixes & 7-Day Sync)**: Prominent Play-compliant SMS disclosure → runtime `READ_SMS`/`RECEIVE_SMS` prompt.
- **Home & Transactions:**
  - Add compact **`+` Manual Transaction Sheet** (Amount, `Out | In` toggle, Merchant, Account/Cash picker, Date/Time defaulting to now—5-second fallback for cash or silent charges).
  - For `Unassigned (via GPay / PhonePe)` ledger rows, display a subtle `Unassigned · Set account ▾` chip on the card and inside `VerifiedLedgerReceiptSheet` so 1 tap assigns `[HDFC ··4821] [SBI ··1109] [RuPay ··9012]` via an audited `TransactionRevision`.
  - Show all linked evidence sources (e.g., `SOURCE 1 · GPAY NOTIFICATION` + `SOURCE 2 · BANK SMS`) in `VerifiedLedgerReceiptSheet`.

---

### Stage 1C: `pocket-financer-ios` — Apple Pay Intent, iOS 26 Notification Shortcuts, Apple FM `alert-pipeline/2` & SwiftData V8

Preserves `pocket-financer-ios` invariants: **iOS 26+, Swift 6 strict concurrency, Apple Foundation Models (`0 MB` download), zero `URLSession`/`Network`, zero CloudKit, and zero third-party SPM dependencies.**

#### [NEW] `PocketFinancer/Intents/ImportWalletTransactionIntent.swift`
- Add dedicated background-safe **Apple Pay / Wallet** AppIntent (`Import Wallet Transaction`) designed specifically for the iOS Shortcuts **`Transaction` (Wallet)** trigger (`When I tap [Any/Selected Cards] → Run Immediately`):
  ```swift
  struct ImportWalletTransactionIntent: AppIntent {
      static let title: LocalizedStringResource = "Import Wallet Transaction"
      static let supportedModes: IntentModes = .background
      static let authenticationPolicy: IntentAuthenticationPolicy = .alwaysAllowed

      @Parameter(title: "Amount", description: "Transaction amount from Wallet Shortcut Input")
      var amountText: String

      @Parameter(title: "Merchant", description: "Merchant name from Wallet Shortcut Input")
      var merchant: String?

      @Parameter(title: "Card or Pass", description: "Card or pass name from Wallet Shortcut Input")
      var cardOrPassName: String?

      @Parameter(title: "Currency Override", description: "Optional 3-letter ISO currency code")
      var currencyCode: String?
  }
  ```
- **Deterministic zero-LLM execution (`<20 ms` even while locked):**
  - Parses `amountText` (handling locale currency symbols/decimals like `"$5.75"`, `"12,50 €"`, `"£9.99"`, `"₹450.00"` against `currencyCode` or `PrimaryCurrencySettings`; routes ambiguous foreign symbols cleanly to Review).
  - Resolves `cardOrPassName` via `wallet_pass:<normalized_name>` alias in `GroundedAccountResolver`:
    - First tap with a new Apple Pay card creates an atomic `Needs Review` item pre-populated with Amount, Merchant, and Card Name so the user maps `"Axis Magnus"` / `"Chase Sapphire"` to an owned `Account` once.
    - Subsequent taps **persist immediately in the background without waiting for foreground LLM drain**—and participate in `CrossSourceReconciler` so a bank SMS or bank push arriving seconds later links as secondary evidence instead of duplicating!

#### [MODIFY] [ImportTransactionAlertIntent.swift](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Intents/ImportTransactionAlertIntent.swift) & [AlertSourceIdentity.swift](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Domain/AlertSourceIdentity.swift)
- Add optional `@Parameter(title: "Notification Title") var title: String?` alongside existing `body`, `sender`, `receivedAt`, and `sourceApplication` so **iOS 26 Shortcuts `Notification` triggers** can pass `Shortcut Input → Title`, `Body`, and `App Name` cleanly without manual string concatenation by the user!
- Canonicalize `sourceApplication + title + body` into the `[App: ...]\n<Title>\n<Body>` format matching `pocketfinancer.alert-extractor-input/2`.
- Keep the 15-second overlapping-Shortcut deduplication digest in `AlertSourceIdentity` for same-channel overlapping keyword triggers, while delegating cross-channel pairing (e.g. Apple Pay `Transaction` trigger + iOS 26 `Notification` / `Message` trigger) to `CrossSourceReconciler`.

#### [MODIFY] `PocketFinancer/Services/SmsProcessing/` (Apple FM `alert-pipeline/2` Parity & `AlertExtracting` Protocol)
- Introduce a clean, runtime-agnostic `AlertExtracting` protocol (wrapping `FoundationSmsExtractor`) so future local GGUF/MLX engines can plug in without touching coordinator or store logic.
- Sync `alert-pipeline/2` assets into `PocketFinancer/Resources/SmsProcessing/` via `sync_native_assets.py --target ios`.
- Update `FlatSmsExtraction` projection, `SmsPrefilter`, `CurrencyProfileRegistry`, `SmsExtractorValidator`, `SmsExtractorNormalizer`, `GroundedAccountResolver`, and `SmsProcessingStore` to full parity with Stage 1A (`account: null` support, 4-tier account resolution, `CrossSourceReconciler`, comma-decimal & 33-currency support).

#### [MODIFY] [PocketFinancerSchema.swift](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Data/PocketFinancerSchema.swift) & [Models.swift](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/PocketFinancer/Data/Models.swift) (`V7 → V8`)
- Add `PocketFinancerSchemaV8` with a lightweight migration stage `V7 → V8` (preserving `V1..V7` untouched for `SchemaMigrationTests`):
  - Add optional/defaulted fields on `InboxAlert` (`sourceChannelRawValue: String = "sms"`, `title: String? = nil`) and `Transaction` (`accountResolutionStateRawValue: String = "resolved"`, `sourceChannelSummary: String? = nil`).
  - Add `MonitoredAppPolicy` (`@Model`) and `TransactionLinkedAlert` (`@Model`) models for per-app binding modes (`SINGLE_BOUND_ACCOUNT`, `UNASSIGNED_AUTO_LEDGER`, `MULTI_ACCOUNT_REQUIRE_REVIEW`) and multi-source receipt evidence.

#### [MODIFY] iOS UI & Setup Guides ([shortcuts-setup.md](file:///Users/toji/Projects/pocket-financer/pocket-financer-ios/docs/shortcuts-setup.md))
- Add **3 guided setup cards** in Onboarding & Settings (`Automation Setup`):
  1. **Apple Pay (In-Store NFC Taps):** 4-step `Wallet / Transaction` → `Run Immediately` → `Import Wallet Transaction` setup.
  2. **App Notifications (iOS 26+ — UPI Apps, Bank Apps, Online Apple Pay, Gmail/Mail):** Step-by-step `Notification` trigger → `Run Immediately` → `Import Transaction Alert` (mapping `App`, `Title`, `Body`).
  3. **Bank SMS (`Message` Trigger):** Existing setup retained as optional companion channel.
- Add fast **`+` Manual Transaction Sheet** (matching Android Rams Counterbalance parity) alongside Manual Alert Import, plus 1-tap inline `Assign Account` pill on `Unassigned` UPI rows and multi-source evidence cards in `VerifiedLedgerReceiptSheet`.

---

### Stage 2: `pocket-financer-intelligence` — Global Notification Dataset Research & Tiny SLM Fine-Tuning

Executed **after** Stage 1 ships and baseline metrics from `Qwen3-0.6B Q4_K_M` and `Apple Foundation Models` on `global-alerts-v1` are recorded, so training targets real measured gaps rather than guesses.

#### [NEW] `docs/NOTIFICATION_TAXONOMY.md` & `src/pocketfinancer_sms/dataset/`
1. **Deep Multi-Region Notification Format Taxonomy:**
   - Research and catalog real `packageName` / bundle names, `title`, `text`, `bigText`, and `MessagingStyle` templates across **40+ priority apps**:
     - **India:** GPay, PhonePe, Paytm, BHIM, Cred, Amazon Pay, HDFC/ICICI/SBI/Axis/Kotak/OneCard bank pushes, and Gmail/Outlook bank email snippets.
     - **US / Canada:** Google Wallet, Samsung Wallet, Apple Wallet notifications, Chase, Amex, Capital One, Citi, BofA, Discover, Wealthsimple, TD, Venmo, Cash App, PayPal, Zelle.
     - **UK / EU / APAC:** Monzo, Revolut, Starling, N26, Wise, Bunq, Barclays, HSBC, ING, Swish, Bizum, DBS/PayNow, CommBank, Up, Nubank/Pix.
   - Catalog **all hard-negative families** per app category: card declines, insufficient funds, P2P collect/payment requests, pre-auth holds (`$1.00`), upcoming bill/autopay reminders, reward/cashback points promos, FX rate alerts, OTPs, grouped summaries, and truncated Gmail greetings.
2. **Schema-Validated Disjoint Synthetic Corpus + Local Real-Trace Sanity Set:**
   - Build deterministic generator + LLM phrasing diversification scripts producing `100%` synthetic merchants/amounts/suffixes validated through `validate_canonical_label_v2` and `project_extractor_target(...)`.
   - Enforce **template-component-disjoint** and **held-out unseen-app** splits (`annotation_training`, `annotation_development`, `protected_test`, `unseen_app_holdout`) so accuracy reflects true zero-shot generalization to a regional bank the model never saw during training.
   - Pair with a small (~50–100 item) **strictly local, git-ignored real-device trace sanity cohort** (captured via Pocket Financer's local encrypted trace export on your own devices) evaluated solely via aggregate counts/metrics per [`AGENTS.md`](file:///Users/toji/Projects/pocket-financer/pocket-financer-intelligence/AGENTS.md#L55-L60).
3. **Model-Agnostic QLoRA Fine-Tuning & GGUF Export (`src/pocketfinancer_sms/training/`):**
   - Declarative training pipeline targeting compact architectures (`Qwen3-0.6B` and sub-500M candidates like `Gemma-3-270M` / `SmolLM2-360M` / `Qwen2.5-0.5B`) exported to GGUF (`Q4_K_M` ~`180–380 MB` and `Q8_0`).
   - Promotion gate in `evaluate-extractor`: a fine-tuned candidate replaces `DEFAULT_ONBOARDING_SLM` on Android only if it beats prompted `Qwen3-0.6B Q4_K_M` on **both** `unseen_app_holdout` F1/exact-match and false-positive (`none → posted`) suppression while keeping 0 schema/span hallucinations.

---

## Verification Plan

### Automated Tests

1. **`pocket-financer-intelligence` (Python 3.11 verification gate):**
   ```bash
   cd /Users/toji/Projects/pocket-financer/pocket-financer-intelligence
   python scripts/check_repo_safety.py
   python scripts/sync_native_assets.py --check --target all
   python -m ruff check .
   python -m ruff check --select E4,E7,E9,F src scripts tests
   python -m pytest -v
   ```
   - New unit & golden tests covering: comma-decimal/33-currency `parse_money`, nullable `account` validation, wallet-header direction grounding, 4-tier `resolve_account`, `CrossSourceReconciler` (all arrival orders, 1-to-1 slot consumption on back-to-back identical amounts, DPAN/wallet-pass linking, delayed email upgrade of `Unassigned` UPI rows), and `global-alerts-v1` benchmark runner.

2. **`pocket-financer-android` (Gradle unit, manifest/lint, instrumented compile & debug APK):**
   ```bash
   cd /Users/toji/Projects/pocket-financer/pocket-financer-android
   ./gradlew testDebugUnitTest --no-daemon --stacktrace
   ./gradlew compileDebugAndroidTestKotlin assembleDebugAndroidTest --no-daemon --stacktrace
   ./gradlew lintDebug --no-daemon --stacktrace
   ./gradlew :app:assembleDebug --no-daemon --stacktrace
   ```
   - New unit/Robolectric/Room tests for: `RoomMigration9To10Test`, `FinancialNotificationListenerServiceTest` (`FLAG_GROUP_SUMMARY`, `EXTRA_BIG_TEXT`, `MessagingStyle`, Android 15/16 redacted placeholder drop, in-place update debounce, strict non-allowlisted package drop), `CrossSourceReconcilerStoreTest` (GPay notification + HDFC SMS/Gmail enrichment in both orders), and merged-manifest assertion verifying **`QUERY_ALL_PACKAGES` is absent**.

3. **`pocket-financer-ios` (Swift format, build, unit/migration tests & asset sync check):**
   ```bash
   cd /Users/toji/Projects/pocket-financer/pocket-financer-ios
   scripts/format.sh --lint
   scripts/build.sh
   scripts/test.sh
   python ../pocket-financer-intelligence/scripts/sync_native_assets.py --check --target ios
   ```
   - New XCTest / Swift Testing suites for: `SchemaMigrationV7ToV8Tests`, `ImportWalletTransactionIntentTests` (Apple Pay locale currency parsing, first-tap Review alias creation, second-tap background auto-save, cross-source dedup against subsequent SMS/Notification), `NotificationShortcutIngestionTests` (`title + body + sourceApplication` canonicalization, `UNASSIGNED_AUTO_LEDGER` vs `SINGLE_BOUND_ACCOUNT`), and CI grep check confirming zero `URLSession` / `Network` / `CloudKit` imports.

### Manual Verification

1. **Physical Android 15/16 Phone Validation:**
   - Verify onboarding allows enabling **Notification Access only**, **SMS only**, or **Both**, with clear prominent disclosures and allowlist selection.
   - Trigger synthetic `< ₹500` UPI notifications (digit-less `"Paid ₹45 to Chaayos"`): verify instant auto-save to Heatmap/Timeline as `Unassigned (via GPay)`, then trigger a synthetic Gmail/Bank push `"Rs. 45.00 debited from A/c XX4821"` 30 seconds later and verify the existing transaction **upgrades in place to `HDFC ··4821`** with both evidence cards attached and zero duplicate entries.
   - Trigger two genuine back-to-back `₹40` GPay notifications 20 seconds apart: verify **both** persist as distinct `₹40` transactions (never falsely merged).
   - Test a 1:1 neobank notification (`Monzo` `"☕ £3.50 at Pret"`): bind once in Review, then send a second notification and verify 0-tap auto-save to the `Monzo` account.
2. **Physical iPhone (iOS 26+, Apple Intelligence Enabled) Validation:**
   - Configure the **Wallet `Transaction`** Shortcut (`Run Immediately` → `Import Wallet Transaction`) and perform an NFC Apple Pay tap while locked: verify `<1s` background persistence without opening the app.
   - Configure the **iOS 26 `Notification`** Shortcut (`Run Immediately` → `Import Transaction Alert` with `App`, `Title`, `Body`) for a UPI/banking/Wallet app, lock the phone, receive a push notification, and verify durable SwiftData admission + foreground Apple FM extraction and cross-source linking with the Wallet tap / SMS.
