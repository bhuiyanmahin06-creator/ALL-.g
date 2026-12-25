# Independent Code & Design Audit Report — G1–G8 (`v1.0.0`)

**Audit Deliverable:** `G01_G08_INDEPENDENT_CODE_AUDIT_REPORT_v1.0.0.md`  
**Task Mode:** AUDIT ONLY — NO SOURCE FILES MODIFIED

---

## 1. Audit Identity

| Field | Value |
|---|---|
| Archive Filename (on disk) | `Local_Voice_G01-G08_Core_Code_Design_Clean_v1.0.2 (1).zip` *(browser-suffix copy of `Local_Voice_G01-G08_Core_Code_Design_Clean_v1.0.2.zip`)* |
| Expected SHA-256 | `8c95c58b47b57eaec750dd9b39b74f690f96f914c3b91c89e79bba17a576141e` |
| Computed SHA-256 (pre- & post-audit) | `8c95c58b47b57eaec750dd9b39b74f690f96f914c3b91c89e79bba17a576141e` (**EXACT MATCH**) |
| Archive Size | ~1.2 MB compressed / `3,040,043` bytes uncompressed |
| ZIP Integrity (`unzip -t`) | PASS — `No errors detected in compressed data` |
| Safety Checks | Duplicates: `0`; Unsafe/traversal paths: `0`; Symlinks: `0`; Executable-bit entries: `18` |
| Extracted File Count | `529` files (`CORE_DESIGN: 5`, `G01: 74`, `G02: 99`, `G03: 27`, `G04: 94`, `G05: 68`, `G06: 44`, `G07: 89`, `G08: 8`, `APP_SOURCE: 21`) |
| Embedded Archive | `CORE_DESIGN/Local_Voice_24_Prompts_Core_Design_v2.2.0.zip` (`160,236` bytes, SHA-256 `81c0f29403a8759bb4822a51bd11e79dbc3bd962ace07a55b2f6ec31eb68409b`, `testzip=None`, `26` files) |
| Audit Date | `2026-12-25` |
| Read-Only Extraction | `/tmp/lv_audit_ro` (untouched) & `/tmp/lv_audit_embedded_ro` |
| Disposable Test Sandbox | `/tmp/lv_audit_run` |
| Host Toolchain | Node.js `v22.24.0` (matches `.nvmrc`), Python `3.11.2` (matches `.python-version`), `bash`, `openssl`; **`java`, `javac`, `kotlinc`, `gradle` NOT installed** |
| Original Source Modified? | **NO — original ZIP SHA-256 verified unchanged after audit.** |

---

## 2. Executive Result

**Recommendation:** **`CHANGES_REQUIRED_BEFORE_G09`**

*Note: This is an independent audit recommendation, not owner approval.*

**Why:** G1–G8 contain strong security/contract design discipline in several areas (e.g., `CatalogueTrustVerifier.kt`, `ByokClientService.kt`, EN/BN `strings.xml` parity, clean manifest separation for `feature/ime` vs `core/audio-hardware`). However, the attached archive **cannot assemble or compile into a working Android application** and exhibits multiple **confirmed P0/P1 blockers**:
1. **Incompatible G03 baseline (`v1.0.3` packaged instead of `v1.0.8`):** `G04`, `G05`, `G06`, and `G07` reference **48+ unresolved `com.localvoice.core.securitydata.*` / `com.localvoice.feature.shell.*` symbols**, and **18 of 20 G04 integration patches target files that do not exist** in `G03/Native_App_Shell_and_Local_Data_v1.0.3/`.
2. **Confirmed Android runtime crypto failure:** `AndroidKeyStoreProvider` sets `setRandomizedEncryptionRequired(true)` while `AesGcmEnvelopeCipher` passes an app-generated IV, causing guaranteed `InvalidKeyException` on Android hardware Keystore.
3. **Cross-package Gradle/SDK/catalog incompatibilities:** `G04` uses flat `compileSdkMinor = 1` (explicitly forbidden by P08's `LocalVoiceVersionPolicyPlugin`), `G05`/`G06`/`G07` use `compileSdk = 36` instead of `37.1`, `G07` P19/P20 reference missing `libs.plugins.ksp` and `libs.androidx.room.compiler` catalog aliases, and `G03/core/security-data` omits Room's annotation processor.
4. **Incomplete native build & integration logic:** `P15` references a missing `src/main/cpp/CMakeLists.txt` (and lacks `whisper.h`/source), `P16` has only a C header spec with no JNI `.cpp` or `CMakeLists.txt`, and `LocalLlmSlotRegistry.onModelInstalled()` silently drops first-time installs.
5. **Security & scope gaps in `APP_SOURCE`:** Undocumented React/Express web app (`server.ts`) has SSRF/redirect-following credential-forwarding risks and unbounded response reads.

---

## 3. Findings Summary

| Severity | Confirmed | Risk / Gap / Blocked | Total |
|---|---:|---:|---:|
| **P0 / CRITICAL** | 2 | 0 | **2** |
| **P1 / HIGH** | 7 | 1 | **8** |
| **P2 / MEDIUM** | 5 | 2 | **7** |
| **P3 / LOW** | 3 | 1 | **4** |
| **Total** | **17** | **4** | **21** |

*By classification:* `CONFIRMED BUG`: 7 | `DESIGN/CONTRACT CONFLICT`: 4 | `BUILD/INTEGRATION BLOCKER`: 4 | `SECURITY RISK`: 2 | `MISSING IMPLEMENTATION`: 2 | `TEST-COVERAGE GAP`: 1 | `ENVIRONMENT BLOCKER`: 1

---

## 4. Detailed Findings Register

### F-001 — Incompatible G03 Baseline (`v1.0.3` Packaged vs. `v1.0.8` Expected by G04–G07)
- **Severity / Type:** `P0 / CRITICAL` — `BUILD/INTEGRATION BLOCKER` (Confirmed)
- **Affected Group / Module / Paths:** G03 (`P10`/`M03`, `P11`/`M04`), G04 (`P12`/`P13`), G05 (`P14`), G06 (`P17`), G07 (`P19`/`P20`):
  - `CORE_DESIGN/G04_inherited_constraints.json`
  - `G03/Native_App_Shell_and_Local_Data_v1.0.3/production/core/security-data/src/main/kotlin/com/localvoice/core/securitydata/datastore/ProtoDataStoreBlockedMarker.kt`
  - `G04/Implementation_and_Recording_Controls_v1.0.4/integration/M03_recording_settings_extension/patches/P10_M03/*.patch` & `P11_M04/*.patch`
  - `G04/Implementation_and_Recording_Controls_v1.0.4/integration/P23_G09/src/main/kotlin/com/localvoice/app/integration/M03M04ShellPreferencesAdapter.kt`
  - `G05/Model_Whisper_v1.0.0/stages/P14/integration/P23_G09/src/main/kotlin/com/localvoice/app/integration/P14ModelsHubBinding.kt`
  - `G06/Local_LLM_BYOK_v1.0.2/stages/P17/integration/P23_G09/P17ByokBinding.kt`
  - `G07/Writing_Experience_v1.0.4/stages/P19/.../P19PersonalizationRoomDatabase.kt`, `P20/.../DataControlsService.kt`, `P20/integration/P23_G09/*.kt`
- **Symbol / Evidence:** Static cross-package symbol resolution across all production/integration Kotlin files found **48 genuinely unresolved `com.localvoice.*` imports** targeting missing G03 `v1.0.8` APIs (`32` in `com.localvoice.core.securitydata.*` including `SecurePreferencesRepository`, `ProtoPreferencesBackend`, `EncryptedSecretStore`, `KeyLifecycleManager`, `SafeOperationalLogger`, `LogRedactor`, `StorageGuard`, `BackupExclusionPolicy`; `16` in `com.localvoice.feature.shell.*` including `ShellPreferencesPort`, `ShellStateController`, `ShellRecordingPreferences`, `ShellDestinationContribution`, `ShellDispatchers`). Furthermore, **18 of 20** patches in `G04/.../M03_recording_settings_extension/patches/` target files that **do not exist** in `G03 v1.0.3` (only `strings.xml` and `values-bn/strings.xml` exist).
- **Expected:** Per `CORE_DESIGN/G04_inherited_constraints.json` (`inheritedPredecessors`), G04 expects `Local_Voice_G03_Native_App_Shell_and_Local_Data_v1.0.8.zip` (and `G01 v1.1.6`, `G02 v1.0.2`). All downstream modules must compile cleanly against one consistent G03 snapshot.
- **Actual / Impact:** Total cross-package compilation failure across G04, G05, G06, and G07 integration/production boundaries. Also `ProtoDataStoreBlockedMarker.kt` marks Proto DataStore as blocked in `G03 v1.0.3`.
- **Root Cause:** Mixed/mismatched release assembly: an older/blocked `G03 v1.0.3` directory was bundled alongside `G04 v1.0.4`–`G07 v1.0.4` built against `G03 v1.0.8`.
- **Suggested Direction:** Reconcile the baseline to the exact approved G03 release (`v1.0.8` or migrated equivalent) and ensure all G04 patches and G05–G07 imports resolve cleanly against a single canonical `core/security-data` and `feature/shell` tree.
- **Confidence:** `HIGH` (verified via automated file-existence and import/symbol scan).

### F-002 — `AndroidKeyStoreProvider` + `AesGcmEnvelopeCipher` Guaranteed Runtime `InvalidKeyException`
- **Severity / Type:** `P0 / CRITICAL` — `CONFIRMED BUG`
- **Affected Group / Module / Paths:** G03 (`P11` / `M04`):
  - `G03/Native_App_Shell_and_Local_Data_v1.0.3/production/core/security-data/src/main/kotlin/com/localvoice/core/securitydata/crypto/AndroidKeyStoreProvider.kt` (`L88`, `L43–L46`, `L97`)
  - `G03/Native_App_Shell_and_Local_Data_v1.0.3/production/core/security-data/src/main/kotlin/com/localvoice/core/securitydata/crypto/AesGcmEnvelopeCipher.kt` (`L45`, `L48`)
- **Symbol / Evidence:** `AndroidKeyStoreProvider.generateAes256GcmKey()` calls `.setRandomizedEncryptionRequired(true)` (`L88`), while `AesGcmEnvelopeCipher.encrypt()` generates `iv` via `secureRandom.nextBytes(iv)` (`L45`) and passes it into `cipher.init(Cipher.ENCRYPT_MODE, secretKey, GCMParameterSpec(GCM_TAG_BITS, iv))` (`L48`). Separately, `rotateMasterKey()` (`L43–L46`) updates `@Volatile private var currentAlias` only in RAM without persistence, and `catch (_: StrongBoxUnavailableException)` (`L97`) does not catch `ProviderException`.
- **Expected:** Hardware-backed AES-256-GCM encryption/decryption and key rotation must succeed and survive process restarts on Android API 26+.
- **Actual / Impact:** On Android, providing an explicit IV to `Cipher.init(ENCRYPT_MODE, key, GCMParameterSpec)` for an AndroidKeyStore key created with `randomizedEncryptionRequired = true` throws `InvalidKeyException: Caller-provided IV not permitted`. Rotated key aliases revert to `${keyAliasPrefix}_v1` after restart.
- **Root Cause:** Design mismatch between JCE-style caller-supplied IV logic (tested only on JVM fakes) and AndroidKeyStore policy; missing persistent storage for active key alias.
- **Suggested Direction:** Let AndroidKeyStore generate the IV on `ENCRYPT_MODE` and read `cipher.iv` afterward (or handle keystore vs software providers explicitly), persist the active key alias across restarts, and handle StrongBox fallback errors broadly.
- **Confidence:** `HIGH` (deterministic Android Keystore contract behavior visible directly in source).

### F-003 — `compileSdk` & DSL Policy Conflict Across G01–G07
- **Severity / Type:** `P1 / HIGH` — `BUILD/INTEGRATION BLOCKER` (Confirmed)
- **Affected Group / Module / Paths:**
  - `G02/Implementation_and_Feasibility_v1.0.3/P08_IMPLEMENTATION/production/templates/root/build-logic/src/main/kotlin/LocalVoiceVersionPolicyPlugin.kt` (`L16–L18`, `L42–L49`)
  - `G04/Implementation_and_Recording_Controls_v1.0.4/production/core/audio-hardware/build.gradle.kts` (`L11–L12`)
  - `G04/Implementation_and_Recording_Controls_v1.0.4/production/feature/ime/build.gradle.kts` (`L11–L12`)
  - `G05/Model_Whisper_v1.0.0/stages/P14/production/core/model-downloader/build.gradle.kts` (`L9`)
  - `G05/Model_Whisper_v1.0.0/stages/P15/production/core/speech-whisper/build.gradle.kts` (`L7`)
  - `G06/Local_LLM_BYOK_v1.0.2/stages/P16/production/core/llm-local/build.gradle.kts` (`L8`)
  - `G06/Local_LLM_BYOK_v1.0.2/stages/P17/production/core/llm-byok/build.gradle.kts` (`L8`)
  - `G07/Writing_Experience_v1.0.4/stages/P18/production/feature/writing-modes/build.gradle.kts` (`L8`)
  - `G07/Writing_Experience_v1.0.4/stages/P19/production/feature/personalization/build.gradle.kts` (`L9`)
  - `G07/Writing_Experience_v1.0.4/stages/P20/production/feature/privacy-history/build.gradle.kts` (`L9`)
- **Symbol / Evidence:** P08's `LocalVoiceVersionPolicyPlugin` throws `GradleException` on flat `compileSdkMinor` (`L16–L18`). Yet both G04 modules declare `compileSdk = 37` + `compileSdkMinor = 1`. All seven Android modules across G05, G06, and G07 declare `compileSdk = 36`. Also only G03 applies `id("localvoice.foundation")`; G04–G07 do not.
- **Expected:** `G01/Design_Foundation_v1.1.12/docs/P02/P02_GRADLE_PROJECT_MAP.md` (`SDK Baseline Policy`, `CR-P01-D02-TD01-001_v1.0.1.md`) mandates `compileSdk { version = release(37) { minorApiLevel = 1 } }` for every Android module in G02–G07.
- **Actual / Impact:** Gradle configuration fails policy validation on G04 and produces inconsistent SDK baselines (`36` vs `37.1`) across G05–G07.
- **Root Cause:** G04–G07 were not migrated to the `2026-12-24` `compileSdk 37.1` typed DSL amendment in `G01 v1.1.12`.
- **Suggested Direction:** Standardize all Android `build.gradle.kts` files to the single locked `compileSdk` DSL and apply P08's convention plugin uniformly during assembly.
- **Confidence:** `HIGH`.

### F-004 — Missing Version Catalog Aliases (`ksp`, `androidx.room.compiler`) & Missing Room Processor in G03
- **Severity / Type:** `P1 / HIGH` — `BUILD/INTEGRATION BLOCKER` (Confirmed)
- **Affected Group / Module / Paths:**
  - `G02/Implementation_and_Feasibility_v1.0.3/P08_IMPLEMENTATION/production/templates/root/gradle/libs.versions.toml`
  - `G07/Writing_Experience_v1.0.4/stages/P19/production/feature/personalization/build.gradle.kts` (`L4`, `L46`)
  - `G07/Writing_Experience_v1.0.4/stages/P20/production/feature/privacy-history/build.gradle.kts` (`L4`, `L45`)
  - `G03/Native_App_Shell_and_Local_Data_v1.0.3/production/core/security-data/build.gradle.kts` (`L30`)
  - `G03/Native_App_Shell_and_Local_Data_v1.0.3/production/core/security-data/src/main/kotlin/com/localvoice/core/securitydata/db/LocalVoiceCoreDatabase.kt` (`L43–L45`)
- **Symbol / Evidence:** `P19` and `P20` declare `alias(libs.plugins.ksp)` and `ksp(libs.androidx.room.compiler)`, neither of which is defined in P08's canonical `libs.versions.toml`. Additionally, `G03`'s `core/security-data/build.gradle.kts` includes `implementation(libs.androidx.room.runtime)` (`L30`) without any Room compiler (`ksp`/`kapt`/`annotationProcessor`), and `LocalVoiceCoreDatabase` sets `exportSchema = false` (`L43`). No Room exported schema JSONs exist in G07 either.
- **Expected:** Every `libs.*` alias used by modules must exist in P08's canonical version catalog, and every Room `@Database` module must invoke Room's code generator to emit `*_Impl` classes and migration schemas.
- **Actual / Impact:** Gradle sync fails on `P19`/`P20`; `LocalVoiceCoreDatabase` crashes at runtime on instantiation due to missing generated `_Impl`.
- **Root Cause:** Version catalog lacked KSP/Room compiler pins; G03 omitted Room compiler wiring.
- **Suggested Direction:** Add pinned KSP and `room-compiler` entries to P08's canonical catalog, wire Room processing into `core/security-data`, and generate/check in exported Room schemas.
- **Confidence:** `HIGH`.

### F-005 — Missing Native CMake/Source & JNI Implementation in P15 (`whisper.cpp`) and P16 (`llama.cpp`)
- **Severity / Type:** `P1 / HIGH` — `MISSING IMPLEMENTATION` (Confirmed)
- **Affected Group / Module / Paths:**
  - `G05/Model_Whisper_v1.0.0/stages/P15/production/core/speech-whisper/build.gradle.kts` (`L24`)
  - `G05/Model_Whisper_v1.0.0/stages/P15/production/core/speech-whisper/src/main/cpp/` (contains only `whisper_jni.cpp`)
  - `G06/Local_LLM_BYOK_v1.0.2/stages/P16/production/core/llm-local/src/main/cpp/` (contains only `llama_jni_contract_spec.h`)
  - `G06/Local_LLM_BYOK_v1.0.2/stages/P16/production/core/llm-local/src/main/kotlin/com/localvoice/core/llmlocal/LlamaCppNativePort.kt` (`L54`)
- **Symbol / Evidence:** `P15`'s `build.gradle.kts` specifies `externalNativeBuild { cmake { path = file("src/main/cpp/CMakeLists.txt") } }` (`L24`), but `CMakeLists.txt` and `whisper.h`/upstream `whisper.cpp` sources are absent from `src/main/cpp/`. `P16` contains only `llama_jni_contract_spec.h` (no `.cpp` JNI bridge, no `CMakeLists.txt`, no `externalNativeBuild.cmake.path`, and no concrete `LlamaCppNativePort` class implementing `System.loadLibrary`).
- **Expected:** Per `Master_Architecture_v3.1.0.md` §6.1 and `P02_GRADLE_PROJECT_MAP.md`, runtime native code ships inside the signed app (`core/speech-whisper` and `core/llm-local`).
- **Actual / Impact:** Neither Whisper nor local LLM inference can build natively or execute on an Android device from this archive alone.
- **Root Cause:** Native source/CMake build definitions and the P16 JNI bridge were deferred/omitted from the clean package.
- **Suggested Direction:** Supply `CMakeLists.txt`, pinned upstream `whisper.cpp`/`llama.cpp` fetch-or-vendor build rules, and the concrete `LlamaCppNativePort` JNI wrapper before Android native compilation.
- **Confidence:** `HIGH`.

### F-006 — `LocalLlmSlotRegistry.onModelInstalled()` Silently Drops First-Time Model Installs
- **Severity / Type:** `P1 / HIGH` — `CONFIRMED BUG`
- **Affected Group / Module / Path:** G06 (`P16` / `M13`):
  - `G06/Local_LLM_BYOK_v1.0.2/stages/P16/production/core/llm-local/src/main/kotlin/com/localvoice/core/llmlocal/LocalLlmSlotRegistry.kt` (`L105–L110`)
- **Symbol / Evidence:** `override fun onModelInstalled(record: InstalledModelRecord)` contains `val existing = installedBySlot[slot] ?: return` (`L110`). Across `G05`, `G06`, and `G07`, no production code calls `registerInstalled()` (only `run_p16_tests.mjs:231` does).
- **Expected:** Per `Master_Architecture_v3.1.0.md` §0.1 item 7, downloaded and verified local LLM packs must automatically register into `ai_quick` / `ai_balanced` / `ai_advanced` with no manual API setup.
- **Actual / Impact:** When P14 finishes downloading/verifying a local LLM for an empty slot and triggers `onModelInstalled(record)`, the callback silently returns and the slot remains `NOT_INSTALLED`.
- **Root Cause:** Callback assumes a slot entry was already pre-registered in `installedBySlot` before installation completes.
- **Suggested Direction:** Register or pass the verified `LlmModelMetadata` / record into `LocalLlmSlotRegistry` when `onModelInstalled` fires on an empty slot (preserving licence/consent validation).
- **Confidence:** `HIGH`.

### F-007 — `APP_SOURCE/server.ts` SSRF, Redirect Credential Forwarding, Unbounded Read & Raw Error Echo
- **Severity / Type:** `P1 / HIGH` — `SECURITY RISK` (Confirmed)
- **Affected Group / Module / Path:** `APP_SOURCE`:
  - `APP_SOURCE/server.ts` (`L22–L23`, `L27–L85`, `L142`, `L159`, `L177`, `L192`, `L210`, `L216–L218`)
- **Symbol / Evidence:**
  1. `validateTargetUrl()` (`L27–L85`) checks only string hostnames—no DNS resolution, no blocking of `[::1]`, `[::ffff:127.0.0.1]`, `[::ffff:169.254.169.254]`, `0.0.0.0`, CGNAT `100.64.0.0/10`, or DNS names resolving to internal IPs.
  2. All four `fetch()` calls (`L142`, `L159`, `L177`, `L192`) omit `redirect: 'manual'` / `'error'`, allowing Node's default redirect-following to bypass host allowlists and forward `Authorization` / `x-api-key` / `x-goog-api-key` headers.
  3. `await upstream.text()` (`L210`) has no byte-size limit (DoS risk, unlike `G06/P17`'s 512 KB cap).
  4. `parsedErr?.error?.message` (`L216–L218`) returns up to 260 characters of upstream error text without redacting the caller's API key.
- **Expected:** Parity with `G06/P17` `ByokClientService.kt` (`DNS pinning`, `followRedirects(false)`, 512 KB response cap, secret redaction, private/CGNAT/IPv6 blocking).
- **Actual / Impact:** If `APP_SOURCE` is deployed to a multi-user or cloud server, a crafted `custom_https` or `ollama_lan` endpoint can trigger SSRF or leak credentials on redirect/error.
- **Root Cause:** Server relay implemented without the security controls engineered in `G06/P17`.
- **Suggested Direction:** Decide whether `APP_SOURCE` is kept; if kept, disable redirects, enforce DNS-resolved IP checks (including IPv6/mapped/CGNAT), cap response streaming bytes, and redact API keys from errors.
- **Confidence:** `HIGH`.

### F-008 — Undocumented Scope Conflict: `APP_SOURCE/` Web App Has Zero Reference in Architecture/G1–G8
- **Severity / Type:** `P1 / HIGH` — `DESIGN/CONTRACT CONFLICT` (Confirmed)
- **Affected Group / Module / Paths:** `APP_SOURCE/*` (21 files) vs `CORE_DESIGN/*`, `G01`–`G08`
- **Symbol / Evidence:** Recursive search across `CORE_DESIGN` and `G01`–`G08` produced **zero references** to `APP_SOURCE`. Furthermore, `APP_SOURCE/src/lib/bengaliPhonetic.ts` (`L8`, `L13`, `L21`, `L23`, `L27`, `L32`, `L40`, `L42`) uses simplified phonetic mappings (`E->এ`, `O->ও`, `oo->উ`, `ri->ঋ`) incompatible with G04's `BengaliPhoneticEngine.kt` (`BN_PHONETIC_v1.2.0`, `rri->ৃ|ঋ`, `CUSTOM_MOD_01`, Layer 2 lexical rules).
- **Expected:** Locked architecture defines a single native Android app (`M01`–`M19`, `P00`–`P23`). Any auxiliary web prototype must be explicitly classified outside production ownership.
- **Actual / Impact:** Risk of treating an auxiliary web demo as product source or shipping divergent Bengali phonetic/BYOK behavior.
- **Root Cause:** Web preview source (`local-voice-web`) was bundled in the same clean archive without architecture/ownership metadata.
- **Suggested Direction:** Explicitly classify `APP_SOURCE/` as non-authoritative prototype/companion or remove it from the Android reconstruction baseline before G9.
- **Confidence:** `HIGH`.

### F-009 — Design/Version Lineage Contradictions Across `CORE_DESIGN`, `G01`, `G04`, and `G08`
- **Severity / Type:** `P1 / HIGH` — `DESIGN/CONTRACT CONFLICT` (Confirmed)
- **Affected Group / Module / Paths:**
  - `CORE_DESIGN/Universal_AI_Voice_Writing_Assistant_Free_Android_Master_Architecture_v3.1.0.md` (`§0.1 #11`, `L1443`)
  - `CORE_DESIGN/P01_INV-05_Recording_Segment_Rollover_Addendum_v1.0.0.md`
  - `CORE_DESIGN/G04_inherited_constraints.json`
  - `CORE_DESIGN/Local_Voice_24_Prompts_Core_Design_v2.2.0.zip` (`PROMPT_TO_MODULE_MAP.md` & `prompts/P13–P20`)
  - `G04/Implementation_and_Recording_Controls_v1.0.4/production/feature/ime/src/main/kotlin/com/localvoice/feature/ime/phonetic/BengaliPhoneticEngine.kt` (`L47`)
  - `G08/Integration_QA_v1.0.1/validation/m18-qa/harnesses/j1_to_j5_host_integration.mjs` (`L105`, `L121–L129`)
- **Symbol / Evidence:**
  - `PROMPT_TO_MODULE_MAP.md` (`v2.2.0`) and `prompts/P13–P20` still refer to `Master Architecture v3.0.0` and `v2.0.0` prompt ZIP (normalized only in G01's `P01_PROMPT_SCOPE_DELTA_LEDGER.md` via `NORM-01`). Even `Master_Architecture_v3.1.0.md` `L1443` mentions `Architecture v3.0.0 and v2.0.0 prompt ZIP`.
  - `Master_Architecture_v3.1.0.md` §0.1 #11 requires explicit user `Continue` after 5 minutes, whereas `P01_INV-05_Recording_Segment_Rollover_Addendum_v1.0.0.md` (`OD-G04-REC-001`) permits automatic internal rollover up to 180 minutes (citing `G01 v1.1.6` instead of `G01 v1.1.12`).
  - `OD-G04-REC-001` states downstream applicability `G04 (P12, P13) through G09 (P14–P23)` (misgrouping G05–G08 into G09).
  - `G04_inherited_constraints.json` pins `G01 v1.1.6`, `G02 v1.0.2`, `G03 v1.0.8` instead of the bundled `G01 v1.1.12`, `G02 v1.0.3`, `G03 v1.0.3`.
  - `BengaliPhoneticEngine.kt:47` cites `G01 v1.1.6`.
  - `j1_to_j5_host_integration.mjs:105` hardcodes `g01/Local_Voice_G01_Design_Foundation_v1.1.6/...`.
- **Expected:** Coherent version pins and authoritative precedence links across all G1–G8 artifacts.
- **Actual / Impact:** Automated QA scripts break on path lookup (`ENOENT`), and engineers risk applying superseded baselines or `INV-05` rules.
- **Root Cause:** Iterative amendments (`v1.1.6 -> v1.1.12`, `v1.0.2 -> v1.0.3`, `v1.0.8`) were not uniformly propagated into manifests, addenda, and harnesses.
- **Suggested Direction:** Re-pin predecessor manifests, update `INV-05` addendum references against `G01 v1.1.12`, and parameterize harness paths from a single manifest.
- **Confidence:** `HIGH`.

### F-010 — Missing Android Build/JDK Toolchain & Unrunnable Kotlin/Android Suites (Environment)
- **Severity / Type:** `P1 / HIGH` — `ENVIRONMENT BLOCKER` (Confirmed — not a source bug)
- **Affected Groups:** G02 (`P08`), G03 (`P10`/`P11`), G04 (`P12`/`P13`), G05 (`P14`/`P15`), G06 (`P16`/`P17`), G07 (`P18`–`P20`)
- **Evidence:** `java`, `javac`, `kotlinc`, `gradle`, and Android SDK are absent in the audit container. All `13` shell harnesses (`run_*_harness.sh`, `verify_p23_binding_compile.sh`, etc.) and all Kotlin/Gradle unit and instrumented tests are `NOT RUN / BLOCKED`.
- **Impact:** Zero runtime compilation or JVM test verification of Kotlin production code could be performed in this run. Host-only Node/Python results do **not** establish Android build readiness.
- **Suggested Direction:** Run the full Kotlin/Gradle test matrix and Android build in the planned post-assembly JDK 17 / Gradle 9.6 / Android SDK 37.1 environment.
- **Confidence:** `HIGH`.

### F-011 — `whisper_jni.cpp` Uses `NewStringUTF` Directly on Raw Model Segment Output
- **Severity / Type:** `P2 / MEDIUM` — `CONFIRMED BUG`
- **Affected Group / Module / Path:** G05 (`P15` / `M10`):
  - `G05/Model_Whisper_v1.0.0/stages/P15/production/core/speech-whisper/src/main/cpp/whisper_jni.cpp` (`L144–L145`, `L60`)
- **Symbol / Evidence:** `env->NewStringUTF(text == nullptr ? "" : text)` passes arbitrary UTF-8 bytes returned by `whisper_full_get_segment_text(context, i)` directly to JNI `NewStringUTF`, which requires **Modified UTF-8** (no 4-byte supplementary UTF-8 sequences or invalid partial byte sequences).
- **Expected:** Safe UTF-8 decoding for multilingual/Bengali/emoji/non-BMP output without crashing the JVM/ART.
- **Actual / Impact:** Under CheckJNI or with 4-byte/malformed byte sequences from Whisper decode, ART can abort the process (`SIGABRT`).
- **Root Cause:** Direct use of `NewStringUTF` instead of creating a `jbyteArray` and constructing `java.lang.String(bytes, UTF_8)`.
- **Suggested Direction:** Pass segment bytes via `NewByteArray` and decode with `UTF-8` replacement semantics in Kotlin/JNI.
- **Confidence:** `HIGH`.

### F-012 — `catalogueServer.mjs` Uncaught `decodeURIComponent` Crashes Server (DoS)
- **Severity / Type:** `P2 / MEDIUM` — `CONFIRMED BUG`
- **Affected Group / Module / Path:** G05 (`P14` / `M08`):
  - `G05/Model_Whisper_v1.0.0/stages/P14/production/backend/model-registry/src/catalogueServer.mjs` (`L117`, `L129`)
- **Symbol / Evidence:** Both `/v1/models/:packId/metadata` (`L117`) and `/v1/test-artifacts/:filename` (`L129`) call `decodeURIComponent(...)` without a `try/catch`.
- **Expected:** Malformed URL encodings should return `HTTP 400 Bad Request`.
- **Actual / Impact:** A request such as `/v1/models/%E0%A4%A/metadata` throws an uncaught `URIError`, crashing the Node.js server process.
- **Root Cause:** Missing input validation around percent-decoding.
- **Suggested Direction:** Wrap `decodeURIComponent` in `try/catch` and respond with `400`.
- **Confidence:** `HIGH`.

### F-013 — `RecordingSessionController` Maps `SILENCE_AUTO_STOP` to `SegmentTerminatedReason.USER_STOP`
- **Severity / Type:** `P2 / MEDIUM` — `DESIGN/CONTRACT CONFLICT` (Confirmed)
- **Affected Group / Module / Paths:** G02 (`P08`) & G04 (`P13` / `M06`):
  - `G02/Implementation_and_Feasibility_v1.0.3/P08_IMPLEMENTATION/production/core/contracts/src/main/kotlin/com/localvoice/core/contracts/AudioSegmentHandoff.kt` (`L6`)
  - `G04/Implementation_and_Recording_Controls_v1.0.4/production/core/audio-hardware/src/main/kotlin/com/localvoice/core/audiohardware/service/RecordingSessionController.kt` (`L618–L619`, `L835–L836`)
- **Symbol / Evidence:** `AudioSegmentHandoff.kt` defines `enum class SegmentTerminatedReason { USER_STOP, SEGMENT_LIMIT_REACHED, AUDIO_FOCUS_LOST, CANCELLED }`. Because there is no `SILENCE_AUTO_STOP` member, `RecordingSessionController.kt` emits `terminatedReason = SegmentTerminatedReason.USER_STOP` alongside `stopReason = SessionStopReason.SILENCE_AUTO_STOP`.
- **Expected:** Downstream CTR-02 consumers (`P15`/telemetry/UI) should accurately distinguish user-initiated stop from automatic silence stop.
- **Actual / Impact:** Misleading termination metadata on emitted CTR-02 handoffs.
- **Root Cause:** CTR-02 enum was not version-extended when Silence Auto-Stop was added in G04.
- **Suggested Direction:** Add a backwards-compatible `SILENCE_AUTO_STOP` (or version CTR-02 cleanly) via P02/P08 rather than overloading `USER_STOP`.
- **Confidence:** `HIGH`.

### F-014 — `LocalVoiceImeService` Silently Returns `Result.success(Unit)` When `voiceActionSink` Is Unbound
- **Severity / Type:** `P2 / MEDIUM` — `CONFIRMED BUG`
- **Affected Group / Module / Path:** G04 (`P12` / `M05`):
  - `G04/Implementation_and_Recording_Controls_v1.0.4/production/feature/ime/src/main/kotlin/com/localvoice/feature/ime/service/LocalVoiceImeService.kt` (`L266`, `L297`)
- **Symbol / Evidence:** Both voice-action dispatch sites execute `val dispatch = voiceActionSink?.onVoiceAction(action) ?: Result.success(Unit)`.
- **Expected:** If the P23/G09 binding between `feature/ime` and `core/audio-hardware` is missing/null, the IME must fail closed with a visible error state rather than reporting success.
- **Actual / Impact:** Silent no-op disguised as success if binding fails or is omitted.
- **Root Cause:** Optimistic null-coalescing fallback on an optional dependency.
- **Suggested Direction:** Return a failed `Result` with an explicit error code when `voiceActionSink` is null.
- **Confidence:** `HIGH`.

### F-015 — `MicrophoneForegroundService` Unchecked `notify()`, Static Callback Coupling & Missing Permission Guard
- **Severity / Type:** `P2 / MEDIUM` — `SECURITY RISK` / Reliability (Confirmed risk)
- **Affected Group / Module / Path:** G04 (`P13` / `M06`):
  - `G04/Implementation_and_Recording_Controls_v1.0.4/production/core/audio-hardware/src/main/kotlin/com/localvoice/core/audiohardware/service/MicrophoneForegroundService.kt` (`L32`, `L41–L44`, `L136`)
  - `G04/Implementation_and_Recording_Controls_v1.0.4/production/core/audio-hardware/src/main/kotlin/com/localvoice/core/audiohardware/service/MicBridgeActivity.kt` (`onBridgeResult`)
- **Symbol / Evidence:** `onStopActionCallback` / `onCancelActionCallback` / `onTaskRemovedCallback` are nullable static companion lambdas (`L136`) lost on process restart; `ACTION_NOTIFY_AWAITING_CONTINUE` calls `manager.notify(NOTIFICATION_ID, notif)` (`L44`) without checking `POST_NOTIFICATIONS` permission on API 33+ or catching `SecurityException`; `startForeground(..., FOREGROUND_SERVICE_TYPE_MICROPHONE)` has no `SecurityException` catch for revoked `RECORD_AUDIO`.
- **Expected:** Graceful degradation on revoked permissions and safe lifecycle cleanup after process death.
- **Actual / Impact:** Potential uncaught `SecurityException` on API 33–36 or dropped stop/cancel intent handling after process restart.
- **Root Cause:** Service-to-controller bridge relies on volatile static lambdas and assumes permissions remain granted.
- **Suggested Direction:** Guard `startForeground()`/`notify()` with permission checks and exception handling, and avoid relying solely on static nullable callbacks across process boundaries.
- **Confidence:** `MEDIUM` (depends on OEM/API 33–36 runtime enforcement path; not device-tested).

### F-016 — Test/QA Harnesses Fail Against Clean Archive Due to Stripped Fixtures, Logs & Hardcoded Paths
- **Severity / Type:** `P2 / MEDIUM` — `TEST-COVERAGE GAP` (Confirmed)
- **Affected Groups / Paths:**
  - `G02/.../P09_VALIDATION/validation/m02-feasibility/harness/m02_feasibility_runner.py` (`L23`: `/tmp/g02_work/g01_v116/...`, `L163`: missing `protocol/DEVICE_TEST_MATRIX.json`)
  - `G05/.../P14/standalone-test-host/node-m08-harness/*.test.mjs` (all 3 fail `ENOENT` on missing `registry/sample_catalogue_payload_v1.2.0.json`)
  - `G06/Local_LLM_BYOK_v1.0.2/tools/run_g06_remediation_static_checks.py` (crashes writing `evidence/logs/...` without `mkdir(parents=True)`)
  - `G07/Writing_Experience_v1.0.4/tools/run_g07_static_and_security_checks.py` (asserts strings inside deleted `evidence/logs/*.log` files and crashes with `FileNotFoundError`)
  - `G08/Integration_QA_v1.0.1/validation/m18-qa/harnesses/j1_to_j5_host_integration.mjs` (`L105`: hardcoded `g01/...v1.1.6/...`)
  - `G08/Integration_QA_v1.0.1/validation/m18-qa/harnesses/validate_package_consistency.py` (requires stripped `G08_TEST_MATRIX.json` etc.)
- **Expected:** Included harnesses should execute cleanly from the supplied baseline without author-machine `/tmp` paths or circular dependency on prior evidence logs.
- **Actual / Impact:** 9 of 11 runnable Node/Python scripts fail or crash on the clean archive.
- **Root Cause:** Archive packaging stripped `evidence/logs/`, `registry/sample_*.json`, `protocol/`, and root G08 manifests while keeping scripts that read/write them; G02/G08 scripts also hardcode stale paths.
- **Suggested Direction:** Keep minimal required test fixtures inside test-host dirs, create output dirs defensively, and parameterize cross-package roots cleanly.
- **Confidence:** `HIGH` (reproduced via execution).

### F-017 — G06 Node Harnesses (`run_p16_tests.mjs` / `run_p17_tests.mjs`) Test JS Mirrors, Not Production Kotlin
- **Severity / Type:** `P2 / MEDIUM` — `TEST-COVERAGE GAP` (Risk)
- **Affected Groups / Paths:**
  - `G06/Local_LLM_BYOK_v1.0.2/stages/P16/standalone-test-host/local_llm_core.mjs` & `run_p16_tests.mjs`
  - `G06/Local_LLM_BYOK_v1.0.2/stages/P17/standalone-test-host/byok_core.mjs` & `run_p17_tests.mjs`
- **Symbol / Evidence:** Both passing Node test suites (`22/22` and `24/24` PASS) import standalone `.mjs` reimplementations (`local_llm_core.mjs`, `byok_core.mjs`), **not** the Kotlin production classes (`LocalLlmManager.kt`, `LocalLlmSlotRegistry.kt`, `ByokClientService.kt`). For example, `run_p16_tests.mjs` calls `registerInstalled()` explicitly, masking **F-006**.
- **Expected:** Per `Master_Architecture_v3.1.0.md` §13, standalone test hosts must compile/test the exact production source.
- **Actual / Impact:** Green Node test counts create false confidence while real Kotlin code remains unexecuted.
- **Root Cause:** JVM/Kotlin toolchain absence led to parallel JS mirror tests.
- **Suggested Direction:** Clearly label JS mirror suites as supplementary design checks and gate G9 only on actual Kotlin JVM/instrumentation execution.
- **Confidence:** `HIGH`.

### F-018 — `CatalogueHttpSecurity.validateEndpointUrl()` Reuses `ERR_BYOK_ENDPOINT_INVALID` & Skips Malformed/Metadata URL Checks
- **Severity / Type:** `P3 / LOW` — `DESIGN/CONTRACT CONFLICT` (Confirmed)
- **Affected Group / Module / Path:** G05 (`P14` / `M09`):
  - `G05/Model_Whisper_v1.0.0/stages/P14/production/core/model-downloader/src/main/kotlin/com/localvoice/core/modeldownloader/network/CatalogueHttpSecurity.kt` (`L50`, `L56`)
- **Symbol / Evidence:** Uses `url.startsWith("https://", ignoreCase = true)` without URI parsing/credential/metadata checks, and throws `ErrorCode.ERR_BYOK_ENDPOINT_INVALID` for a **model CDN** URL.
- **Suggested Direction:** Parse with `HttpUrl`/`URI` and add or map a catalogue/CDN-specific error code.
- **Confidence:** `HIGH`.

### F-019 — `APP_SOURCE/package.json` Express 4 / `@types/express` 5 Mismatch & Duplicate `env.example`
- **Severity / Type:** `P3 / LOW` — `CONFIRMED BUG` (Maintainability)
- **Affected Group / Paths:**
  - `APP_SOURCE/package.json` (`L13`: `"express": "^4.21.2"`, `L20`: `"@types/express": "^5.0.0"`)
  - `APP_SOURCE/env.example` (exact duplicate of `APP_SOURCE/.env.example`)
- **Evidence:** Express runtime is v4 while TypeScript definitions are v5; `server.ts` is also outside `tsconfig.json`'s `"include": ["src"]`, hiding server-side type checks from `npm run lint`.
- **Suggested Direction:** Align `@types/express` to v4, remove duplicate `env.example`, and type-check `server.ts` if `APP_SOURCE` is retained.
- **Confidence:** `HIGH`.

### F-020 — `P20` `DataControlsService` Does Not Report or Purge `models/` or `audio_tmp/` Storage
- **Severity / Type:** `P3 / LOW` — `TEST-COVERAGE GAP` / Minor Design Ambiguity (Risk)
- **Affected Group / Module / Path:** G07 (`P20` / `M17`):
  - `G07/Writing_Experience_v1.0.4/stages/P20/production/feature/privacy-history/src/main/kotlin/com/localvoice/feature/privacyhistory/DataControlsService.kt`
- **Evidence:** `DataControlsService.kt` contains zero references to `models`, `audio_tmp`, `audioDir`, or `modelDir`. (`operational_logs` is explicitly `SKIPPED_BY_SCOPE` per P07/P03, which is intentional.)
- **Suggested Direction:** Confirm in P07/P20 privacy contract whether "Purge All Local Data" should also wipe downloaded model weights and orphaned temp audio segments, or expose explicit separate controls.
- **Confidence:** `MEDIUM` (depends on P07 UX scope boundary).

### F-021 — Root Android Project Not Yet Assembled (Expected Pre-G9 State, Recorded for Gate Clarity)
- **Severity / Type:** `P3 / LOW` — `MISSING IMPLEMENTATION` (Expected per P23/G09 scope)
- **Affected Paths:** Root of archive (templates in `G02/P08_IMPLEMENTATION/production/templates/root/` only).
- **Evidence:** Archive contains `settings.gradle.kts.template`, `build-logic/`, module fragments, and `P23_G09` integration stubs/adapters across G04–G07—no assembled root `settings.gradle.kts`, `build.gradle.kts`, `:app` module, or `gradle.properties`.
- **Impact:** Cannot execute a single root Gradle Android build until G9/P23 assembly resolves **F-001, F-003, F-004, F-005**.
- **Confidence:** `HIGH`.

---

## 5. G1–G8 Coverage Matrix

| Group / Folder | Version | Prompts / Modules | Files | Key Areas Reviewed | Status / Key Gaps |
|---|---|---|---:|---|---|
| `CORE_DESIGN/` | Arch `v3.1.0` / Prompts `v2.2.0` | `P00–P23` meta | 5 | Master Arch, `INV-05` addendum, G04 manifests, embedded 24-prompt ZIP (`26` files) | Version drift (`v3.0.0`/`v2.0.0` refs, `G01 v1.1.6`/`G03 v1.0.8` pins); **F-009** |
| `G01/Design_Foundation_v1.1.12/` | `v1.1.12` | `P00–P07` (design) | 74 | P01 decisions/CRs, P02 Gradle map & CTR-01..10 schemas, P03 nav/screens, P04–P07 specs, `ibus-avro` provenance/MPL-2.0 `LICENSE` | Strong baseline; `v3.1.0` addendum updated to `compileSdk 37.1` on `2026-12-24` |
| `G02/Implementation_and_Feasibility_v1.0.3/` | `v1.0.3` | `P08` (`M01`), `P09` (`M02`) | 99 | `libs.versions.toml`, `build-logic`, `core/contracts`, `core/dispatchers`, `m02_feasibility_runner.py` | Missing `ksp`/`room-compiler` (**F-004**); `SegmentTerminatedReason` gap (**F-013**); `m02_feasibility_runner.py` hardcoded path & missing matrix (**F-016**) |
| `G03/Native_App_Shell_and_Local_Data_v1.0.3/` | `v1.0.3` | `P10` (`M03`), `P11` (`M04`) | 27 | `feature/shell`, `core/security-data`, crypto, Room DB, backup XML, EN/BN parity (`47/47`) | **CRITICAL:** Incompatible older baseline vs `G03 v1.0.8` (**F-001**); AndroidKeyStore IV bug (**F-002**); missing Room compiler (**F-004**); `ProtoDataStoreBlockedMarker.kt` |
| `G04/Implementation_and_Recording_Controls_v1.0.4/` | `v1.0.4` | `P12` (`M05+M12`), `P13` (`M06+M07`) | 94 | Manifests, IME, Bengali phonetic, sensitive fields, FGS, `MicBridgeActivity`, `RecordingSessionController`, 20 patches, EN/BN parity (`8/8`, `19/19`) | 18/20 patches fail against G03 `v1.0.3` (**F-001**); forbidden flat `compileSdkMinor` (**F-003**); `SILENCE_AUTO_STOP` mapped to `USER_STOP` (**F-013**); silent null sink success (**F-014**); FGS guards (**F-015**) |
| `G05/Model_Whisper_v1.0.0/` | `v1.0.0` | `P14` (`M08+M09`), `P15` (`M10+M11`) | 68 | `CatalogueTrustVerifier`, `CatalogueHttpSecurity`, `ModelInstallManager`, `ModelsHubScreen`, `catalogueServer.mjs`, `whisper_jni.cpp`, EN/BN parity (`15/15`) | `compileSdk=36` (**F-003**); missing `CMakeLists.txt` & `whisper.h` (**F-005**); `NewStringUTF` crash risk (**F-011**); `decodeURIComponent` DoS (**F-012**); P14 Node tests `ENOENT` (**F-016**); wrong error code (**F-018**) |
| `G06/Local_LLM_BYOK_v1.0.2/` | `v1.0.2` | `P16` (`M13`), `P17` (`M14`) | 44 | `LocalLlmManager`, `LocalLlmSlotRegistry`, `LlamaCppNativePort`, `llama_jni_contract_spec.h`, `ByokClientService`, JS harnesses | `compileSdk=36` (**F-003**); no JNI `.cpp`/impl (**F-005**); `onModelInstalled` silent drop (**F-006**); JS mirror tests (**F-017**); static script crash (**F-016**) |
| `G07/Writing_Experience_v1.0.4/` | `v1.0.4` | `P18` (`M15`), `P19` (`M16`), `P20` (`M17`) | 89 | 14 built-in modes (`MODE_01..14`), Room DBs, `DataControlsService`, `P23_G09` wiring, EN/BN parity (`21/21`, `17/17`, `13/13`) | `compileSdk=36` (**F-003**); missing `ksp`/`room-compiler` aliases (**F-004**); G03 `v1.0.8` imports unresolved (**F-001**); no Room schema JSONs; static script reads deleted logs (**F-016**) |
| `G08/Integration_QA_v1.0.1/` | `v1.0.1` | `P21` (`M18`) | 8 | `j1_to_j5_host_integration.mjs`, `p21_cross_package_qa.py`, `validate_package_consistency.py` | Validation-only ownership respected (zero `production/` dirs); stale `v1.1.6` path & missing root metadata files (**F-009**, **F-016**) |
| `APP_SOURCE/` | `1.0.0` | *Unassigned* | 21 | `server.ts`, `package.json`, `tsconfig.json`, `bengaliPhonetic.ts`, `protectedTokens.ts`, React views | Undocumented scope conflict (**F-008**); SSRF/redirect/DoS/error-echo risks (**F-007**); Express 4/5 types mismatch (**F-019**) |

---

## 6. Architecture & Contract Traceability

- **24 Prompts (`P00`–`P23`):** All 24 prompt specification Markdown files exist inside `CORE_DESIGN/Local_Voice_24_Prompts_Core_Design_v2.2.0.zip`.
  - `P00`–`P07`: Present in `G01/Design_Foundation_v1.1.12/docs/P00..P07/` (`DESIGN` — no app code).
  - `P08`–`P09`: Present in `G02/` (`P08` owns canonical templates/`core/contracts`/`core/dispatchers`; `P09` validation-only).
  - `P10`–`P11`: Present in `G03/` — **version mismatch (`v1.0.3` vs `v1.0.8`)**, Proto DataStore blocked.
  - `P12`–`P13`: Present in `G04/` — integration patches incompatible with bundled `G03 v1.0.3`.
  - `P14`–`P15`: Present in `G05/` — `P15` missing `CMakeLists.txt` & `whisper.cpp`.
  - `P16`–`P17`: Present in `G06/` — `P16` missing JNI implementation & has `onModelInstalled` bug.
  - `P18`–`P20`: Present in `G07/` — 14 built-in modes (`MODE_01..14`) verified; Room compiler aliases missing.
  - `P21`: Present in `G08/` — validation-only (`production/` absent as required).
  - `P22`–`P23`: **OUT OF SCOPE / NOT PRESENT** in G1–G8 archive (belong to G9 / release engineering & final reconstruction).
- **19 Modules (`M01`–`M19`):** All 19 IDs map cleanly in `G01/.../P02_GRADLE_PROJECT_MAP.md` (`M01` P08, `M02` P09 validation-only, `M03` P10, `M04` P11, `M05+M12` P12, `M06+M07` P13, `M08+M09` P14, `M10+M11` P15, `M13` P16, `M14` P17, `M15` P18, `M16` P19, `M17` P20, `M18` P21 validation-only, `M19` P22 release-only).
- **Contracts (`CTR-01`–`CTR-10`):** JSON schemas exist in `G01/.../docs/P02/contracts/`. Kotlin implementations exist in `G02/P08/.../core/contracts/`. Confirmed minor contract lag on `CTR-02` `SegmentTerminatedReason` (**F-013**).
- **9 Paths:** *Evidence note:* No explicit `PATH-01..PATH-09` ID table was found in the inspected architecture/P02 headers (`G01–G09` are 9 delivery groups; `P03` defines 5 main nav tabs + onboarding sub-graph across `SCR-01..SCR-11`; `G08` covers journeys `J1–J5`). Marking formal `9-path` numbering as **UNTRACEABLE / NEEDS CLARIFICATION** rather than inventing identifiers.
- **Third-Party Provenance:** `G01/evidence/third_party/ibus-avro/` contains `avrolib.js`, `LICENSE` (MPL-2.0), and `PROVENANCE.md` — intact.

---

## 7. Cross-Module Integration Map

- **Dependency DAG:** Acyclic across production Gradle build scripts (`feature/writing-modes` → `core/llm-local`, `core/llm-byok`; `feature/personalization` → `core/security-data`, `feature/writing-modes`; `feature/privacy-history` → `core/security-data`; `core/speech-whisper` → `core/audio-hardware`, `core/model-downloader`; `core/model-downloader` → `core/audio-hardware`; all → `core/contracts`).
- **Duplicate / Divergent Kotlin Files:**
  - `com.localvoice.core.contracts.*`: Snapshot copies exist inside P14, P15, and P18 standalone test hosts. **P15 `contract-fixtures` are divergent** (`AudioSegmentHandoff.kt` 932B vs canonical 2642B; `HardwareCapabilityProfile.kt` 1007B vs canonical 3931B).
  - `kotlinx.serialization.Serializable.kt`: Stub copies exist in G06 P17 and G07 P20 standalone harnesses.
  - `P17ByokBinding.kt`, `ByokClientService.kt`, `P19PersonalizationBinding.kt`: Full implementations in owning packages vs minimal stubs in `G07/P20/standalone-test-host/.../p23-wiring-stubs/`.
- **Broken Cross-Module Edges:** All integration edges into `:core:security-data` and `:feature:shell` (`G04`–`G07`) are currently **BROKEN** against the bundled `G03 v1.0.3` (**F-001**).

---

## 8. Test Execution Matrix

All runnable tests were executed inside disposable sandbox `/tmp/lv_audit_run`.

| Suite / Script | Category | Command / Env | Exit Code | Result | Log SHA-256 (prefix) |
|---|---|---|---:|---|---|
| `G05/P14/node-m08-harness/jcs_and_envelope.test.mjs` | Host Node Test | `node --test` (v22.24.0) | `1` | **FAIL** (`ENOENT`: missing `sample_catalogue_payload_v1.2.0.json`) | `64aa2a68c99d1708` |
| `G05/P14/node-m08-harness/schema_and_release.test.mjs` | Host Node Test | `node --test` (v22.24.0) | `1` | **FAIL** (`ENOENT`: missing `sample_catalogue_payload_v1.2.0.json`) | `47973f378ac0282b` |
| `G05/P14/node-m08-harness/http_range_and_load.test.mjs` | Host Node Test | `node --test` (v22.24.0) | `1` | **FAIL** (`ENOENT`: missing `sample_catalogue_payload_v1.2.0.json`) | `a21a929251f5970d` |
| `G06/P16/standalone-test-host/run_p16_tests.mjs` | Host Node (JS mirror) | `node run_p16_tests.mjs` | `0` | **PASS** (`22/22` — **JS mirror only**, not Kotlin!) | `b01d5549ff8a3868` |
| `G06/P17/standalone-test-host/run_p17_tests.mjs` | Host Node (JS mirror) | `node run_p17_tests.mjs` | `0` | **PASS** (`24/24` — **JS mirror only**, not Kotlin!) | `13a4c8608dac3209` |
| `G08/j1_to_j5_host_integration.mjs` | Host Node QA | `node ... --audit-root ... --output-dir ...` | `2` | **FAIL** (`ENOENT`: hardcoded `g01/...v1.1.6/...`) | `fa4cc240a900be13` |
| `G02/P09/m02_feasibility_runner.py` | Host Python | `python3` (3.11.2) | `1` | **FAIL** (`FileNotFoundError`: missing `DEVICE_TEST_MATRIX.json`) | `a9cfc3762b5de4dc` |
| `G06/tools/run_g06_remediation_static_checks.py` | Static Check | `python3` (3.11.2) | `1` | **FAIL** (`FileNotFoundError`: missing `evidence/logs/` dir) | `cd2042b05351a175` |
| `G07/tools/run_g07_static_and_security_checks.py` | Static Check | `python3` (3.11.2) | `1` | **FAIL** (7 log-based checks failed + `FileNotFoundError` on `P20_V1_0_4_CURRENT_SOURCE_HARNESS.log`) | `324976e80ca7ef94` |
| `G08/validate_package_consistency.py` | Static Check | `python3 ... --pkg-root ...` | `1` | **FAIL** (`FileNotFoundError`: missing `G08_TEST_MATRIX.json`) | `5b929d1e5ac84207` |
| `G08/p21_cross_package_qa.py` | Static Check | `--help` only (requires full repo/rules layout) | `0` | **NOT RUN** (no assembled repo root / stripped metadata) | `d8f5be1d846aa8d2` |
| All 13 `.sh` Kotlin/compile harnesses (`G05`–`G07`) | Host Kotlin/JVM | Needs `java`/`kotlinc` | — | **BLOCKED / NOT RUN** (no JDK/Kotlin installed) | — |
| All Gradle unit & `androidTest` Kotlin suites (`G02`–`G07`) | JVM / Android | Needs Gradle 9.6 / SDK 37.1 | — | **BLOCKED / NOT RUN** (deferred per plan) | — |
| Physical-device matrix (`P09` Android 14–17) | Device | Needs hardware | — | **NOT RUN** (explicitly deferred) | — |

---

## 9. Android Build-Readiness Blockers

**Must be resolved BEFORE G9 assembly:**
- **F-001:** Replace/reconcile incompatible `G03 v1.0.3` with the `G03 v1.0.8` API baseline expected by `G04`–`G07` (and resolve `ProtoDataStoreBlockedMarker`).
- **F-002:** Fix `AndroidKeyStoreProvider` + `AesGcmEnvelopeCipher` IV handling and key-alias persistence.
- **F-003:** Align all Android `build.gradle.kts` files to `compileSdk { version = release(37) { minorApiLevel = 1 } }` (remove flat `compileSdkMinor` in G04 and upgrade `36` in G05–G07).
- **F-004:** Add `ksp` and `androidx.room.compiler` to P08's `libs.versions.toml` and wire Room compiler into G03 `core/security-data`.
- **F-005:** Provide `CMakeLists.txt`, pinned `whisper.cpp`/`llama.cpp` native build wiring, and P16's concrete JNI `LlamaCppNativePort` class.
- **F-006:** Fix `LocalLlmSlotRegistry.onModelInstalled()` so newly installed local LLMs actually auto-register.

**Deferred to post-G9 Android build/device environment:**
- JDK 17, Gradle 9.6.0, AGP 9.4.0, Kotlin 2.5.0, NDK 28.2.13676358, Android SDK 37.1 installation & online artifact resolution check (versions in `libs.versions.toml` could not be verified online in this offline audit).
- APK/AAB compilation, 16 KB ELF alignment verification, Room schema export, R8/ProGuard verification, Compose UI instrumentation, and physical Android 14–17 device matrix.

---

## 10. `APP_SOURCE/` Role & Relationship to Native Android

- **Evidence-based classification:** **Unregistered auxiliary web prototype / scope conflict.**
- `APP_SOURCE/` contains a standalone React 18 + Vite 6 + Express 4 TypeScript app (`local-voice-web`) providing browser-side dictation UI, a simplified Bengali phonetic engine, 14 writing modes (`MODE-01..14`), protected token checks, a static model hub selector, and a stateless `/api/byok/transform` relay.
- It shares **zero code, zero build wiring, and zero architecture references** with `CORE_DESIGN` or `G01`–`G08`. It cannot serve as the Android application, carries unfixed SSRF/redirect risks in `server.ts` (**F-007**), diverges phonetically from `G04/P12` (**F-008**), and has an Express 4 vs `@types/express` 5 mismatch (**F-019**).

---

## 11. G9 Entry Recommendation

1. **Block G9 entry** until all **P0 (`F-001`, `F-002`)** and **P1 (`F-003`–`F-009`)** items are resolved and re-audited against a single consistent baseline ZIP.
2. **Owner decisions required before G9:**
   - Authoritative `G03` version (`v1.0.8` vs completing Proto DataStore / secrets APIs in `v1.0.3+`) and `CR-G03-P11-PROTO-DATASTORE-001` pin completion.
   - Authoritative `INV-05` policy reconciliation in `Master_Architecture_v3.1.0.md` §0.1 #11 vs `OD-G04-REC-001`.
   - Whether `APP_SOURCE/` is archived separately as a non-production web demo or formally scoped.
   - Clarify explicit `9-path` identifiers referenced in audit criteria.
3. **Key P2 items to address during remediation/pre-G9:** `F-011` (`NewStringUTF`), `F-012` (`decodeURIComponent` DoS), `F-013` (`SegmentTerminatedReason`), `F-014` (IME null-sink fake success), `F-015` (FGS permission/callback guards), `F-016` (self-contained harness fixtures/paths).

---

## 12. Audit Limitations

- **No JVM/Kotlin/Gradle/Android SDK:** None of the 208 `.kt` files were compiled or runtime-executed; all Kotlin findings are based on static/control-flow inspection and cross-file symbol verification.
- **No online Maven/upstream verification:** Dependency versions in `libs.versions.toml` (e.g., AGP `9.4.0`, Kotlin `2.5.0`, `whisper.cpp` `1.9.6`, `llama.cpp` `1.2.0`) and external official docs were not checked against live registries.
- **Stripped clean archive:** Historical `evidence/logs/`, `G08` root manifests, `DEVICE_TEST_MATRIX.json`, and `sample_catalogue_payload_v1.2.0.json` were not included in this clean package.
- **Line-level exhaustive manual review:** Automated scans covered all 529 files; deep manual line-by-line review focused on architecture/manifests, crypto, storage, IME/audio services, native JNI, model verifier/server, LLM slot lifecycle, BYOK security, privacy purge, and `APP_SOURCE/server.ts`. Not every line of all 74 `G01` markdown files or all 208 `.kt` files was manually read.
