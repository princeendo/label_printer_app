# Tasks

The single status tracker for this project.

- Phase scope and acceptance criteria are in [docs/PLAN.md](docs/PLAN.md); durable decisions are in [docs/agent/DECISIONS.md](docs/agent/DECISIONS.md).
- Each task has a stable ID and a specification under [docs/tasks/](docs/tasks/). Specifications never carry status; this file does.
- Dependencies, parallel waves and file ownership are in [docs/tasks/execution.md](docs/tasks/execution.md).
- Update this file in the same change that completes, adds, or blocks a task. Change only the lines of the tasks you own, so parallel branches merge cleanly.
- Move finished items to **Done** with the date, and prune **Done** once a phase closes.

**Current phase:** 2, hardware bring-up. The printer arrived on 2026-10-30. Phase 3 is not approved; see Q-01.

## Reading This File

| Status | Meaning |
|---|---|
| **Ready** | Every hard dependency is done; the task can start. |
| **Blocked** | Waits for the listed tasks. |
| **Gated** | Waits for a maintainer decision or a phase approval. |
| **Optional** | Not needed to close its phase. |

| Prefix | Kind | Who |
|---|---|---|
| `Q` | Decision | Maintainer |
| `M` | Purchase or action | Maintainer |
| `H` | Hardware run | Maintainer, with the printer; an agent prepares and records |
| `I` | Investigation or spike | Agent |
| `P2` to `P5` | Engineering task in that phase | Agent |

## Maintainer Decisions

Questions and their consequences are in [docs/PLAN.md](docs/PLAN.md#open-decisions).

- [ ] **Q-01** May Phase 3 design and hardware-independent work start before the ribbon run closes Phase 2? Gates all of Phase 3.
- [ ] **Q-02** Accept or revise the proposed defaults in PLAN.md and the proposed requirements and R1 column in PRODUCT.md. Gates Phase 3.
- [ ] **Q-03** Ship SPP only in the first release, leaving BLE in diagnostics? Gates H-09.
- [ ] **Q-04** Choose the public name and branding. Needed before Phase 5 store assets.
- [ ] **Q-05** Confirm the branch, integration and CI protocol for parallel agents. Until then agents do not commit or push.
- [ ] **Q-06** Accept the proposed Phase 3 milestones and the refined acceptance criteria.

## Maintainer Actions

- [ ] **M-01** Order satin ribbon tape, at least three cassettes. *Ready.* [Spec](docs/tasks/phase-2.md#m-01-order-satin-ribbon-tape)
- [ ] **M-02** Have six AAA batteries on hand. *Ready; optional.* [Spec](docs/tasks/phase-2.md#m-02-six-aaa-batteries)
- [ ] **M-03** Generate the app signing key and back it up offline, before the first public release. *Not needed until Phase 5.* [Spec](docs/tasks/later-phases.md#phase-5-release-hardening-and-publication)

## Phase 2: Hardware Runs

These follow the [Hardware Validation Plan](docs/RESEARCH.md#hardware-validation-plan). The maintainer authorized printer interaction on 2026-10-30, limited to the command allowlist. Run sheets: [docs/tasks/phase-2.md](docs/tasks/phase-2.md).

- [ ] **H-01** Unit and capture record gaps: color, power type, charger rating, Print Master observations, phone-camera QR scan. *Ready.* [Spec](docs/tasks/phase-2.md#h-01-unit-and-capture-record-gaps)
- [ ] **H-02** Printable window to the dot, from the T1 wedges. *Ready.* [Spec](docs/tasks/phase-2.md#h-02-printable-window-to-the-dot)
- [ ] **H-03** Leader, cutter distance and minimum trailer. *Ready.* [Spec](docs/tasks/phase-2.md#h-03-leader-cutter-distance-and-minimum-trailer)
- [ ] **H-04** Density levels on adhesive tape. *Ready.* [Spec](docs/tasks/phase-2.md#h-04-density-levels-on-adhesive-tape)
- [ ] **H-05** Five consecutive jobs, recorded. *Ready.* [Spec](docs/tasks/phase-2.md#h-05-five-consecutive-jobs)
- [ ] **H-06** Discovery and pairing without Print Master. *Ready.* [Spec](docs/tasks/phase-2.md#h-06-discovery-and-pairing-record)
- [ ] **H-07** Faults and flow control: cover, link drop, no cassette. *Ready.* [Spec](docs/tasks/phase-2.md#h-07-faults-and-flow-control)
- [ ] **H-08** Battery power and supply ratings. *Blocked: M-02. Optional for Phase 2.* [Spec](docs/tasks/phase-2.md#h-08-battery-power-and-supply-ratings)
- [ ] **H-09** BLE transport. *Gated: Q-03. Optional.* [Spec](docs/tasks/phase-2.md#h-09-ble-transport-optional)
- [ ] **H-10** Satin ribbon run. *Blocked: M-01, P2-01.* [Spec](docs/tasks/phase-2.md#h-10-satin-ribbon-run)
- [ ] **H-11** One-metre single job, on ribbon. *Blocked: M-01, H-10.* [Spec](docs/tasks/phase-2.md#h-11-one-metre-single-job)

## Phase 2: Engineering

- [ ] **P2-01** Gift-message sample in the bring-up app. *Ready.* [Spec](docs/tasks/phase-2.md#p2-01-gift-message-sample-in-the-bring-up-app)
- [ ] **P2-02** Set `P12Profile` defaults from the measured window. *Blocked: H-02.* [Spec](docs/tasks/phase-2.md#p2-02-set-p12profile-defaults-from-the-measured-window)
- [ ] **P2-03** Power-supply guidance for users. *Ready for a first version; revise after H-01 and H-08.* [Spec](docs/tasks/phase-2.md#p2-03-power-supply-guidance-for-users)
- [ ] **P2-04** Phase 2 closure and the maintainer's approval. *Blocked: H-02, H-05, H-06, H-10, P2-02.* [Spec](docs/tasks/phase-2.md#p2-04-phase-2-closure)

## Investigations

Ranked with the hardware runs in [docs/tasks/investigations.md](docs/tasks/investigations.md).

- [ ] **I-01** Rendering golden tests on the JVM. *Gated: Q-01.* [Spec](docs/tasks/investigations.md#i-01-rendering-golden-tests-on-the-jvm)
- [ ] **I-02** Fonts and icons for a 1-bit strip. *Gated: Q-01, Q-02.* [Spec](docs/tasks/investigations.md#i-02-fonts-and-icons-for-a-1-bit-strip)
- [ ] **I-03** Companion-device pairing for a Classic printer. *Gated: Q-01. Blocked: H-06.* [Spec](docs/tasks/investigations.md#i-03-companion-device-pairing-for-a-classic-printer)
- [ ] **I-04** Reproducible release build. *Blocked: P5-04.* [Spec](docs/tasks/investigations.md#i-04-reproducible-release-build)
- [ ] **I-05** Print Master mirror semantics. *Optional.* [Spec](docs/tasks/investigations.md#i-05-print-master-mirror-semantics-optional)
- [ ] **I-06** Store requirements re-check. *Blocked: P4-06.* [Spec](docs/tasks/investigations.md#i-06-store-requirements-re-check)

## Phase 3: Document Model, Editor and Persistence

Not approved. Every task is *Gated: Q-01* in addition to what its line lists; all but P3-03 and P3-04 also wait for Q-02, through P3-01. Specifications: [docs/tasks/phase-3.md](docs/tasks/phase-3.md).

Milestone 3A, type a message and print it:

- [ ] **P3-01** Phase 3 design specification. *Blocked: I-01, I-02, I-03.* [Spec](docs/tasks/phase-3.md#p3-01-phase-3-design-specification)
- [ ] **P3-02** Dependency baseline and shared transports. *Blocked: P3-01.* [Spec](docs/tasks/phase-3.md#p3-02-dependency-baseline-and-shared-transports)
- [ ] **P3-03** Simulator fault injection. *Gated only.* [Spec](docs/tasks/phase-3.md#p3-03-simulator-fault-injection)
- [ ] **P3-04** Print session with typed outcomes. *Blocked: P3-03.* [Spec](docs/tasks/phase-3.md#p3-04-print-session-with-typed-outcomes)
- [ ] **P3-05** Document model and serialization. *Blocked: P3-01, P3-02.* [Spec](docs/tasks/phase-3.md#p3-05-document-model-and-serialization)
- [ ] **P3-06** Renderer from document to `MonoRaster`. *Blocked: P3-05, P2-02.* [Spec](docs/tasks/phase-3.md#p3-06-renderer-from-document-to-monoraster)
- [ ] **P3-07** Faithful preview. *Blocked: P3-06, H-03.* [Spec](docs/tasks/phase-3.md#p3-07-faithful-preview)
- [ ] **P3-08** Printer connection and print flow. *Blocked: P3-02, P3-04.* [Spec](docs/tasks/phase-3.md#p3-08-printer-connection-and-print-flow)
- [ ] **P3-09** App shell and navigation. *Blocked: P3-01, P3-02.* [Spec](docs/tasks/phase-3.md#p3-09-app-shell-and-navigation)
- [ ] **P3-10** Quick print. *Blocked: P3-07, P3-08, P3-09.* [Spec](docs/tasks/phase-3.md#p3-10-quick-print)
- [ ] **P3-11** Milestone 3A hardware acceptance. *Blocked: P3-10.* [Spec](docs/tasks/phase-3.md#p3-11-milestone-3a-hardware-acceptance)

Milestone 3B, save and share a design:

- [ ] **P3-12** Design library storage. *Blocked: P3-05.* [Spec](docs/tasks/phase-3.md#p3-12-design-library-storage)
- [ ] **P3-13** Export, import and backup. *Blocked: P3-12.* [Spec](docs/tasks/phase-3.md#p3-13-export-import-and-backup)
- [ ] **P3-14** Library screen and starter templates. *Blocked: P3-06, P3-09, P3-13.* [Spec](docs/tasks/phase-3.md#p3-14-library-screen-and-starter-templates)

Milestone 3C, compose a design:

- [ ] **P3-15** Editor core and text. *Blocked: P3-06, P3-07, P3-09, P3-12.* [Spec](docs/tasks/phase-3.md#p3-15-editor-core-and-text)
- [ ] **P3-16** Icons, shapes and borders. *Blocked: P3-15.* [Spec](docs/tasks/phase-3.md#p3-16-icons-shapes-and-borders)
- [ ] **P3-17** Image import. *Blocked: P3-15.* [Spec](docs/tasks/phase-3.md#p3-17-image-import)

Milestone 3D, printer setup and phase acceptance:

- [ ] **P3-18** Printer screen: status, density and calibration. *Blocked: P3-08, P3-09.* [Spec](docs/tasks/phase-3.md#p3-18-printer-screen-status-density-and-calibration)
- [ ] **P3-19** Phase 3 integration and acceptance. *Blocked: P3-11, P3-14, P3-16, P3-17, P3-18.* [Spec](docs/tasks/phase-3.md#p3-19-phase-3-integration-and-acceptance)

## Phase 4: Ribbon Workflows

Not approved. Outlines, to be specified when the phase opens: [docs/tasks/later-phases.md](docs/tasks/later-phases.md#phase-4-ribbon-workflows).

- [ ] **P4-01** Ribbon layout math. *Blocked: P3-19, P2-04, H-03.*
- [ ] **P4-02** Ribbon controls and full-length preview. *Blocked: P4-01.*
- [ ] **P4-03** Media presets. *Blocked: P3-19, P2-04.*
- [ ] **P4-04** Event favors. *Blocked: P4-02.*
- [ ] **P4-05** Job chaining, only if H-11 finds a length cap. *Blocked: P4-01, H-11.*
- [ ] **P4-06** Phase 4 acceptance on satin ribbon. *Blocked: P4-02, P4-03, P4-04, M-01.*

## Phase 5: Release Hardening and Publication

Not approved. Outlines: [docs/tasks/later-phases.md](docs/tasks/later-phases.md#phase-5-release-hardening-and-publication). Every task is *Blocked: P4-06* in addition to what its line lists.

- [ ] **P5-01** Error recovery. *Blocked: H-07.*
- [ ] **P5-02** Permissions and pairing on every supported version.
- [ ] **P5-03** Accessibility pass.
- [ ] **P5-04** Release build. *Blocked: M-03.*
- [ ] **P5-05** Third-party notices and About.
- [ ] **P5-06** Privacy policy and Data safety answers.
- [ ] **P5-07** Firmware and model compatibility.
- [ ] **P5-08** Name, branding and store assets. *Blocked: Q-04.*
- [ ] **P5-09** Play Console steps and the closed test. *Blocked: P5-03, P5-05, P5-06, P5-07, P5-08, P5-11, P5-12, I-06.*
- [ ] **P5-10** GitHub release and F-Droid. *Blocked: P5-04, P5-12, I-04.*
- [ ] **P5-11** User documentation. *Blocked: P2-03.*
- [ ] **P5-12** Pre-release hardware checklist. *Blocked: P5-01, P5-02, P5-04.*

## Phase 6: Feature Expansion

A backlog, not decomposed. See [docs/tasks/later-phases.md](docs/tasks/later-phases.md#phase-6-feature-expansion).

## Done

- 2026-12-07:
  - Plan and ledger audit. Tasks now have IDs, specifications, a dependency table and execution waves. Findings are in [docs/tasks/audit-2026-12-07.md](docs/tasks/audit-2026-12-07.md).
- 2026-10-30:
  - Validation steps 2 to 4 in part, over SPP on white adhesive tape: status replies; T1, T2, T3, text and QR; the length factor (0.994); a 300 mm single job. See [first prints](docs/hardware/2026-10-30-first-prints.md). What remains is H-01 to H-07.
  - Print Master baseline capture (plan step 0): SPP transport, density `1F 11 02 n`, job framing, the `1A 0F 0C` completion reply, and the unit's firmware (0.1.9). The encoder, allowlist and bring-up app now follow Print Master's framing. See [the capture](docs/hardware/2026-10-30-print-master-capture.md). Four observations it left open are in H-01.
  - Maintainer approved the Phase 2 bring-up app and printer interaction within the command allowlist.
  - **Phase 2 bring-up app:** Android `app` module (AGP 9.5, Compose, `minSdk` 26, `targetSdk` 36, no `INTERNET` permission) with SPP and BLE transports, device discovery and SDP lookup, status queries, T1–T3, text and QR samples, repeat and long jobs, a raster preview, and a timed, redacted log with export. Exercised on the API 37 emulator against `SimulatedP12`: every job round-tripped to the sent raster with no protocol errors, including the 1 m ruler. BLE has not been run on real hardware.
- 2026-10-22:
  - Repository set up with agent-profile, GPLv3 license, research, product scope, and phased plan.
  - Maintainer decisions recorded: GPLv3 (kept as GPL-3.0-only), application ID, and distribution channels with one signing key.
  - GitHub remote confirmed reachable (empty repository).
  - P12 purchased (Amazon B0FRMC2PHR); awaiting delivery.
  - Android Studio 2026.2 installed with JBR 25. Android SDK installed (platform android-37, build-tools 36.0.0).
  - Pixel 9 Pro designated as the test phone.
  - Initial repository setup committed and pushed to `origin/main`.
  - **Phase 1 complete:**
    - Gradle 9.8.2 wrapper (checksum-pinned).
    - Kotlin 2.4.21 `printer` module: raster, profile, job encoder, status decoder, command allowlist, `runJob`, `SimulatedP12`, and T1–T3 patterns.
    - 44 unit tests and ktlint pass via `./gradlew check`. No hardware involved.
    - See the [Phase 1 brief](docs/PLAN.md#phase-1-brief).
