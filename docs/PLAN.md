# Implementation Plan

This page holds the phases and their acceptance criteria. Current status and open actions are tracked in [TASKS.md](../TASKS.md). Each phase starts only after the previous phase meets its acceptance criteria and the maintainer approves it.

- Confirmed decisions: [DECISIONS.md](agent/DECISIONS.md).
- Evidence: [RESEARCH.md](RESEARCH.md).
- Scope and feature matrix: [PRODUCT.md](PRODUCT.md).
- Task specifications, investigations, the dependency table and execution waves: [tasks/](tasks/). Each task ID in TASKS.md links to its specification.
- The 2026-12-07 audit of this plan, with its findings and the requirement trace: [tasks/audit-2026-12-07.md](tasks/audit-2026-12-07.md).

## Proposed Defaults

These are recommendations. None of them is accepted until the maintainer confirms it; accepted defaults move to `DECISIONS.md`.

| Proposal | Assessment |
|---|---|
| Offline-first, no account | **Recommend.** Nothing in the protocol needs a network. Shipping without the `INTERNET` permission makes the privacy claim verifiable, keeps the Data safety form at "no data collected", and fits F-Droid. |
| No ads or subscription | **Recommend.** This follows from the free-app decision and is the clearest difference from Print Master. |
| Local designs with portable import, export and backup | **Recommend.** A versioned JSON document format, plus a zip archive when images are embedded, through Android's Storage Access Framework. Exact storage (plain files vs. a database) is decided in Phase 3. |
| Quick print alongside a visual editor | **Recommend.** Quick print is the shortest path to a useful ribbon. Both share one document model. |
| Native Kotlin with Jetpack Compose | **Recommend.** It is first-class for Android Bluetooth and Canvas text rendering. A cross-platform framework adds a bridge for Bluetooth and rendering with no current iOS need. |
| Small rendering/printer boundary | **Recommend, concretely:** the app renders a design to a `MonoRaster` (1-bit, 96 dots wide, N rows). A pure-Kotlin `printer` module turns a raster plus job options into a write sequence for a `Transport` and decodes status replies. No plugin registry until a second printer exists. |
| Simulated printer or preview mode | **Recommend.** A `SimulatedP12` transport decodes the exact bytes back into an image and emits plausible status replies. It serves unit tests, UI tests, and testers without hardware. |

Further proposals from the research:

- **Allowlist, not pass-through.** Send only allowlisted commands; never ESC 7, firmware-update or serial-write commands.
- **Transports.** SPP first, BLE second, unless the hardware experiment says otherwise. Use `CompanionDeviceManager` for pairing.
- **Android levels.** `minSdk` 26, `targetSdk` 36.
- **Open materials.** Open fonts (OFL) and icons (for example Material Symbols, Apache-2.0); [ZXing](https://github.com/zxing/zxing) core (Apache-2.0) for barcodes in R2. Re-check each license when it is adopted. ZXing core 3.5.4 is already a dependency of the bring-up app, for its QR sample; its license record is part of [P3-02](tasks/phase-3.md#p3-02-dependency-baseline-and-shared-transports).
- **Rendering tests.** Compare 1-bit rasters against reviewed golden images. Choose the framework in Phase 3; Roborazzi on Robolectric and instrumented tests are both candidates. [I-01](tasks/investigations.md#i-01-rendering-golden-tests-on-the-jvm) is the check that decides.

## Architecture Sketch (Proposed)

```text
app (Android, Compose)                      printer (pure Kotlin/JVM)
  document model + editor UI                  MonoRaster
  Android Canvas renderer --MonoRaster-->     P12 profile (dots, offset, length factor)
  persistence, import/export                  P12 job encoder  -> write plan
  Bluetooth transports (SPP, BLE) <--------   Transport interface
  printer screen                              P12 status decoder, command allowlist
                                              SimulatedP12, test patterns
```

The document model stays in `app` until something else needs it.

## Testing Strategy

| Layer | What it covers | Hardware needed |
|---|---|---|
| JVM unit tests (`printer`) | Byte framing, bit packing and order, the offset/width window, row counts, chunking and pacing math, status decoding (including concatenated or duplicated replies and the inverted cover), the allowlist, simulated-printer round trip | No |
| JVM unit tests (`app` logic) | Ribbon layout math (repeats, spacing, end margins, total length), document serialization round trip and versioning | No |
| Rendering tests | Fixed documents rendered to 1-bit rasters and compared with reviewed golden images; font and threshold regressions | No |
| Emulator UI tests | Editor, quick print, library, import/export, and print-flow states using `SimulatedP12` | No (the emulator cannot reach a real printer) |
| Manual hardware checklist | The test patterns and media checks from RESEARCH, run on every transport or firmware change and before each release | Yes |

As of 2026-12-07 only the first row and a few pure-function tests in `app` exist. There is no rendering-test or UI-test setup yet, and `./gradlew check` runs no test on an emulator.

## Phases

### Phase 0: Research Closure (complete)

**Work:**

- Maintainer decisions (below).
- The purchase.
- Toolchain installation.
- Optionally, inspect the current Print Master app: what is gated, ribbon controls, mirror semantics, density range.

**Done when:**

- the printer, tapes and phone are available;
- a JDK and the Android SDK are installed;
- the remote repository is confirmed usable.

### Phase 1: Protocol Core Without Hardware (complete)

**Goal:** a tested pure-Kotlin `printer` module that produces the documented P12 byte stream and decodes status replies, plus a simulated printer. Brief below.

**Acceptance:**

- `./gradlew :printer:check` passes.
- Encoded test patterns match independently derived expected bytes.
- `SimulatedP12` round-trips every pattern back to the same raster.
- No Android scaffold exists yet beyond what the build needs.

### Phase 2: Hardware Bring-Up Experiment

**Goal:** answer the feasibility question on real hardware.

**Work:**

- Add a minimal `app` with one debug bring-up screen:
  - pair or select a device;
  - connect over SPP or BLE;
  - send queries;
  - print T1–T3 and long or repeated jobs;
  - show and export a log.
- Run the [Hardware Validation Plan](RESEARCH.md#hardware-validation-plan).

**Acceptance:**

- The plan's success criteria are met.
- Results are recorded in `docs/hardware/` and RESEARCH is updated to **VERIFIED** where measured.
- The printer profile defaults are updated from measurements.
- If a failure from "Failures That Change the Plan" occurs, stop and revise this plan with the maintainer.

**Requires:** maintainer authorization to interact with the printer. Given on 2026-10-30, within the command allowlist.

**Remaining work:** the hardware runs H-01 to H-11 and the tasks P2-01 to P2-04, specified in [tasks/phase-2.md](tasks/phase-2.md). That page maps each success criterion to its evidence.

### Phase 3: Document Model, Editor and Persistence

**Work:**

- Versioned document model.
- Android renderer producing a `MonoRaster`.
- Quick print and the editor: text, open fonts, icons, basic shapes and borders, basic image import, move/resize/rotate/layer.
- Faithful preview, showing the printable band, leader and trailer.
- Local library with starter templates.
- Export, import and backup.
- Printer screen: status, calibration, density. The density command was decoded on 2026-10-30.

**Acceptance:**

- Rendering golden tests and UI tests pass using `SimulatedP12`.
- A design survives export → reinstall → import unchanged.
- Printed output matches the preview within the calibration tolerance.

**Proposed refinements (Q-06):**

- "Unchanged" means the imported document equals the exported one and renders to an equal raster.
- "Within the calibration tolerance" means a length error of at most 1 mm per 100 mm, the Phase 2 criterion, and no content clipped at either edge of the measured printable window. An across-tape tolerance in dots is set after [H-02](tasks/phase-2.md#h-02-printable-window-to-the-dot).
- The phase is built in four milestones, so that typing a message and printing it works before the editor is built: 3A quick print end to end, 3B library and export, 3C editor, 3D printer screen and acceptance. See [tasks/phase-3.md](tasks/phase-3.md#milestones).

**Not yet covered by this phase's work list, and added as tasks:** pairing and connection handling in the product (P3-08), a print session that reports a dropped link or a missing completion reply (P3-04), auto-fit of text to the strip height and fixed-length labels (P3-01, P3-06), and what becomes of the bring-up screen (P3-01).

### Phase 4: Ribbon Workflows

**Work:**

- Ribbon length and repeat count.
- Motif and message repetition with spacing.
- End margins for bow tails.
- Event favors (N copies with spacing).
- Media presets: adhesive and satin, with density and mirror where needed.
- Job chaining if the hardware sets a length cap.

**Acceptance:**

- A 1 m repeating ribbon and a 10-favor batch print correctly on satin ribbon tape.
- Layout math is unit-tested.
- Seams between chained jobs are documented and visible in the preview.

**Proposed refinements (Q-06):** "print correctly" means the measured length is within 1 mm per 100 mm, the repeat count and blank end margins match the preview, and the maintainer accepts the legibility. The seam criterion applies only if [H-11](tasks/phase-2.md#h-11-one-metre-single-job) finds a length cap. Task outlines: [tasks/later-phases.md](tasks/later-phases.md#phase-4-ribbon-workflows).

### Phase 5: Release Hardening and Publication

**Work:**

- Error recovery: disconnect, cover open, tape out.
- Accessibility pass.
- Permissions flow from Android 8 (API 26) to the current release. Only API 37 has been run so far.
- Final public name. The application ID is already decided.
- Generate the app signing key and back it up offline; supply it to Play App Signing (see DECISIONS).
- Privacy policy page and in-app link.
- Data safety form.
- Register the package for developer verification.
- Play listing assets created independently.
- Closed test: at least 12 testers for 14 days on a personal account.
- F-Droid metadata.

**Acceptance:**

- A production access application is submitted.
- A signed release and its source are tagged.

**Proposed refinements (Q-06):** the release is also published on GitHub Releases and submitted to F-Droid, the other two channels in DECISIONS.md. Work this list does not name is added as tasks: best-effort cancel from the feature matrix (P5-01; copies are P4-04), third-party license notices, a statement of tested firmware, user documentation including power supply, a re-check of store requirements, and a reproducible-build check. Task outlines: [tasks/later-phases.md](tasks/later-phases.md#phase-5-release-hardening-and-publication).

**Requires:** maintainer approval for the Play registration fee, publishing, and any public announcement. Local APK development and testing never depend on Play.

### Phase 6: Feature Expansion

R2 and later, from the [PRODUCT.md](PRODUCT.md) feature matrix:

- QR codes and barcodes;
- dates and serial numbering;
- print history;
- grouping and locking;
- CSV batch and variable fields;
- tables;
- FLOSS-only OCR and voice input.

Additional printers follow once the P12 is validated; [vivier/phomemo-tools](https://github.com/vivier/phomemo-tools) (GPL-3.0) is a reference for other Phomemo models. Each feature ships with tests and a feature-matrix update.

## Phase 1 Brief

Completed 2026-10-22; kept as the record of Phase 1's scope. Where the implementation went further than the brief:

- The code compiles for Java 17 bytecode while running on JBR 25.
- `P12Profile.toHeadRaster` places content inside the printable band; the encoder accepts only full 96-dot head rasters.
- `runJob` executes a plan on a `Transport`, enforcing the allowlist before any byte is written.
- T1 uses byte blocks and edge wedges instead of numbered ticks, which cannot be rendered without fonts.

**Prerequisites:**

- Android Studio's bundled JetBrains Runtime is available. As of 2026-10-22 it is Android Studio 2026.2 with JBR 25, at `/Applications/Android Studio.app/Contents/jbr/Contents/Home`.
- The maintainer has approved adding a Gradle wrapper to the repository.

Do not install system-wide tools without approval.

**Steps:**

1. **Create the build.** A Gradle (Kotlin DSL) build with a version catalog and committed wrapper, and a single `printer` module using the Kotlin/JVM plugin.
   - Use a Gradle version that supports the available JDK.
   - Set the JVM target explicitly.
   - Package: `io.github.princeendo.labelprinter.printer`. Use JUnit 5 or `kotlin.test`, plus ktlint or the Kotlin formatter the maintainer prefers (default: ktlint via Gradle plugin). Put `SPDX-License-Identifier: GPL-3.0-only` in source file headers.
2. **Write the types in `printer`.** All code is written independently from the facts in [RESEARCH.md](RESEARCH.md); copy no third-party code.
   - `MonoRaster`: width in dots, row count, packed MSB-first rows, 1 = burn.
   - `P12Profile`: 96 head dots and 12 bytes per line. Default printable offset 4 and width 88, from the third-party measurement; both are overridable. Length factor 1.0 by default.
   - `P12JobEncoder`: produces a write plan:
     1. the six query packets, each followed by a reply wait;
     2. `1B 40`;
     3. `1D 76 30 00 0C 00 <rows LE16>`;
     4. raster chunks with a configurable size;
     5. `1B 64 0D 1B 64 0D`;
     6. a computed post-job wait.

     It rejects rasters wider than 96 dots or longer than 65535 rows.
   - `P12StatusDecoder`: parses a byte stream into `1A`-tagged replies for the documented tags. Handles concatenated, partial, duplicated and unsolicited replies. Decodes `1A 05 99` as cover **open**.
   - `CommandAllowlist`: only documented commands may be sent.
   - `Transport` interface: suspend write, flow of incoming bytes, close.
   - `SimulatedP12` transport: parses the plan back into a `MonoRaster`, records jobs, and answers queries with configurable status.
   - `TestPatterns`:
     - T1: dot-index ticks across 96 dots;
     - T2: a 100 mm ruler at 203 dpi;
     - T3: solid block, checkerboard, hairlines.
3. **Write the tests.**
   - Byte-exact headers for several row counts, including the little-endian boundary at 256 rows.
   - Bit order and the offset window.
   - Chunk boundaries.
   - Decoder edge cases.
   - The allowlist refuses ESC 7, `1F 11 0F` and `1B 4E 08`.
   - Simulated round trip for every pattern.
   - Derive expected bytes by hand in the tests rather than from another project's output files.
4. **Update the docs.** Update `README.md` with build and test commands. Update RESEARCH or PLAN only if a finding changes.
5. **Validate.** Run `./gradlew :printer:check` and `git diff --check`. Report results without claiming any hardware behavior.

**Out of scope:** the Android app module, Bluetooth code, the UI, and any printer interaction.

## Open Decisions

The 2026-10-22 answers on license, application ID and distribution are recorded in [DECISIONS.md](agent/DECISIONS.md). The answers on hardware, toolchain, test phone and the Print Master capture are tracked as tasks in [TASKS.md](../TASKS.md).

Still open, for the maintainer. Each has an ID in TASKS.md. An answer that is significant and durable moves to DECISIONS.md.

### Q-01: May Phase 3 Start Before Phase 2 Closes?

- **The conflict:** this plan says each phase starts only after the previous one meets its acceptance criteria. Phase 2 cannot close until satin ribbon is printed, and no ribbon tape is on hand. Most of Phase 3 does not depend on the ribbon result.
- **Options:**
  1. *Preparation and hardware-independent work start now* (recommended): the spikes I-01 to I-03, the design P3-01, and Phase 3 tasks whose inputs are measured. Tasks that need a hardware result stay blocked on that result. Risk: if the ribbon run fails badly enough to change the printer, design work on a 96-dot strip is partly wasted; the document model and editor are not.
  2. *Design only:* the spikes and P3-01, no product code until Phase 2 closes.
  3. *Wait:* nothing in Phase 3 until Phase 2 closes. No agent work is then available beyond P2-01 to P2-03.
- **Why the recommendation:** the reason DECISIONS.md gives for the gate was that an independent app might not drive the printer at all. That is answered for adhesive tape: this project's app has printed T1 to T3 and a 300 mm job.
- **Affects:** every `I` and `P3` task.

### Q-02: Proposed Defaults and Requirements

- **Question:** accept, revise or reject each row of [Proposed Defaults](#proposed-defaults) and "Further proposals" above, and the proposed requirements and the R1 column of the feature matrix in [PRODUCT.md](PRODUCT.md#feature-matrix).
- **Consequence:** Phase 3's scope is the R1 column. Until it is accepted, Phase 3 tasks are specified against proposals.
- **Affects:** P3-01 and everything after it; I-02.

### Q-03: SPP Only in the First Release?

- **Evidence:** SPP printed on this unit, Print Master uses it, and every Android phone with Bluetooth supports it. BLE has code in the bring-up app and no hardware run.
- **Options:** *SPP only, BLE stays in diagnostics* (recommended; it removes chunk-size and pacing tuning from the product); or *both transports*, which needs H-09 and BLE handling in P3-08.
- **Affects:** H-09, P3-02, P3-08.

### Q-04: Public Name and Branding

Needed before Phase 5 store assets (P5-08). The application ID is already decided and does not depend on it.

### Q-05: Protocol for Parallel Agents

- **Question:** confirm or change the proposal in [tasks/execution.md](tasks/execution.md#branch-and-integration-protocol-proposed): one branch per task, an integrator who merges in a stated order, and whether agents may commit and push those branches. Separately: whether to add a hosted check (for example GitHub Actions running `./gradlew check`). A hosted check is a new service, which the repository preferences ask to have approved.
- **Consequence:** without an answer, agents prepare changes but do not commit, and parallel work is merged by hand.

### Q-06: Milestones and Refined Acceptance Criteria

- **Question:** accept the "Proposed refinements" paragraphs under Phases 3, 4 and 5 above.
- **Consequence:** they make the acceptance criteria measurable and put quick print ahead of the editor. They add no feature that PRODUCT.md does not list.
