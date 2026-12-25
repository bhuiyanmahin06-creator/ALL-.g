# Independent Review of Agent G1–G8 Audit

**Review version:** 1.0.0  
**Review date:** 2026-12-25  
**Input supplied by user:** `all-g.zip`  
**Review mode:** Independent verification of the agent's audit report and selected source/test claims. **No source files modified.**

## 1. Executive conclusion

**My conclusion: `CHANGES_REQUIRED_BEFORE_G09` — do not treat G1–G8 as approved or build-ready.**

The agent's report is useful and directionally correct. I verified the submitted source archive is the exact G1–G8 clean baseline that was supplied for the audit, and independently reproduced the most important test outcomes. Several serious problems are real: G03 is the wrong predecessor version for the downstream packages; the Android Keystore AES-GCM path rejects its caller-provided IV; Gradle/Room configuration is inconsistent; Whisper and local-LLM native build pieces are incomplete; first-time local LLM installation is not registered; and multiple QA harnesses cannot run from this cleaned archive.

However, the agent's report should **not** be accepted without qualification. It overstates some severity and details, does not provide the raw logs it references, and misses a real privacy requirement: the `Purge All Data & Models` requirement explicitly includes temporary audio and downloaded model weights, but P20's purge implementation does not clear them.

This is not a full line-by-line audit of all 529 files. It is an independent verification of archive identity, package contents, the agent's major findings, and 10 selected runnable test scripts. The agent also disclosed that it did not manually inspect every line of every Kotlin file.

## 2. Archive identity and integrity

| Check | Result |
|---|---|
| Uploaded outer archive | `all-g.zip` |
| Outer archive size | 1,459,478 bytes |
| Outer archive SHA-256 | `abefc5b8f5b84444f0c1a5dadd0a194bc1600cb70ab43b4b01cb0c26f19f8a9f` |
| Outer ZIP integrity | PASS (`testzip=None`) |
| Nested source archive | `Local_Voice_G01-G08_Core_Code_Design_Clean_v1.0.2 (1).zip` |
| Nested archive size | 1,241,664 bytes |
| Nested archive SHA-256 | `8c95c58b47b57eaec750dd9b39b74f690f96f914c3b91c89e79bba17a576141e` |
| Expected nested source SHA-256 from audit prompt | Exact match |
| Nested ZIP integrity | PASS (`testzip=None`) |
| Nested source entries | 529 files; no explicit directory entries |
| Kotlin source files | 208 |
| Kotlin Gradle build files | 30 |
| TypeScript / TSX files | 15 total (9 `.ts`, 6 `.tsx`) |
| Original source baseline changed in agent package? | No evidence of change; nested archive hash is identical to expected baseline |

The outer `all-g.zip` contains the original clean source ZIP, the Markdown audit report, its metadata JSON, and a second top-level copy of the 21 `APP_SOURCE` files. It does **not** contain the raw test logs whose SHA-256 prefixes are listed in the report. This means the agent's environment claims and individual log contents cannot be independently checked from its submission alone.

## 3. What the agent got right

### F-001 — G03 predecessor mismatch: confirmed

`CORE_DESIGN/G04_inherited_constraints.json` lines 22–25 pins G03 to `Local_Voice_G03_Native_App_Shell_and_Local_Data_v1.0.8.zip` with a specific SHA-256. The clean archive actually contains `G03/Native_App_Shell_and_Local_Data_v1.0.3/`.

I also independently parsed the 20 G04 M03/M04 patch files: **18 of 20 patch target paths do not exist** in the bundled G03 v1.0.3 tree. A cross-package import scan likewise found downstream references to security-data/shell symbols absent from the bundled G03 source. I did not independently reproduce the agent's exact `48` unresolved-import count, so that exact number should be treated as the agent's scan result, not my separately verified count.

**Impact:** downstream module source and patches are not aligned with the G03 predecessor actually included in this ZIP. This is a major integration/build blocker.

### F-002 — Android Keystore AES-GCM IV mismatch: confirmed, exception wording needs correction

`AndroidKeyStoreProvider.kt` lines 85–88 enables `setRandomizedEncryptionRequired(true)`. `AesGcmEnvelopeCipher.kt` lines 44–48 creates an IV using `SecureRandom` and passes it to `Cipher.init(ENCRYPT_MODE, ..., GCMParameterSpec(...))`.

Android's official `KeyGenParameterSpec.Builder` documentation says that, when randomized encryption is required, caller-provided IVs are rejected for GCM/CBC/CTR encryption. Therefore this encryption path will fail with AndroidKeyStore keys. The cipher catches `GeneralSecurityException` and returns `StorageResult.Failure`; the report's phrase **“guaranteed InvalidKeyException”** is too specific. The reliable finding is **guaranteed rejection/failure of this encrypt operation**, not a verified exact exception subclass.

A separate persistence issue is also visible: `currentAlias` is only a `@Volatile` in-memory field initialized to `${keyAliasPrefix}_v1`. `rotateMasterKey()` changes it in memory but does not persist the active alias, so after process restart the instance selects the default alias again.

### F-003 — compileSdk policy conflict: confirmed

P08's `LocalVoiceVersionPolicyPlugin.kt` explicitly rejects a flat `compileSdkMinor` property and requires `compileSdk = 37` plus `compileSdkMinorApiLevel = 1` through the typed DSL. G04's two production modules use `compileSdk = 37` and `compileSdkMinor = 1`. G05, G06 and G07 production Android modules use `compileSdk = 36`, despite P08's canonical catalogue/spec pinning 37.1.

The official Android Gradle DSL reference documents the typed `compileSdk { version = release(...) { minorApiLevel = ... } }` shape. This is a real cross-module build-policy inconsistency.

### F-004 — missing KSP/Room aliases and processor: confirmed

The canonical P08 `libs.versions.toml` does not define `libs.plugins.ksp` or `libs.androidx.room.compiler`, while G07 P19/P20 build scripts reference both. G03 `core/security-data` uses Room runtime and declares a `@Database`, but its module build file does not add a Room compiler processor. This is a material build/runtime generation gap.

### F-005 — native implementation/build pieces missing: confirmed

- P15's Gradle file points to `src/main/cpp/CMakeLists.txt`, but that file is absent; the directory contains only `whisper_jni.cpp`, which itself includes `whisper.h` that is not supplied in the folder.
- P16's native directory contains only `llama_jni_contract_spec.h`; it has no JNI `.cpp`, no `CMakeLists.txt`, and its module build file does not configure an external CMake build.

The submitted archive alone therefore does not contain the complete native build path for Whisper and local LLM inference.

### F-006 — P16 first-install registration: confirmed

`LocalLlmSlotRegistry.onModelInstalled()` lines 105–110 returns immediately when `installedBySlot[slot]` is null. Within the production tree, `registerInstalled()` has no call site that pre-registers the empty slot before the P14 install callback. The passing JS mirror test pre-registers a slot before invoking the callback, so it does not expose the production first-install path.

### F-007 — APP_SOURCE BYOK relay risks: partly confirmed; credential detail overbroad

`APP_SOURCE/server.ts` has no DNS-resolution/private-IP check for hostnames that resolve to private addresses, follows redirects by default, reads the complete upstream response with `upstream.text()` without a byte cap, and can echo upstream error detail without secret redaction. Its `custom_https` endpoint check only examines the literal hostname and does not pin/check resolved IPs.

I also ran a local Node fetch redirect check. In this Node runtime, on a cross-origin redirect:
- `x-api-key` was forwarded;
- `x-goog-api-key` was forwarded;
- `Authorization` was stripped.

Therefore the agent's broad statement that all `Authorization`, `x-api-key`, and `x-goog-api-key` headers are forwarded cross-origin is inaccurate. The custom API-key headers are the demonstrated leak; the `Authorization` header was not forwarded in my cross-origin test. The risk is relevant only if this unregistered web relay is retained/deployed; its role in the Android product is unresolved.

### F-008 / F-009 — APP_SOURCE scope and design/version drift: confirmed as scope/consistency issues

The archive contains a complete React/Vite/Express app under `APP_SOURCE/`, but the supplied architecture/G1–G8 materials do not assign it a production module or define its relationship to the native Android app. Its simplified Bengali phonetic engine also differs from the G04 native implementation. The agent was right not to assume it is the Android app.

The G04 inherited constraints pin older G01/G02/G03 versions than those carried in the cleaned baseline. The embedded prompt map and historical design references also retain older version labels. These are real lineage/authority conflicts that need one canonical release baseline.

The archive did not expose an authoritative nine-path identifier table. The agent correctly marked formal path-level traceability as unverified rather than inventing path IDs.

### F-011 through F-017 — mostly valid source/test findings

- **F-011:** JNI passes raw UTF-8 segment bytes to `NewStringUTF`. That API expects Modified UTF-8; supplementary Unicode characters (for example, emoji) can break this boundary. Bengali characters in the BMP are not automatically problematic, so the agent's wording should not imply that all Bengali output is unsafe.
- **F-012:** `catalogueServer.mjs` calls `decodeURIComponent()` for path parameters without handling malformed encodings; malformed percent-encoding can throw from the request handler.
- **F-013:** G02's `SegmentTerminatedReason` enum has no `SILENCE_AUTO_STOP`, while G04 emits `USER_STOP` for a silence-triggered stop. The metadata loses the precise termination reason.
- **F-014:** `LocalVoiceImeService` treats a missing `voiceActionSink` as `Result.success(Unit)` at two dispatch sites. A missing integration binding can therefore look successful while doing nothing.
- **F-015:** The nullable static service callbacks are fragile across process recreation. The permission portion of the agent's claim needs more care: a missing `POST_NOTIFICATIONS` grant does not automatically prove that `notify()` throws or that an FGS cannot start. The lifecycle/callback concern is more defensible than a blanket permission-crash assertion.
- **F-016:** The clean ZIP contains scripts that depend on files/logs/manifests omitted from the cleaned archive. This is reproducible, but several of these failures are **packaging/self-containment failures introduced or exposed by the clean ZIP**, not proof that the original full G1–G8 repositories had the same defect.
- **F-017:** The P16 and P17 green Node suites import `.mjs` mirror implementations (`local_llm_core.mjs`, `byok_core.mjs`), not the production Kotlin classes. They are useful supplementary tests, but do not prove the Kotlin implementation passes.

## 4. Important issue the agent missed or under-classified

### PURGE ALL does not satisfy the explicit “Data & Models” deletion requirement

This is a stronger finding than agent F-020 suggests.

- `G01/Design_Foundation_v1.1.12/docs/P03/P03_SCREEN_SPECIFICATION.md` line 200 explicitly says that `Purge All` wipes Keystore keys, Room databases, DataStore, temporary audio, and downloaded model weights.
- `G01/.../docs/P03/P03_UX_PRODUCT_FLOWS.md` describes the Privacy Dashboard's one-tap “Purge All Local Data & Models”.
- `G07/.../P20/.../DataControlsService.kt` lines 205–220 runs the history/preferences/personalization/secrets purge and explicitly skips operational logs, but it does not invoke a model purge or audio-temp purge. There is no model/audio purge port in this service constructor.

This is not merely “zero string references” or an unresolved policy question: the supplied design explicitly includes audio temp and downloaded model weights. P20's implementation therefore does not yet fulfil the declared Purge All behavior. I classify this as a **confirmed missing implementation / privacy-data deletion gap**, at least P1/P2 severity, requiring resolution before the software can be regarded as feature-complete.

## 5. Findings I would reclassify or qualify

| Agent finding | My assessment |
|---|---|
| F-001 P0 | Confirmed major build/integration blocker, but P1 is more proportionate than P0 under the supplied severity definition. |
| F-002 P0 | Confirmed security-storage functionality failure, but the code fails closed by returning a failure result. P1 is more proportionate; exact exception class not verified. |
| F-007 | Confirmed conditional SSRF/response-size/error-redaction risks; cross-origin `Authorization` forwarding claim is inaccurate, while `x-api-key`/`x-goog-api-key` forwarding was reproduced. |
| F-010 P1 | Environment limitation, not a code defect. It should be listed as an audit/build-test limitation, not counted like a source bug. |
| F-015 | Static callback/lifecycle risk confirmed; `POST_NOTIFICATIONS`/`notify()` crash claim needs runtime/API-specific proof. |
| F-018 | HTTPS prefix check and semantically mismatched BYOK error code are visible. However, the report's “malformed URL” claim is weak because the call site receives an OkHttp `Request.url`; metadata/private-host blocking was not shown to be a P14 requirement. Keep as low-priority review note until contract evidence is established. |
| F-019 | Express 4 / `@types/express` 5 mismatch and duplicate env file exist, but `server.ts` is excluded from `tsconfig`'s `include`; practical impact requires an explicit server type-check/build. Also conditional on keeping APP_SOURCE. |
| F-020 | Agent under-classified this. P03 explicitly requires deleting temp audio and downloaded model weights; P20 does not do so. Treat as confirmed missing implementation. |
| F-021 | Root Android project not yet assembled is expected before P23/G9; this is a stage boundary/status item, not a defect by itself. |

The agent's “2 P0” count should therefore not be treated as a definitive severity tally. I do not independently confirm a P0 issue from the inspected evidence; I do confirm several P1 integration/build blockers and additional P2 privacy/QA gaps.

## 6. Independent test reproduction

I copied the nested 529-file baseline to a disposable directory and ran the following 10 scripts. The source ZIP was not modified.

**My available runtime:** Node.js `v22.16.0`, Python `3.13.5`, OpenJDK `21.0.12.1`, Kotlin compiler `1.9.0`. The package pins Node `22.24.0` and Python `3.11.2`; Gradle and Android SDK were not available. Therefore these are reproduction checks, not the exact pinned-runtime release test.

| Suite | Result | Reproduced result |
|---|---|---|
| G05 P14 `jcs_and_envelope.test.mjs` | FAIL | Missing `registry/sample_catalogue_payload_v1.2.0.json` before test cases run |
| G05 P14 `schema_and_release.test.mjs` | FAIL | Same missing catalogue fixture |
| G05 P14 `http_range_and_load.test.mjs` | FAIL | Same missing catalogue fixture |
| G06 P16 `run_p16_tests.mjs` | PASS | 22/22; JS mirror only, not Kotlin production source |
| G06 P17 `run_p17_tests.mjs` | PASS | 24/24; JS mirror only, not Kotlin production source |
| G08 `j1_to_j5_host_integration.mjs` | FAIL | Hard-coded lowercase `g01/...v1.1.6/...` path missing in archive layout |
| G02 P09 `m02_feasibility_runner.py` | FAIL | Missing `protocol/DEVICE_TEST_MATRIX.json` |
| G06 `run_g06_remediation_static_checks.py` | FAIL | Attempts to write under missing `evidence/logs/` directory |
| G07 `run_g07_static_and_security_checks.py` | FAIL | Reads missing `evidence/logs/P20_V1_0_4_CURRENT_SOURCE_HARNESS.log` |
| G08 `validate_package_consistency.py` | FAIL | Missing root `G08_TEST_MATRIX.json` |

**Reproduced total:** 2 PASS, 8 FAIL. All three P14 test files fail before test cases execute. The two green G06 suites do not compile or execute the Kotlin production classes.

Kotlin/Gradle/Android compilation was not run: this environment had no Gradle installation or Android SDK and did not have the package's declared toolchain versions. Physical-device tests remain deliberately deferred.

## 7. G9 recommendation

Do not start G9 on the assumption that G1–G8 are clean or fully integrated. G9 may be the stage that assembles the root Android project, but its work plan must explicitly absorb or resolve the following before any “build-ready” claim:

1. Select and supply one canonical G03 predecessor matching the G04–G07 contracts/patches; reconcile the stale predecessor hashes and versions.
2. Correct the AndroidKeyStore AES-GCM IV handling and persist the active key alias/rotation state.
3. Align all production Gradle modules to the single P08 compileSdk DSL and restore the missing KSP/Room compiler catalog entries/processing.
4. Complete the P15 Whisper CMake/native dependency build and P16 llama.cpp JNI/native integration.
5. Fix P16 first-time model slot registration.
6. Complete P20 Purge All so temporary audio and downloaded model weights are included as explicitly required by P03.
7. Restore only the minimum test fixtures/manifests needed to make QA scripts self-contained; remove hard-coded old paths and dependencies on historical log files.
8. Decide whether APP_SOURCE is out-of-scope prototype material or a supported companion app; do not mix it into native app production scope without an explicit decision.
9. Reconcile design/version lineage and provide the authoritative nine-path mapping if nine paths remain a locked requirement.

The missing root `settings.gradle.kts`, root `build.gradle.kts`, `:app` module and final P23 wiring are expected G9 assembly work, not independent pre-G9 bugs. Do not label the application Android-build-ready until the complete root project actually compiles in the planned Android build environment and the required runtime/device tests are completed after assembly.

## 8. Final assessment

- The agent **did perform a substantial audit-only pass** and did not modify the nested source baseline in its submitted package.
- Its report contains several valid, important findings and the core conclusion that G1–G8 are not ready for approval is justified.
- Its submission is **not fully independently auditable** because the raw logs are absent and the exact audit runtime cannot be checked.
- The report requires the qualifications above, especially the missing P20 Purge All behavior and the severity/credential-forwarding corrections.

**Recommended disposition:** `CHANGES_REQUIRED_BEFORE_G09` (or admit G9 only as an explicit remediation-and-integration stage containing the listed blockers; not as a routine final assembly of already-approved modules).

**Source modification status:** No source files were edited by this independent review.

## 9. External technical references

- Android Developers, `KeyGenParameterSpec.Builder.setRandomizedEncryptionRequired`: caller-provided IVs are rejected for GCM/CBC/CTR encryption when randomized encryption is required. https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder
- Android Gradle Plugin API, `CompileSdkSpec`: documents the typed `compileSdk { version = release(...) { minorApiLevel = ... } }` DSL. https://developer.android.com/reference/tools/gradle-api/9.5/com/android/build/api/dsl/CompileSdkSpec
