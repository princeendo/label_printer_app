# Phase 3 Task Specifications

Document model, editor and persistence. Status lives only in [TASKS.md](../../TASKS.md); dependencies and execution order are in [execution.md](execution.md).

**Gate.** Phase 3 is not approved. Every task here waits for [Q-01](../PLAN.md#open-decisions) (may Phase 3 start before Phase 2 closes). All but P3-03 and P3-04 also wait for [Q-02](../PLAN.md#open-decisions) (the proposed defaults and requirements), through P3-01. No task on this page is ready until the maintainer answers.

**How firm this page is.** P3-03 and P3-04 rest on code that exists and are specified in full. P3-01 is the design task; it settles the document schema, storage, fonts, screens and test framework. Tasks after it state their objective, constraints, interfaces and acceptance, and say which details P3-01 fixes. Paths and names marked *proposed* do not exist yet and may change in P3-01.

## Milestones

Phase 3 in [PLAN.md](../PLAN.md#phase-3-document-model-editor-and-persistence) is one block. These milestones order it so a user outcome exists early. They are a proposal ([Q-06](../PLAN.md#open-decisions)); they do not change the phase's scope.

| Milestone | Outcome | Tasks |
|---|---|---|
| 3A | Type a message, see the exact raster, print it on the P12 | P3-01 to P3-11 |
| 3B | A design is saved, listed, exported and imported | P3-12 to P3-14 |
| 3C | A design is composed from text, icons, shapes and images | P3-15 to P3-17 |
| 3D | The printer is set up and calibrated in the app; the phase is accepted | P3-18, P3-19 |

## Shared Contracts

Parallel work depends on these. Each is owned by one task; other tasks consume it and do not change it without that owner.

| Contract | Owner | Consumers |
|---|---|---|
| `MonoRaster`, `P12Profile`, `P12JobEncoder` (exist) | `printer` module | Everything that prints or previews |
| `Transport.incoming` completes when the link ends | P3-04 | P3-02, P3-08 |
| `JobOutcome` and the `runJob` signature (proposed) | P3-04 | P3-08, P3-10, P5-01 |
| Simulator fault switches (proposed) | P3-03 | P3-04, P3-08, P3-19 |
| Document types and the JSON format with its version field | P3-05, as designed in P3-01 | P3-06, P3-12, P3-13, P3-15 to P3-17, P4-01 |
| `render(document, profile): MonoRaster` (proposed) | P3-06 | P3-07, P3-10, P3-14, P3-15 |
| Version catalog `gradle/libs.versions.toml` and `app/build.gradle.kts` | P3-02 | Any task that needs a dependency asks P3-02's owner |
| Navigation routes, `AndroidManifest.xml`, `strings.xml` | P3-09 | Every screen task |

Proposed package layout under `app/src/main/kotlin/io/github/princeendo/labelprinter/`, to be confirmed in P3-01:

| Package | Holds | Status |
|---|---|---|
| `bringup` | The diagnostics screen, sample rasters, debug log | Exists |
| `transport` | `SppTransport`, `DeviceDiscovery`, and `BleTransport` if kept | Proposed; moved from `bringup` in P3-02 |
| `document` | Document types and serialization; no Android imports | Proposed |
| `render` | Canvas renderer, orientation, thresholding | Proposed |
| `library` | Saved designs, templates, import and export | Proposed |
| `print` | Connection state and the print flow | Proposed |
| `ui` | Screens and navigation | Proposed |

## P3-01: Phase 3 Design Specification

- **Purpose:** [DECISIONS.md](../agent/DECISIONS.md) requires collaborative design before implementation, and PLAN.md leaves the document format, storage and rendering-test framework "decided in Phase 3". Parallel implementation needs these fixed first.
- **Deliverable:** `docs/design/phase-3.md` (proposed), reviewed by the maintainer. Accepted decisions that are significant and durable go to DECISIONS.md.
- **Must decide, each with a recommendation and the evidence for it:**
  1. **Document model.** Element types for R1 (text, icon, shape, border, image), their properties, coordinates and units, layer order, and the format version field. A design's strip height is a property of the document, checked against `P12Profile.printableWidthDots` when printing, because the printable window is user-calibrated and may differ on ribbon ([H-10](phase-2.md#h-10-satin-ribbon-run)).
  2. **What happens when a design is taller than the connected printer's window:** refuse, scale, or center and clip. Recommend one.
  3. **Length model:** automatic from content, or fixed (the 40 mm adhesive label workflow), with the leader and trailer from [H-03](phase-2.md#h-03-leader-cutter-distance-and-minimum-trailer). Room for the Phase 4 ribbon fields without a format break.
  4. **Storage:** plain files or a database. PLAN.md proposes versioned JSON, with a zip when images are embedded.
  5. **Rendering tests:** the framework, from [I-01](investigations.md#i-01-rendering-golden-tests-on-the-jvm).
  6. **Fonts and icons:** the bundled set with licenses, from [I-02](investigations.md#i-02-fonts-and-icons-for-a-1-bit-strip).
  7. **Text rasterization:** threshold on anti-aliased output, as `textRaster` does now, or render without anti-aliasing.
  8. **Pairing and permissions:** from [I-03](investigations.md#i-03-companion-device-pairing-for-a-classic-printer).
  9. **Screens and navigation:** quick print, editor, library, printer; what each shows; one wireframe per screen.
  10. **The bring-up screen:** kept as a debug-build diagnostics screen, since the hardware checklist needs the test patterns before each release, or removed.
  11. **Package layout and the contracts above.**
  12. **Per-printer settings:** where calibration, density and the last-used printer are stored.
- **Out of scope:** ribbon repeat layout (Phase 4), error-recovery screens (Phase 5), any code.
- **Acceptance:** each item has a decision, or is an explicit question to the maintainer with its consequences; the maintainer has reviewed the document; later tasks on this page are updated where the design changes them.
- **Validation:** `git diff --check`, `agent-profile check .`, and every link resolves.
- **Uncertainty:** if H-02 is not done, the default height stays a named constant with a note. If I-01 is inconclusive, the design takes instrumented golden tests.
- **Depends on:** Q-01, Q-02, I-01, I-02, I-03. Prefers H-02, H-03 and H-06 done.

## P3-02: Dependency Baseline and Shared Transports

- **Purpose:** the build files and the transports are shared by every later task. Changing them once, first, keeps parallel tasks out of the same files.
- **Scope:**
  1. Add the dependencies P3-01 names to `gradle/libs.versions.toml` and `app/build.gradle.kts`. Record each new dependency's license; ZXing 3.5.4 (Apache-2.0) is already a dependency and has no such record.
  2. Move `SppTransport.kt` and `DeviceDiscovery.kt` from `bringup` to `transport` (proposed), and `BleTransport.kt` if [Q-03](../PLAN.md#open-decisions) keeps BLE. `DeviceDiscovery` takes a `DebugLog`; give it a plain `(String) -> Unit` logger, as `BleTransport` already has, so `transport` does not depend on `bringup`.
  3. Move `landscapeToRaster` from `bringup/SampleRasters.kt` to `render` (proposed), with its test.
- **Exclusions:** no new screens, no empty packages, no behavior change. The bring-up screen works as before.
- **Acceptance:** `./gradlew check` passes; the bring-up app, connected to **Simulated P12**, still prints every sample with `protocol errors: 0`; the third-party license record exists.
- **Conflicts:** one owner. No other task edits the version catalog, `app/build.gradle.kts` or the moved files while this is open.
- **Depends on:** P3-01, for the dependency list and package names.

## P3-03: Simulator Fault Injection

- **Purpose:** `SimulatedP12` "models the protocol as documented, not the real printer's timing or failure behavior" (its own comment). Recoverable printing, and the tests of P3-04 and P3-08, need a printer that fails on demand.
- **Files:** `printer/src/main/kotlin/io/github/princeendo/labelprinter/printer/SimulatedP12.kt`, `printer/src/test/kotlin/io/github/princeendo/labelprinter/printer/SimulatedP12Test.kt`.
- **Required behaviors, each switchable from a test:**
  1. *No completion reply:* the job's raster is recorded, but `1A 0F 0C` is not sent. This is also how firmware 1.0.0 is reported to behave.
  2. *Link drop:* at a chosen point (before the header, after a given number of raster bytes, or after the raster), `incoming` completes and later `write` calls throw `java.io.IOException`. This matches what was seen when the supply failed on 2026-10-30.
  3. *Cover opened during a job:* already possible with `setCoverOpen`; add a test that does it between raster chunks.
- **Interface (proposed):** a `Faults` data class passed to the constructor, default no faults, so existing callers and tests do not change.
- **Exclusions:** no timing simulation; no invented error replies. Add a reply only after [H-07](phase-2.md#h-07-faults-and-flow-control) observes it.
- **Acceptance:** a test per behavior; the existing 48 `printer` tests pass unchanged; `./gradlew :printer:check` passes.
- **Depends on:** Q-01 only. It does not wait for P3-01.

## P3-04: Print Session With Typed Outcomes

- **Purpose:** the product must tell the user what happened to a job. Today `runJob` in `printer/.../Transport.kt` returns the reply bytes or throws `IllegalStateException`, and it cannot see a dropped link: when `transport.incoming` ends, the collector stops, but the `AwaitCompletion` step keeps waiting until its timeout. For a 300 mm job that timeout is about 164 s (`P12JobEncoder.completionTimeoutMillis`).
- **Files:** `printer/.../printer/Transport.kt`, its tests in `SimulatedP12Test.kt` or a new `RunJobTest.kt` (proposed), and the two callers in `app/.../bringup/BringUpViewModel.kt` (`runPlan`) and `LoggedTransport.kt`.
- **Contract (proposed; this task fixes it for its consumers):**

  ```kotlin
  public sealed interface JobOutcome {
      public val replies: ByteArray                     // everything received while the job ran
      public class Completed(...) : JobOutcome          // 1A 0F 0C arrived
      public class LinkLost(public val bytesWritten: Int, ...) : JobOutcome
      public class NoCompletion(public val waitedMillis: Long, ...) : JobOutcome
  }

  public suspend fun runJob(
      transport: Transport,
      plan: JobPlan,
      replyTimeoutMillis: Long = 500,
      onStatus: (P12Status) -> Unit = {},
  ): JobOutcome
  ```

- **Required behavior:**
  1. The allowlist check still runs over every command write before any byte is sent, and still throws `IllegalArgumentException`.
  2. If `incoming` completes, or a `write` throws `IOException`, the job ends with `LinkLost` at once, not after the completion timeout.
  3. If every byte was written and no completion reply arrives in time, the job ends with `NoCompletion`. The print may still be running.
  4. Status messages that arrive during the job, such as a cover change, reach `onStatus` as they arrive.
  5. `Transport`'s documentation states that `incoming` completes when the link ends. `SppTransport`, `BleTransport` and `SimulatedP12.close` already do this. `LoggedTransport` re-emits through a `MutableSharedFlow`, which never completes; change it so the end of the inner stream ends its own.
- **Tests, with virtual time (`kotlinx-coroutines-test`, already a dependency):**
  - link drop mid-raster returns `LinkLost` with the bytes written, and the virtual clock has advanced less than the completion timeout;
  - no completion returns `NoCompletion` after the timeout;
  - a cover change mid-job reaches `onStatus` and the job still completes;
  - the existing refusal test still sees no bytes written.
- **Exclusions:** no retry, no cancel command, no user-facing text. Cancel depends on [H-07](phase-2.md#h-07-faults-and-flow-control).
- **Acceptance:** the tests above pass; the bring-up app compiles and logs each outcome; `./gradlew check` passes.
- **Replanning:** if H-07 finds a reply that reports an error during a job, add an outcome for it here.
- **Depends on:** P3-03. Prefers H-07 done.

## P3-05: Document Model and Serialization

- **Purpose:** every editor, storage and rendering task works on one document model ([PLAN.md](../PLAN.md#proposed-defaults): quick print and the editor share it).
- **Scope:** the types P3-01 designs, in `document` (proposed), with no Android imports so they are tested on the JVM; JSON encoding and decoding; the format version and the rule for reading an older or newer version.
- **Acceptance:**
  - a document of every element type survives encode then decode unchanged;
  - a file with an unknown newer version is refused with a clear error, not half-read;
  - an unknown field in a known version does not lose the rest of the document, or is refused, as P3-01 decides;
  - `./gradlew check` passes, and the tests run without an emulator.
- **Exclusions:** files on disk (P3-12), images in archives (P3-13), ribbon repeat fields beyond what P3-01 reserves.
- **Depends on:** P3-01, P3-02.

## P3-06: Renderer From Document to MonoRaster

- **Purpose:** the printed strip and the preview must be the same raster ([PRODUCT.md](../PRODUCT.md#proposed-requirements), "Faithful preview").
- **Scope:** `render(document, profile): MonoRaster` in `render` (proposed), drawing with the Android `Canvas` and the bundled fonts, rotating with `landscapeToRaster` as Print Master does (verified orientation), and thresholding as P3-01 decides. Text properties for R1: font, size, bold, italic, alignment, letter and line spacing, multiline, and fit to height.
- **Existing code to build on:** `textRaster`, `stackAlongTape` and `qrRaster` in `app/.../bringup/SampleRasters.kt`.
- **Acceptance:**
  - golden tests in the framework from I-01: fixed documents render to reviewed 1-bit images, one per element type and text property;
  - no rendered row burns a dot outside the profile's printable window;
  - the output passes `P12JobEncoder.encode` after `P12Profile.toHeadRaster`.
- **Uncertainty:** golden images depend on the default design height, so they are made after [P2-02](phase-2.md#p2-02-set-p12profile-defaults-from-the-measured-window).
- **Depends on:** P3-05, P2-02.

## P3-07: Faithful Preview

- **Purpose:** show the raster that will print, with the printable band, the leader and trailer waste, and the total length ([PRODUCT.md](../PRODUCT.md#proposed-requirements)).
- **Scope:** one composable in `ui` (proposed) that takes a `MonoRaster` and the profile and draws it landscape, as `previewBitmap` does in `SampleRasters.kt`, with the leader, trailer and length marked.
- **Acceptance:** the preview's pixels equal the raster's; the leader and trailer shown equal the H-03 figures; a 1 m raster scrolls without holding a full-size bitmap in memory.
- **Depends on:** P3-06, [H-03](phase-2.md#h-03-leader-cutter-distance-and-minimum-trailer).

## P3-08: Printer Connection and Print Flow

- **Purpose:** the product needs one place that pairs, connects, reads status and runs a job, for quick print, the editor and the printer screen.
- **Scope:** in `print` (proposed): choose a printer as I-03 decides, connect over SPP, send `P12Commands.connectQueries()`, hold the latest status, run a job with `runJob`, and expose connection and job state to the UI. A simulated printer is selectable, as it is in the bring-up app, for testers without hardware.
- **Existing code to build on:** `BringUpViewModel.connect`, `runConnectQueries` and `printRaster`.
- **Acceptance:** JVM tests drive the flow against `SimulatedP12`, including each fault from P3-03, and see the matching state; one action runs at a time; closing the screen closes the transport.
- **Exclusions:** recovery screens and retries (Phase 5); BLE unless Q-03 keeps it.
- **Depends on:** P3-02, P3-04, and I-03 through P3-01.

## P3-09: App Shell and Navigation

- **Purpose:** the screens need a host, and `MainActivity`, the manifest and `strings.xml` are shared files that one task should own.
- **Scope:** the launcher activity, theme, navigation between the screens P3-01 lists, and the route to the diagnostics screen on debug builds. The manifest permissions as I-03 decides.
- **Acceptance:** the app starts on the screen P3-01 names; each route opens; the bring-up screen is reachable on a debug build; `./gradlew check` passes, including Android lint.
- **Conflicts:** one owner for `MainActivity.kt`, `AndroidManifest.xml`, `strings.xml` and the navigation file. Screen tasks add their route through this owner.
- **Depends on:** P3-01, P3-02.

## P3-10: Quick Print

- **Purpose:** the shortest path to a useful print: type text, pick a preset, preview, print ([PRODUCT.md](../PRODUCT.md#proposed-requirements)).
- **Scope:** one screen that builds a one-text-element document, renders it (P3-06), shows it (P3-07) and prints it (P3-08). Length and repeat controls for ribbon are Phase 4.
- **Acceptance:** a UI test types a message and prints to `SimulatedP12`; the simulator's raster equals the rendered raster; each `JobOutcome` shows a distinct message.
- **Depends on:** P3-07, P3-08, P3-09.

## P3-11: Milestone 3A Hardware Acceptance

- **Purpose:** the first proof that the product path, not the bring-up path, prints what it previews.
- **Procedure (maintainer, with the printer):** print one quick-print message on adhesive tape. Compare it with the preview: orientation, text height in mm, total length, and blank leader.
- **Acceptance:** length within 1 mm per 100 mm, the criterion already used for T2; the text is not clipped at either edge; the result is recorded in a `docs/hardware/` note.
- **Depends on:** P3-10. Follows the [hardware run rules](phase-2.md#rules-for-every-hardware-run).

## P3-12: Design Library Storage

- **Purpose:** "Local saved designs" ([PRODUCT.md](../PRODUCT.md#proposed-requirements)).
- **Scope:** in `library` (proposed): save, load, list, rename, duplicate and delete designs in app-private storage, in the form P3-01 decides; bundled starter templates as read-only documents.
- **Acceptance:** JVM tests cover each operation against a temporary directory; a crash between write and rename does not leave a half-written design (write to a temporary file, then rename).
- **Depends on:** P3-05.

## P3-13: Export, Import and Backup

- **Purpose:** a portable file format for export, import and full backup ([PRODUCT.md](../PRODUCT.md#proposed-requirements)).
- **Scope:** one design to a file and back; all designs to one archive and back; through Android's Storage Access Framework, with no storage permission.
- **Acceptance:** export then import gives an equal document and an equal rendered raster; importing a damaged or newer-version file fails with a clear message and changes nothing; import never overwrites an existing design silently.
- **Depends on:** P3-12.

## P3-14: Library Screen and Starter Templates

- **Purpose:** browse saved designs and templates; duplicate, export, import and back up ([PRODUCT.md](../PRODUCT.md#core-workflows), workflow 5).
- **Scope:** the list with rendered thumbnails, the actions above, and the first templates, each made with the bundled fonts and icons only.
- **Acceptance:** a UI test creates, duplicates, exports, deletes and re-imports a design; templates cannot be overwritten.
- **Depends on:** P3-06, P3-09, P3-13.

## P3-15: Editor Core and Text

- **Purpose:** compose a design ([PRODUCT.md](../PRODUCT.md#feature-matrix): text, and move, resize, rotate, layer).
- **Scope:** the editing canvas over the strip, selection, move, resize, rotate, layer order, undo if P3-01 includes it, text editing with the R1 text properties, save to the library, print.
- **Acceptance:** UI tests add, move, resize, rotate and reorder a text element; the saved document renders to the same raster the editor shows.
- **Conflicts:** this task defines how an element type adds its tools to the editor. P3-16 and P3-17 then add theirs in separate files.
- **Depends on:** P3-06, P3-07, P3-09, P3-12.

## P3-16: Icons, Shapes and Borders

- **Scope:** insert and edit icons from the bundled set, lines, rectangles, ellipses and borders, as P3-01 lists them.
- **Acceptance:** a golden test per element; a UI test inserts one of each; every bundled asset has its license, source and revision recorded.
- **Depends on:** P3-15.

## P3-17: Image Import

- **Scope:** pick an image through the system picker, convert it to 1 bit by threshold or dither, place it as an element. Adjustment controls are R2.
- **Acceptance:** golden tests for threshold and dither on a fixed image; an oversized image is scaled down, not loaded at full size.
- **Depends on:** P3-15.

## P3-18: Printer Screen: Status, Density and Calibration

- **Purpose:** printer setup ([PRODUCT.md](../PRODUCT.md#core-workflows), workflow 6): status, calibration of the printable offset and length factor, density.
- **Scope:** battery and cover status from `P12Status`; the density levels in `P12Density`; calibration that prints `TestPatterns.widthCalibration()` and `TestPatterns.lengthRuler(profile)` and takes the user's readings into a stored `P12Profile`.
- **Constraints:** tape-present is shown as unreliable or not at all: a third party's empty roll still reported tape present. The length factor stays within `0.9..1.1`, which `P12Profile` enforces.
- **Acceptance:** entering the readings from 2026-10-30 (100.6 mm for a 100 mm ruler) produces a length factor of 0.994; the stored profile is used by the next print; a UI test covers the flow against `SimulatedP12`.
- **Depends on:** P3-08, P3-09.

## P3-19: Phase 3 Integration and Acceptance

- **Purpose:** the phase's acceptance criteria in [PLAN.md](../PLAN.md#phase-3-document-model-editor-and-persistence) are tested as a whole, not assumed from the parts.
- **Scope:**
  1. Run the full check and the golden and UI tests on the merged result.
  2. Export a design, uninstall the app, reinstall, import: the document and its raster are unchanged.
  3. Maintainer hardware check: print three designs covering text, an icon and an image; compare each with its preview as in P3-11.
  4. Update README.md's description, [PRODUCT.md](../PRODUCT.md#feature-matrix), and TASKS.md; ask the maintainer to approve the phase.
- **Acceptance:** each PLAN.md criterion has a named test or a hardware note; the maintainer's decision is recorded.
- **Depends on:** P3-11, P3-14, P3-16, P3-17, P3-18.
