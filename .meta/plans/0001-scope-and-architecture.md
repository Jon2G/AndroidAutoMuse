# 0001 - Scope and architecture

Date: 2026-12-17 (refined from initial 2026-12-16 scope)
Status: scope, technology, name, and v1 delivery candidate locked; ready for phased implementation.

## Name

AndroidAutoMuse.

## Idea

Capture ideas and todos by voice while driving with Android Auto. The driver dictates through Android Auto's built-in voice reply, Android Auto transcribes the speech, and the app saves the text locally and forwards it to Muse for later review. No instant response is generated or read aloud in the car.

## Locked scope (2026-12-16; unchanged in 2026-12-17 refinement)

- Dictated text lands in two places:
  - with Muse, as a todo/idea to review later;
  - in local in-app history, which acts as the source of truth until delivery is confirmed.
- The flow runs on the Android Auto display while the phone remains locked with its screen off.
- Dictation language is auto-detected, preferring the user's device settings (handled by Android Auto / Google Assistant STT; the app preserves UTF-8 text verbatim).
- Confirmation in the car is minimal: saved, with no reply to read or listen to while driving.
- Native Kotlin implementation.
- Route A (v1, non-root baseline): `MessagingStyle` notification with `RemoteInput` voice reply.
- Root enhancement (optional): LSPosed module spoofing the Play Store (`com.android.vending`) install source strictly inside the Android Auto (`com.google.android.projection.gearhead`) process.
- Route B (future only): Car App Library templated messaging distributed via Play internal/closed testing, revisited only if starting from a notification proves too high-friction in daily use.
- Delivery channel: **Muse Mail** is the v1 candidate (email to a Muse inbox from a verified address using a fixed subject/body template and no instant reply); an **own MCP queue** is Option B for a later iteration.

Original UX sketch: one tap opens a minimal UI on the Android Auto display, a second tap starts dictation. Android Auto's distribution rules constrain v1 to a notification-initiated flow (Route A); Phase 6 includes an explicit daily-use gate to decide whether Route B is warranted.

## Android Auto constraints and distribution routes

- Android Auto restricts head-unit apps to approved categories (navigation, media, messaging, etc.) and enforces Play review as a driver-safety gate.
- Dressing as a messaging app (`MessagingStyle` + `RemoteInput`) lets Android Auto provide the car UI, microphone capture, audio-focus management, and speech-to-text without requiring `RECORD_AUDIO` or a microphone foreground service on a locked phone.
- Media-category disguise (used by sideloaded video/audio browsers) remains rejected: no Android Auto dictation UI, microphone capture with a locked screen requires a foreground service, and audio focus conflicts with music and navigation prompts.
- Since Android 14, enabling Unknown sources in Android Auto developer settings may not suffice for sideloaded messaging apps if `gearhead` checks installer package provenance:
  - **Non-root users** stay on plain sideloaded Route A (subject to OEM/AA install-source behavior, verified in Phase 1).
  - **Rooted users** can optionally install a standalone `:lsposed-module` APK that hooks installer-source queries only inside `com.google.android.projection.gearhead` and only for AndroidAutoMuse's package ID.
- **Route B (future)**: Car App Library templated messaging via Play internal testing provides a launcher icon and conversation UI, but is excluded from Unknown sources sideloading and remains deferred until Route A is evaluated in real driving.

## Architecture overview

### Stack and module layout

- Language & build: Native Kotlin, Gradle Kotlin DSL, `minSdk = 29` (Android 10, built-in Android Auto), `targetSdk = 35` (Android 15), Jetpack Compose for the phone UI, Coroutines/Flow, Room, WorkManager.
- Gradle modules:
  - `:app` — main AndroidAutoMuse application (notification controller, `RemoteInput` receiver, Room database, WorkManager delivery pipeline, `MuseMailTransport`, Compose phone UI).
  - `:lsposed-module` — optional standalone APK containing only the Xposed/LSPosed hook scoped to `com.google.android.projection.gearhead`. Keeping it separate ensures the main APK carries zero Xposed metadata (cleaner for non-root users and future Play internal testing if Route B is adopted).

### Core components

1. **Android Auto Connection & Lifecycle Monitor (`CarSessionMonitor`)**
   - Observes Android Auto projection state via `androidx.car.app.connection.CarConnection` (`CONNECTION_TYPE_PROJECTION` vs `CONNECTION_TYPE_NOT_CONNECTED`) and `UiModeManager` car-mode broadcasts, plus `BOOT_COMPLETED` and `MY_PACKAGE_REPLACED` receivers.
   - Coordinates with `CaptureNotificationController` according to the user's trigger mode (`ON_CAR_CONNECT` vs `ALWAYS_READY`).
2. **Capture Notification Controller (`CaptureNotificationController`)**
   - Builds and updates the `NotificationCompat.MessagingStyle` notification required by Android Auto (`CATEGORY_MESSAGE`, `SEMANTIC_ACTION_REPLY` with `RemoteInput`, `SEMANTIC_ACTION_MARK_AS_READ`, `setShowsUserInterface(false)`).
   - Uses explicit, non-exported `PendingIntent`s targeting `CaptureReplyReceiver` and `CaptureActionReceiver` (required for Android 14+ `FLAG_MUTABLE` safety).
3. **Voice Reply Receiver (`CaptureReplyReceiver`)**
   - Unexported `BroadcastReceiver` invoked by Android Auto when the driver finishes dictating.
   - Uses `goAsync()` to extract `RemoteInput.getResultsFromIntent(intent)`, apply a short-window duplicate-broadcast guard, write a `CaptureEntry` durably to Room (`PENDING`), refresh the notification silently so Android Auto clears its spinner and stays ready for the next idea, and enqueue `DeliveryDrainWorker`.
   - Never launches an `Activity`; runs cleanly with the phone locked and screen off.
4. **Local Store (`CaptureDatabase` / `CaptureRepository`)**
   - Room SQLite database storing every dictated note, its metadata, and its delivery state machine.
   - Exposes `Flow<List<CaptureEntry>>` to the phone UI and atomic state-transition helpers to the delivery worker.
5. **Delivery Pipeline (`DeliveryDrainWorker` + `DeliveryTransport`)**
   - `DeliveryTransport` is a narrow suspend interface (`suspend fun send(entry: CaptureEntry): DeliveryResult`).
   - v1 implementation: `MuseMailTransport` (authenticated SMTP over TLS sending to the configured Muse inbox).
   - Future Option B: `McpQueueTransport` can implement `DeliveryTransport` without touching capture, storage, or notification code.
   - `DeliveryDrainWorker` is a serialized `WorkManager` `CoroutineWorker` constrained to `NetworkType.CONNECTED` that drains `PENDING` and due `FAILED_RETRYABLE` rows in FIFO order with exponential backoff.
6. **Encrypted Configuration Store (`SecureConfigStore`)**
   - Stores SMTP host, port, TLS mode, username, app password/token, verified sender address, and Muse inbox address in Jetpack DataStore encrypted with Android Keystore-backed Tink AEAD.
7. **Phone UI (`MainActivity`, Jetpack Compose)**
   - History screen: chronological list of captures with status badges (`Pending`, `Sending`, `Sent`, `Retry scheduled`, `Failed`), expandable text, copy, manual retry, and delete.
   - Settings screen: Muse Mail configuration, "Send test capture" verification, notification trigger mode (`On Android Auto connect` / `Always ready`), battery optimization check, and `POST_NOTIFICATIONS` permission prompt.

### End-to-end data flow

```mermaid
flowchart LR
    AA["Android Auto Head Unit<br/>(Driver taps Reply & dictates)"]
    STT["Android Auto / Assistant STT<br/>(Device-locale auto-detect)"]
    RCV["CaptureReplyReceiver<br/>(goAsync, screen off)"]
    DB[("Room DB<br/>CaptureEntry: PENDING")]
    NOTIF["CaptureNotificationController<br/>(Silent refresh, no car reply)"]
    WM["WorkManager<br/>DeliveryDrainWorker<br/>(NetworkType.CONNECTED)"]
    SMTP["MuseMailTransport<br/>(SMTP STARTTLS/SMTPS)"]
    MUSE["Muse Inbox<br/>(Todo/Idea for later)"]
    UI["Phone Compose UI<br/>(Local history & status)"]

    AA --> STT --> RCV
    RCV --> DB
    RCV --> NOTIF
    RCV --> WM
    DB <--> WM
    WM --> SMTP --> MUSE
    DB --> UI
```

## Data model for local history and delivery states

Room database: `captures.db` (schema versioned, exported schemas enabled for migration tests).

### `captures` table (`CaptureEntry`)

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `TEXT PK` | UUIDv4 (or UUIDv7) generated on capture; serves as client `capture_id` / idempotency key. |
| `text` | `TEXT NOT NULL` | Verbatim UTF-8 dictated text (preserves accents, punctuation, mixed-language text). |
| `created_at_epoch_ms` | `INTEGER NOT NULL` | UTC epoch milliseconds when `RemoteInput` arrived. |
| `timezone_id` | `TEXT NOT NULL` | IANA timezone ID at capture time (e.g., `Europe/Madrid`) for accurate local time formatting. |
| `device_locales` | `TEXT NOT NULL` | Comma-separated BCP-47 tags from `LocaleList.getDefault()` at capture time (e.g., `es-ES,en-US`). |
| `source` | `TEXT NOT NULL` | `ANDROID_AUTO_REMOTE_INPUT` or `PHONE_MANUAL_TEST`. |
| `delivery_channel` | `TEXT NOT NULL` | `MUSE_MAIL` (future: `MCP_QUEUE`). |
| `delivery_state` | `TEXT NOT NULL` | Enum: `PENDING`, `SENDING`, `SENT`, `FAILED_RETRYABLE`, `FAILED_PERMANENT`. |
| `attempt_count` | `INTEGER NOT NULL` | Number of send attempts executed (starts at `0`). |
| `last_attempt_at_epoch_ms` | `INTEGER` | UTC timestamp of most recent send attempt. |
| `next_attempt_at_epoch_ms` | `INTEGER` | Earliest UTC timestamp for next retry (nullable). |
| `delivered_at_epoch_ms` | `INTEGER` | UTC timestamp when transport confirmed acceptance. |
| `provider_message_id` | `TEXT NOT NULL` | Deterministic RFC 5322 `Message-ID` computed at capture creation (used for dedupe). |
| `last_error_code` | `TEXT` | Classified code: `NO_NETWORK`, `TIMEOUT`, `SMTP_TEMP_4XX`, `SMTP_PERM_5XX`, `AUTH_FAILED`, `CONFIG_MISSING`, `TLS_ERROR`. |
| `last_error_detail` | `TEXT` | Sanitized diagnostic string (max 256 chars, never contains credentials or raw body). |

Indexes:
- `idx_captures_created_at` on `(created_at_epoch_ms DESC)` for history list queries.
- `idx_captures_drain_queue` on `(delivery_state, next_attempt_at_epoch_ms, created_at_epoch_ms ASC)` for FIFO worker draining.

### Delivery state machine

```mermaid
stateDiagram-v2
    [*] --> PENDING : RemoteInput persisted
    PENDING --> SENDING : Worker claims row
    SENDING --> SENT : Transport 250 OK
    SENDING --> FAILED_RETRYABLE : Network / Timeout / SMTP 4xx
    SENDING --> FAILED_PERMANENT : SMTP 5xx / Auth / Config / Retry budget exhausted
    FAILED_RETRYABLE --> SENDING : Backoff elapsed & network available
    FAILED_PERMANENT --> PENDING : User taps Retry in phone UI
    SENDING --> FAILED_RETRYABLE : Crash recovery (stale lock > 2 min)
```

Key invariants:
- `CaptureEntry` is committed to Room **before** any network operation or notification refresh.
- Deleting a `PENDING` or `FAILED_RETRYABLE` entry in the phone UI deletes the row inside a transaction so the worker skips it cleanly.
- On worker startup, any row stuck in `SENDING` with `last_attempt_at_epoch_ms` older than 2 minutes (e.g., process killed mid-socket write) is reset to `FAILED_RETRYABLE` and retried using the exact same `provider_message_id`.

## Notification lifecycle

Android Auto only displays `MessagingStyle` conversations that have an active notification with at least one non-user `Person` message, a `SEMANTIC_ACTION_REPLY` action with `RemoteInput`, and a `SEMANTIC_ACTION_MARK_AS_READ` action.

### Notification contract

- **Channel**: `automuse_capture` (`IMPORTANCE_DEFAULT` by default, silent sound, no vibration; tested in Phase 1 against `IMPORTANCE_HIGH` + silent if a given head unit filters `IMPORTANCE_DEFAULT` from the car notification shade).
- **Conversation identity**: Fixed notification ID (`1001`), static `Person` named `Muse` (`key = "muse_capture_bot"`), user `Person` named `Driver` (`key = "driver_self"`).
- **Prompt message**: A single short non-user message (e.g., `"Tap reply to capture a note for Muse."`) so Android Auto exposes the Reply action.
- **No instant reply**: After the driver dictates, the app does **not** append a new incoming message from `Muse` and never triggers a heads-up or TTS read-aloud.

### Lifecycle events

| Event | App behavior |
| --- | --- |
| **Android Auto connects** (`CarConnection` = `CONNECTION_TYPE_PROJECTION` or `ACTION_ENTER_CAR_MODE`) | Post (or refresh) notification `1001` silently (`setSilent(true)`, `setOnlyAlertOnce(true)`) so the capture conversation is immediately visible in Android Auto's notification center. |
| **Driver dictates via `RemoteInput`** | Persist `CaptureEntry` in Room, enqueue `DeliveryDrainWorker`, then update notification `1001` silently with `setOnlyAlertOnce(true)` (replacing/resetting the prompt state so Android Auto finishes its sending indicator and remains ready for another dictation later in the same drive). |
| **Driver taps Mark as Read** (`SEMANTIC_ACTION_MARK_AS_READ`) | Cancel notification `1001` for the remainder of the current drive (respect user intent; do not immediately re-post). Re-arm on next Android Auto connect or manual trigger in phone app. |
| **User dismisses notification** (`deleteIntent`) | Record dismissal for the current session; do not spam-repost. Re-arm on next Android Auto connect (or manual tap in phone app). |
| **Android Auto disconnects** (`CONNECTION_TYPE_NOT_CONNECTED` / `ACTION_EXIT_CAR_MODE`) | In `ON_CAR_CONNECT` mode, cancel notification `1001` to keep the phone notification shade clean. In `ALWAYS_READY` mode, keep it posted. Pending deliveries continue independently via `WorkManager`. |
| **Device reboot (`BOOT_COMPLETED`) / app update (`MY_PACKAGE_REPLACED`)** | `WorkManager` automatically resumes any pending queued deliveries once the device is unlocked (AFU). If `ALWAYS_READY` mode is enabled, re-post notification `1001` silently. Note: Direct Boot / Before First Unlock (BFU) is out of scope because credential-encrypted storage (Room + Keystore) is unavailable until first unlock; normal driving with a locked screen is After First Unlock (AFU). |
| **Missing `POST_NOTIFICATIONS` permission (API 33+)** | Phone UI displays an explicit banner prompting the user to grant notification permission; no silent failures. |

## Delivery design (Muse Mail v1 & Option B seam)

### Delivery channel decision

- **v1 candidate: Muse Mail** — direct authenticated SMTP submission (`STARTTLS` on port 587 or `SMTPS` on port 465) from a user-owned email address verified with Muse to the user's Muse inbox address. Zero server infrastructure to host, works with any standard mail provider (Fastmail, Gmail with App Password, custom domain), and requires no instant reply.
- **Option B (deferred): Own MCP queue** — an HTTP/MCP endpoint polled or consumed by Muse. Isolated behind the `DeliveryTransport` interface so switching or adding Option B requires implementing one class and a settings toggle, with no changes to capture, notification, or Room history.

### Muse Mail v1 fixed template

Headers:
- `From`: `<verified-sender-address>`
- `To`: `<muse-inbox-address>`
- `Date`: RFC 2822 timestamp matching `created_at_epoch_ms` in `timezone_id`
- `Message-ID`: `<aam-<capture_id>@<sender-domain>>`
- `X-AndroidAutoMuse-Capture-Id`: `<capture_id>`
- `Auto-Submitted`: `auto-generated`
- `Content-Type`: `text/plain; charset=UTF-8` (MIME transfer-encoding `quoted-printable` or `base64` for full Spanish/English Unicode fidelity)

Subject (fixed format):
```text
[AutoMuse] Car note - 2026-12-17 08:42
```
*(Local date/time derived from `created_at_epoch_ms` + `timezone_id`.)*

Body (fixed format):
```text
<verbatim dictated text>

---
source: AndroidAutoMuse
capture_id: <uuid>
captured_at: 2026-12-17T08:42:15+01:00
locales: es-ES,en-US
```

### Offline queue, retry, and backoff

- **Queueing**: Every capture enters Room as `PENDING`. `CaptureReplyReceiver` enqueues unique work `automuse_delivery_drain` (`ExistingWorkPolicy.KEEP`, with a trailing check at worker completion that re-enqueues if new `PENDING` rows arrived mid-run).
- **Network constraint**: `Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build()` so offline drives (tunnels, underground garages, airplane mode) incur zero wasted battery or retry budget.
- **Backoff schedule**: Exponential backoff on transient failures (`NO_NETWORK`, `TIMEOUT`, `SMTP_TEMP_4XX`):
  - Attempts 1–12: `30s`, `1m`, `2m`, `5m`, `10m`, `20m`, `30m`, then `1h` cap up to a 24-hour retry window.
  - Managed via `next_attempt_at_epoch_ms` in Room plus `WorkManager` `OneTimeWorkRequest` scheduled with `setInitialDelay(...)` for the earliest due row.
- **Permanent error fast-fail**: SMTP `5xx` permanent rejections (e.g., `535` auth failed, `550` mailbox unavailable), `TLS_ERROR`, and `CONFIG_MISSING` transition immediately to `FAILED_PERMANENT` to prevent account lockouts from repeated bad auth attempts. The user can inspect the sanitized error code in the phone UI, fix settings, and tap **Retry**.

### Deduplication and idempotency

1. **Broadcast-layer dedupe**: `CaptureReplyReceiver` ignores an incoming `RemoteInput` if an identical trimmed text was already persisted from `ANDROID_AUTO_REMOTE_INPUT` within the last 3 seconds (guards against double-dispatched broadcasts without blocking intentional repeat notes later).
2. **Serialized draining**: Unique `WorkManager` job (`automuse_delivery_drain`) ensures only one worker drains the queue at a time.
3. **Transport-layer idempotency**: `provider_message_id` (`<aam-<capture_id>@<sender-domain>>`) is generated once at capture creation and persisted in Room before the first send attempt. If the connection drops after SMTP `DATA` acceptance and the worker retries, the retried email carries the exact same `Message-ID` and `X-AndroidAutoMuse-Capture-Id`, allowing both mail servers and Muse's mail ingestion pipeline to deduplicate safely.

## Optional LSPosed module (root enhancement)

- Module: `:lsposed-module` (standalone APK, not required for non-root users).
- Scope: `xposedscope` strictly pinned to `com.google.android.projection.gearhead`.
- Behavior: Hooks `PackageManager.getInstallSourceInfo(String)` (API 30+) and `PackageManager.getInstallerPackageName(String)` inside the `gearhead` process. When and only when the target package matches AndroidAutoMuse's exact application ID, returns `com.android.vending` as the initiating/installing/originating package. All other packages pass through untouched.
- Failure mode: Any reflection/hook mismatch (e.g., after a `gearhead` update) catches exceptions cleanly, logs a concise diagnostic via `XposedBridge.log`, and never crashes `gearhead`.
- Maintenance: Re-verify after Android Auto (`gearhead`) updates using the checklist in Phase 5.

## Privacy and security notes

- **Minimal permissions**:
  - Required: `POST_NOTIFICATIONS` (API 33+), `INTERNET`, `ACCESS_NETWORK_STATE`, `RECEIVE_BOOT_COMPLETED`.
  - Explicitly omitted: `RECORD_AUDIO`, `ACCESS_FINE_LOCATION`, `READ_CONTACTS`, `READ_CALL_LOG`.
- **Credential protection**: SMTP credentials and addresses live only in Tink AEAD-encrypted DataStore backed by the Android Keystore (`AES256_GCM`). Credentials are never written to `SharedPreferences` in plaintext, Room, or Logcat.
- **Transport security**: Strict TLS (`STARTTLS` required or `SMTPS`) with hostname verification enabled (`mail.smtp.ssl.checkserveridentity=true`). Plaintext SMTP fallback is disabled.
- **Backup & extraction hardening**: `android:allowBackup="false"` and explicit `dataExtractionRules` / `fullBackupContent` excluding both the encrypted config store and `captures.db` from cloud backup and ADB device transfer.
- **IPC / Intent safety**: `CaptureReplyReceiver` and `CaptureActionReceiver` are `android:exported="false"` and referenced via explicit `ComponentName` `PendingIntent`s. Even with `FLAG_MUTABLE` (required by `RemoteInput`), third-party apps cannot forge or inject captures.
- **Logging hygiene**: Release builds enable R8 minification and strip debug logging. Dictated text and credentials are never emitted to Logcat in release builds.
- **Local data control**: Users can delete individual entries or clear all `SENT` history from the phone UI at any time. No analytics or third-party telemetry SDKs are included.

## Testing strategy

### Automated tests (JVM & Android instrumentation)

- **Room & state machine**: Insert, FIFO drain query ordering, `PENDING -> SENDING -> SENT / FAILED_RETRYABLE / FAILED_PERMANENT` transitions, crash-recovery reset of stale `SENDING` rows, and 3-second duplicate-broadcast suppression.
- **Muse Mail transport**: Local mock SMTP server (e.g., GreenMail / SubEthaSMTP) verifying TLS requirement, fixed subject/body template, RFC 5322 `Message-ID` & `X-AndroidAutoMuse-Capture-Id` stability across retries, UTF-8 preservation (Spanish diacritics and mixed-language strings), and `4xx` vs `5xx` error classification.
- **WorkManager queue**: `WorkManagerTestInitHelper` tests validating `NetworkType.CONNECTED` deferral, exponential backoff scheduling, single-worker serialization, and drain re-triggering when new captures arrive mid-run.
- **Notification contract**: Robolectric / instrumentation tests verifying `MessagingStyle`, `CATEGORY_MESSAGE`, `SEMANTIC_ACTION_REPLY` + `RemoteInput`, `SEMANTIC_ACTION_MARK_AS_READ`, `setShowsUserInterface(false)`, and explicit non-exported receiver `PendingIntent`s.

### Desktop Head Unit (DHU) test matrix

Run with Android Auto Head Unit Server + DHU v2.x against a physical Android 14/15 test device:

| Scenario | Pass criteria |
| --- | --- |
| Car connect notification appearance | Notification `1001` appears in AA notification center within 5s of DHU connect without triggering loud phone audio. |
| Single voice capture (screen off, phone locked) | Dictated text arrives via `RemoteInput`, persists in Room, screen remains off, phone remains locked. |
| Multiple captures in one session | 3 consecutive replies during one DHU session all persist cleanly; notification refreshes silently without read-aloud replies. |
| Offline capture + reconnect | Airplane mode / network disabled during dictation -> stored as `PENDING` -> network restored -> auto-delivered to Muse Mail with no duplicate emails. |
| Mark as read & swipe dismiss | Notification stays dismissed for remainder of session; re-appears on next DHU connect. |
| Car disconnect | Notification clears in `ON_CAR_CONNECT` mode; stays in `ALWAYS_READY` mode. |

### Real-car validation

- Wired and wireless Android Auto (where supported by target head unit).
- Phone locked, screen off, kept in pocket/console across a 20–30 minute drive to exercise Android Doze and App Standby.
- Verify no audio-focus disruption while music/podcasts and Google Maps navigation prompts are active.
- Verify install-source visibility on the target device (baseline non-root sideload; plus rooted device with `:lsposed-module` if Android 14+ hides the sideloaded app).

### Language dictation matrix (Spanish / English / mixed)

Verify with device language settings configured for the user's normal bilingual setup (e.g., Spanish primary + English secondary in Android / Google Assistant voice settings):

| Test set | Examples / checks |
| --- | --- |
| Pure Spanish | Accented characters, `ñ`, inverted punctuation (`¿`, `¡`), natural driving phrasing. |
| Pure English | Technical nouns, reminders, dates/numbers. |
| Mixed Spanish + English (code-switching) | e.g., *"Revisar el pull request de AndroidAutoMuse antes del release"* — verify STT auto-detect behavior, verify `device_locales` metadata is logged, and confirm zero UTF-8 corruption from `RemoteInput` -> Room -> SMTP -> Muse inbox. |

## Implementation phases (1:1 with GitHub sub-issues)

### Phase 1: Project scaffold and Android Auto voice reply spike (Route A)

- **Goal**: Prove end-to-end Route A voice dictation (`MessagingStyle` + `RemoteInput`) on DHU and in a real car with the phone locked and screen off, and check target-device install-source filtering early.
- **Scope**: Native Kotlin Gradle workspace (`:app`), `automotive_app_desc.xml`, `POST_NOTIFICATIONS` permission handling, `CaptureNotificationController` posting the minimal `MessagingStyle` notification (`SEMANTIC_ACTION_REPLY` + `SEMANTIC_ACTION_MARK_AS_READ`), unexported `CaptureReplyReceiver` logging/displaying the last captured reply on a minimal debug screen.
- **Acceptance gates**:
  - Voice reply triggered from DHU delivers UTF-8 text to `CaptureReplyReceiver` while phone is locked with screen off.
  - Real-car smoke test confirms notification appears (or documents install-source block requiring Phase 5 on rooted devices) and captures voice text without waking/unlocking the phone.
  - No audio-focus breakage or unwanted reply read-aloud in the car.
- **Verification**: DHU smoke test + real-car smoke test + Robolectric notification-contract unit test.
- **Dependencies**: None.
- **Risks**: OEM/Android 14+ install-source filter may hide the sideloaded notification in a real car (mitigated by testing early and scoping Phase 5); `IMPORTANCE_DEFAULT` vs `IMPORTANCE_HIGH` channel visibility quirks across head units.

### Phase 2: Local capture history, data model, and phone UI

- **Goal**: Establish Room as the local source of truth for all dictated entries and build the phone UI for viewing and managing capture history.
- **Scope**: Room schema (`CaptureEntry`, `DeliveryState`, indexes, exported schemas), `CaptureRepository` with atomic state transitions, 3-second duplicate-broadcast guard in `CaptureReplyReceiver` using `goAsync()`, Jetpack Compose history screen (chronological list, state badges, copy text, delete, clear sent, manual test capture button).
- **Acceptance gates**:
  - Every `RemoteInput` reply persists durably to Room before receiver completion, even with screen off.
  - History survives app force-stop and device reboot.
  - Duplicate broadcast within 3s is suppressed; distinct captures in the same drive are all stored in order.
  - Phone UI renders UTF-8 text cleanly and supports copy, delete, and manual test entry creation.
- **Verification**: Room DAO & state-machine unit/instrumentation tests + Compose UI smoke test + DHU multi-capture test.
- **Dependencies**: Phase 1.
- **Risks**: `BroadcastReceiver.goAsync()` 10-second execution limit under cold-start load (mitigated by keeping the DB write minimal and delegating network work to `WorkManager`).

### Phase 3: Notification lifecycle and Android Auto session management

- **Goal**: Make the capture notification reliably present when driving begins, quiet across repeated captures, and well-behaved across dismissal, disconnect, and reboot.
- **Scope**: `CarSessionMonitor` (`CarConnection` / car-mode detection), configurable trigger mode (`ON_CAR_CONNECT` vs `ALWAYS_READY`), post-reply silent refresh (multi-capture per drive), `SEMANTIC_ACTION_MARK_AS_READ` and `deleteIntent` session suppression, `BOOT_COMPLETED` and `MY_PACKAGE_REPLACED` receivers, OEM battery-optimization status indicator in settings.
- **Acceptance gates**:
  - Connecting to DHU / car posts the capture notification automatically in `ON_CAR_CONNECT` mode and removes it on disconnect.
  - Three sequential captures in one drive work without re-opening the phone or triggering heads-up/audio spam.
  - Mark-as-read and swipe dismissal keep the notification dismissed for the current drive and re-arm on the next car connect.
  - Rebooting the phone restores `ALWAYS_READY` notification (post-unlock) and preserves pending queue state.
- **Verification**: DHU lifecycle matrix (connect, multi-reply, mark-as-read, dismiss, disconnect, reboot) + real-car drive test.
- **Dependencies**: Phase 1, Phase 2.
- **Risks**: OEM aggressive background kills delaying `CarConnection` triggers (mitigated by offering `ALWAYS_READY` mode and surfacing an optional battery-unrestricted shortcut).

### Phase 4: Muse Mail v1 delivery, offline queue, and idempotent retries

- **Goal**: Deliver captured notes reliably to Muse via Muse Mail (authenticated SMTP) with encrypted config, offline queueing, exponential backoff, and end-to-end deduplication.
- **Scope**: `DeliveryTransport` interface, `MuseMailTransport` (SMTP `STARTTLS`/`SMTPS` with strict TLS verification, fixed RFC 5322 subject/body template, UTF-8 encoding, deterministic `Message-ID` & `X-AndroidAutoMuse-Capture-Id`), Tink AEAD + Keystore `SecureConfigStore`, settings UI (SMTP config + verified sender + Muse inbox + "Send test note"), `WorkManager` FIFO `DeliveryDrainWorker` (`NetworkType.CONNECTED`, exponential backoff, 4xx vs 5xx error classification, stale `SENDING` crash recovery, manual retry from UI), `allowBackup="false"` and backup exclusion rules.
- **Acceptance gates**:
  - Captured note arrives in the Muse inbox matching the fixed template with valid UTF-8 and deterministic `Message-ID`.
  - Captures taken offline queue as `PENDING` and auto-deliver once connectivity returns, producing zero duplicate emails even across simulated timeouts/retries.
  - Auth (`535`) and permanent (`5xx`) errors fail fast to `FAILED_PERMANENT` with a clear sanitized status and working manual **Retry** button.
  - No credentials or capture bodies appear in plaintext storage, backups, or release logs.
- **Verification**: Mock SMTP tests (TLS, template, UTF-8, dedupe, 4xx/5xx) + WorkManager offline/retry tests + live end-to-end test into the real Muse Mail inbox.
- **Dependencies**: Phase 2, Phase 3.
- **Risks**: Mail provider SMTP rate limits or app-password quirks (mitigated by testing with the target provider and fast-failing auth errors); SMTP server rewriting `Message-ID` (mitigated by using `<aam-<capture_id>@<sender-domain>>` plus `X-AndroidAutoMuse-Capture-Id`).

### Phase 5: Optional LSPosed installer-source spoof (root enhancement)

- **Goal**: Allow rooted users on Android 14+ to surface sideloaded AndroidAutoMuse in Android Auto via a tightly scoped installer-source spoof without modifying the main non-root APK.
- **Scope**: Separate `:lsposed-module` Gradle subproject and APK, Xposed scope locked to `com.google.android.projection.gearhead`, hooks on `getInstallSourceInfo` (API 30+) and `getInstallerPackageName` returning `com.android.vending` strictly for AndroidAutoMuse's package ID, exception-safe fallback logging, post-`gearhead`-update verification checklist.
- **Acceptance gates**:
  - On a rooted Android 14+ device where plain sideloading is filtered by Android Auto, enabling `:lsposed-module` makes AndroidAutoMuse appear and accept voice replies in Android Auto.
  - Other sideloaded apps and non-`gearhead` processes show zero behavioral change.
  - Main `:app` APK builds and installs cleanly on non-root devices with zero Xposed dependencies or metadata.
- **Verification**: Rooted device + LSPosed scope check + DHU/real-car test + non-root regression check + `adb shell dumpsys package` / log verification.
- **Dependencies**: Phase 1 (can run in parallel with Phases 3–4 once package ID is finalized).
- **Risks**: Android Auto updates may change or obfuscate installer checks (mitigated by fail-safe hooks and documented post-update verification).

### Phase 6: End-to-end hardening, language matrix, and daily-use trial

- **Goal**: Validate locked-phone reliability and multilingual dictation across real drives, harden release builds, and execute the decision gates for Route B and Option B.
- **Scope**: Complete automated test suite, full DHU + real-car + locked-phone/Doze test pass, Spanish/English/mixed dictation matrix, R8/ProGuard release hardening and log/privacy audit, 1–2 week daily-use driving trial with a written evaluation recording:
  1. Whether Route A notification-start friction is acceptable or Route B (Car App Library templated messaging via Play internal testing) should be opened as a follow-up plan.
  2. Whether Muse Mail v1 meets latency/ingestion needs or Option B (own MCP queue) should be built next.
- **Acceptance gates**:
  - 100% pass across DHU matrix, real-car locked-phone/Doze drives, and Spanish/English/mixed UTF-8 fidelity checks.
  - Zero lost captures across at least 10 real drives (including offline/poor-signal segments).
  - Release APK passes privacy/security checklist (minimal permissions, R8 log stripping, no backup leakage, strict TLS).
  - Written trial summary recording the Route A vs Route B and Muse Mail vs MCP queue decisions.
- **Verification**: Automated CI test suite + completed DHU/real-car/language test logs + daily-use trial report.
- **Dependencies**: Phases 1–4 (and Phase 5 if target test device requires root spoof).
- **Risks**: Bilingual code-switching STT accuracy depends on Google Assistant's recognizer rather than app code (mitigated by documenting optimal device voice settings rather than introducing custom STT).

## Risks and open questions

1. **Install-source filtering variance**: Exact Android Auto filtering behavior varies across Android 14/15 builds, Play Services, and OEM ROMs. *Action*: Verify on the target device in Phase 1 before finalizing whether Phase 5 is required for daily use.
2. **Notification importance vs intrusiveness**: Some Android Auto head units hide `IMPORTANCE_DEFAULT` messaging notifications or require `IMPORTANCE_HIGH` to appear reliably in the car notification tray. *Action*: Test silent `IMPORTANCE_DEFAULT` vs silent `IMPORTANCE_HIGH` in Phase 1/3 on DHU and the real head unit.
3. **OEM background execution limits**: Aggressive OEM battery savers can delay `CarConnection` observers or `WorkManager` retries when the screen is off. *Action*: Provide `ALWAYS_READY` notification mode plus a non-intrusive battery-optimization check in Phase 3.
4. **Mixed Spanish/English dictation quality**: Google Assistant's bilingual auto-detection can mis-transcribe mid-sentence language switches. *Action*: Measure systematically in Phase 6 using device language settings; keep app STT-agnostic.
5. **Muse Mail ingestion formatting & provider nuances**: Confirm the exact verified sender address, Muse inbox parsing expectations (subject prefix / footer metadata), and whether the chosen SMTP provider preserves client `Message-ID` headers. *Action*: Validate with a live test message in Phase 4.
6. **Route B and Option B promotion criteria**: Deferred intentionally until Phase 6 daily-use data exists, avoiding premature complexity (Play internal testing setup or hosting an MCP queue server) if Route A + Muse Mail already work smoothly.
