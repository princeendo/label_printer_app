# Phase 4 to Phase 6 Task Outlines

Status lives only in [TASKS.md](../../TASKS.md); dependencies and execution order are in [execution.md](execution.md).

These phases are not approved, and each depends on results that do not exist yet. The tasks below state their objective, constraints, acceptance and planning gate. They are not implementation specifications. Whoever opens a phase first turns its outlines into full specifications, as [phase-3.md](phase-3.md) does, using the results named in each gate.

## Phase 4: Ribbon Workflows

Scope and acceptance: [PLAN.md](../PLAN.md#phase-4-ribbon-workflows). The phase serves the primary use case: quick ribbon, designed ribbon and event favors ([PRODUCT.md](../PRODUCT.md#core-workflows), workflows 1 to 3).

**Phase gate:** Phase 3 accepted ([P3-19](phase-3.md#p3-19-phase-3-integration-and-acceptance)), Phase 2 closed ([P2-04](phase-2.md#p2-04-phase-2-closure)), and the maintainer's approval. Ribbon tape for acceptance prints ([M-01](phase-2.md#m-01-order-satin-ribbon-tape)).

| ID | Task | Objective and constraints | Acceptance | Planning gate |
|---|---|---|---|---|
| P4-01 | Ribbon layout math | Pure functions, no Android imports: from a motif length, repeat count or total length, spacing and end margins, give the row layout and the total length including the leader and trailer. Copies for favors use the same math. | JVM tests for repeats, spacing, end margins, total length and rounding to rows; the PLAN.md criterion "layout math is unit-tested". | Document model (P3-05); leader and trailer ([H-03](phase-2.md#h-03-leader-cutter-distance-and-minimum-trailer)) |
| P4-02 | Ribbon controls and full-length preview | Length or repeat count, spacing and end margins in quick print and the editor; the preview shows the whole ribbon. | A UI test sets a repeat count and prints to `SimulatedP12`; the simulator's raster equals the layout's. | P4-01; quick print (P3-10); editor (P3-15) |
| P4-03 | Media presets | Adhesive and satin presets: density, mirror if needed, and the printable window if it differs on ribbon. | Each preset's values cite a hardware note; choosing a preset changes the encoded density byte, checked against `SimulatedP12.PrintedJob.density`. | [H-10](phase-2.md#h-10-satin-ribbon-run) results; printer settings (P3-18). Do not guess preset values before H-10. |
| P4-04 | Event favors | N copies of a short design with spacing or cut marks, as one job where the length allows. | A UI test prints 10 copies to the simulator; the raster holds 10 motifs at the stated spacing. | P4-01, P4-02 |
| P4-05 | Job chaining (conditional) | Only if [H-11](phase-2.md#h-11-one-metre-single-job) finds a length cap. Split a long ribbon into jobs at or under the cap; show the seams in the preview. | Layout tests for the split; a hardware print showing the seam, recorded in a hardware note. | H-11. If H-11 passes, this task is closed as not needed, and 2 m stays a documented, untested length. |
| P4-06 | Phase 4 acceptance on satin ribbon | Maintainer prints a 1 m repeating ribbon and a 10-favor batch on satin ribbon. | Measured length within 1 mm per 100 mm; the repeat count and end margins match the preview; the maintainer accepts legibility; results in a hardware note. | P4-02 to P4-04, P4-05 if open; M-01 |

**Known uncertainty:** whether mirroring is needed, whether ribbon has a narrower window, and whether a 1 m job prints are all open until H-10 and H-11. P4-03 and P4-05 cannot be specified further before then.

## Phase 5: Release Hardening and Publication

Scope and acceptance: [PLAN.md](../PLAN.md#phase-5-release-hardening-and-publication). Completion of this phase is the first public release.

**Phase gate:** Phase 4 accepted, and the maintainer's approval. Publishing, the Play registration fee and any announcement each need their own explicit approval (`docs/agent/PREFERENCES.md`).

| ID | Task | Objective and constraints | Acceptance | Planning gate |
|---|---|---|---|---|
| P5-01 | Error recovery | A clear message and a way forward for each `JobOutcome` and for cover open, a switched-off printer and a failed connection. Best-effort cancel, the feature matrix's R1 item, in whatever form H-07 shows is possible. A check before printing for rows heavier than a weak supply carries, if H-08 shows batteries fail on them. Tape-out is not detectable from status. | UI tests against each simulator fault; every message names what the user should do. | [H-07](phase-2.md#h-07-faults-and-flow-control), [H-08](phase-2.md#h-08-battery-power-and-supply-ratings); print session (P3-04) |
| P5-02 | Permissions and pairing on every supported version | The pairing and permission flow from API 26 to the current release. The manifest already splits permissions at API 30/31; only API 37 has been run. | The flow passes on emulators at API 26, 30, 31, 33 and the current level; a real print on the Pixel. No older phone exists, so printing below the Pixel's version stays untested and is documented as such. | I-03 result |
| P5-03 | Accessibility pass | Proposed checks: every control has a TalkBack label; touch targets are at least 48 dp; nothing clips at 200% font scale; Accessibility Scanner reports no errors. | Each check recorded per screen. | Screens complete |
| P5-04 | Release build | Version name and code, release build type, signing from an untracked `keystore.properties`, AAB and APK outputs. No Play Services, Firebase, or `INTERNET` permission. | A signed build installs over the previous one; the merged manifest has no `INTERNET` permission. [I-04](investigations.md#i-04-reproducible-release-build) then checks reproducibility. | M-03 |
| P5-05 | Third-party notices and About | An in-app list of bundled fonts, icons and libraries with their licenses; a link to the source and the privacy policy. | Every bundled asset and dependency appears with its license. | P3-02's license record |
| P5-06 | Privacy policy and Data safety answers | A static privacy policy page and the Data safety form answers ("no data collected"). | The page is reachable; the in-app link opens it; the answers are written for the maintainer to submit. | Where the page is hosted is the maintainer's choice |
| P5-07 | Firmware and model compatibility | State what is tested (firmware 0.1.9, one unit). Firmware 1.0.0 is reported to send no completion reply; decide whether `NoCompletion` on other firmware is shown as "finished, not confirmed". P12 Pro is untested. | The app shows the connected firmware; behavior on an unknown firmware is defined and tested against the simulator's no-completion fault. | Maintainer decision on what to claim as supported |
| P5-08 | Name, branding and store assets | The public name ([Q-04](../PLAN.md#open-decisions)) and independently made listing assets. | No Phomemo or Print Master assets or marks beyond the nominative use already in README.md. | Q-04 |
| P5-09 | Play Console steps (maintainer) | Registration, developer verification of the package, Play App Signing with the supplied key, the closed test with at least 12 testers for 14 days. Testers without a printer use the simulated printer. | A production access application is submitted. | Maintainer approval for the fee and for publishing; [I-06](investigations.md#i-06-store-requirements-re-check) |
| P5-10 | GitHub release and F-Droid | A tagged, signed release with its source; F-Droid metadata and submission. | The tag, the release and the metadata exist. PLAN.md's acceptance names only Play and the tag; this adds the other two decided channels. | P5-04, I-04 |
| P5-11 | User documentation | Supported hardware and firmware, power-supply guidance ([P2-03](phase-2.md#p2-03-power-supply-guidance-for-users)), loading ribbon, calibration. | Each claim cites a hardware note. | Phase 4 results |
| P5-12 | Pre-release hardware checklist | The manual checklist in [PLAN.md](../PLAN.md#testing-strategy): the test patterns and media checks on the release build. | Recorded in a hardware note for the release. | P5-04 |
| M-03 | Signing key (maintainer) | Generate the app signing key and back it up offline, before the first public release ([DECISIONS.md](../agent/DECISIONS.md)). | The maintainer confirms the key and its backup exist. Nothing about the key enters Git. | None; needed by P5-04 |

**Calendar constraint:** the closed test runs for 14 continuous days and cannot be shortened by adding agents.

## Phase 6: Feature Expansion

The R2 and later rows of the [feature matrix](../PRODUCT.md#feature-matrix): QR codes and barcodes, dates and serial numbering, print history, grouping and locking, image adjustments, CSV batch and variable fields, tables, FLOSS-only OCR and voice input, and additional printers.

Phase 6 is a backlog, not a decomposed plan. Each feature gets its own specification when the maintainer schedules it, and ships with tests and a feature-matrix update. ZXing core is already a dependency for the bring-up QR sample, so QR codes have a head start; nothing else here has code.
