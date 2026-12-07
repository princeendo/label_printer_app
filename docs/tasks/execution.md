# Dependency Graph and Execution Waves

How the tasks in [TASKS.md](../../TASKS.md) depend on each other, and how to run them in parallel without collisions. Status lives only in TASKS.md. This page was last checked for cycles and unresolved IDs on 2026-12-07.

## Dependency Table

This table is the authoritative dependency list; where a specification's wording differs, this table wins and the specification should be corrected.

- **Hard:** the task cannot start, or cannot be accepted, without these.
- **Prefer after:** the order that avoids rework or merge conflicts, but not a blocker.

| ID | Hard dependencies | Prefer after | Why |
|---|---|---|---|
| Q-01 | | | |
| Q-02 | | | |
| Q-03 | | | |
| Q-04 | | | |
| Q-05 | | | |
| Q-06 | | | |
| M-01 | | | |
| M-02 | | | |
| M-03 | | Q-04 | A key is independent of the name; the first Play upload is not |
| H-01 | | | |
| H-02 | | | |
| H-03 | | | |
| H-04 | | H-03 | H-03's strip is H-04's Standard strip |
| H-05 | | | |
| H-06 | | H-02, H-03, H-04, H-05 | Forgetting the bond could block later prints if pairing fails |
| H-07 | | H-02, H-03, H-04, H-05, H-06 | A fault test may leave the printer needing recovery |
| H-08 | M-02 | H-07 | Needs batteries |
| H-09 | Q-03 | | Only run if BLE stays in scope |
| H-10 | M-01, P2-01 | H-02, H-03, H-04 | Needs ribbon and the gift-message sample; adhesive readings give the comparison |
| H-11 | M-01, H-10 | | Only worth 1 m of ribbon if H-10 is acceptable |
| P2-01 | | | |
| P2-02 | H-02 | | Needs the measured window |
| P2-03 | | H-01, H-08 | First version needs nothing; revised with ratings and battery data |
| P2-04 | H-02, H-05, H-06, H-10, P2-02 | H-01, H-03, H-04, H-07, H-11 | The success criteria |
| I-01 | Q-01 | | Adds a dependency on a branch; Phase 3 preparation |
| I-02 | Q-01, Q-02 | | The open-materials default is part of Q-02 |
| I-03 | Q-01, H-06 | | Needs the printer's names and device type |
| I-04 | P5-04 | | Needs a release build type |
| I-05 | | H-10 | Optional; only if mirroring matters |
| I-06 | P4-06 | | Run when release work starts |
| P3-01 | Q-01, Q-02, I-01, I-02, I-03 | Q-03, Q-06, H-02, H-03 | The spikes and decisions are its inputs |
| P3-02 | P3-01 | P2-01, P3-04 | Dependency list and package names; moves files others edit |
| P3-03 | Q-01 | | Phase gate only |
| P3-04 | P3-03 | H-07, P2-01 | Tests need the faults; edits `BringUpViewModel.kt` after P2-01 |
| P3-05 | P3-01, P3-02 | | Schema and serialization dependency |
| P3-06 | P3-05, P2-02 | | Types to render; golden images need the final default height |
| P3-07 | P3-06, H-03 | | Raster to show; leader and trailer figures |
| P3-08 | P3-02, P3-04 | | Moved transports; `JobOutcome` |
| P3-09 | P3-01, P3-02 | | Screen list; build baseline |
| P3-10 | P3-07, P3-08, P3-09 | | Integrates preview, print flow and shell |
| P3-11 | P3-10 | | Prints from the product path |
| P3-12 | P3-05 | | Stores documents |
| P3-13 | P3-12 | | Exports stored documents |
| P3-14 | P3-06, P3-09, P3-13 | | Thumbnails, route, export actions |
| P3-15 | P3-06, P3-07, P3-09, P3-12 | P3-11 | Renders, previews, routes and saves; start after the path is proven on hardware |
| P3-16 | P3-15 | | Adds tools to the editor |
| P3-17 | P3-15 | | Adds tools to the editor |
| P3-18 | P3-08, P3-09 | | Status and printing through the print flow |
| P3-19 | P3-11, P3-14, P3-16, P3-17, P3-18 | | Whole-phase acceptance |
| P4-01 | P3-19, P2-04, H-03 | | Phase gate; leader and trailer |
| P4-02 | P4-01 | | Uses the layout |
| P4-03 | P3-19, P2-04 | | Phase gate; ribbon results arrive through P2-04 |
| P4-04 | P4-02 | | Copies use the ribbon controls |
| P4-05 | P4-01, H-11 | | Only if H-11 finds a cap |
| P4-06 | P4-02, P4-03, P4-04, M-01 | P4-05 | Acceptance prints on ribbon |
| P5-01 | P4-06, H-07 | H-08 | Phase gate; real fault behavior |
| P5-02 | P4-06 | | Phase gate |
| P5-03 | P4-06 | | Phase gate; screens complete |
| P5-04 | P4-06, M-03 | | Phase gate; the signing key |
| P5-05 | P4-06 | | Phase gate |
| P5-06 | P4-06 | | Phase gate |
| P5-07 | P4-06 | | Phase gate |
| P5-08 | P4-06, Q-04 | | Phase gate; the name |
| P5-11 | P4-06, P2-03 | | Phase gate; builds on the guidance |
| P5-12 | P5-01, P5-02, P5-04 | | Checklist on the release build |
| P5-09 | P5-03, P5-05, P5-06, P5-07, P5-08, P5-11, P5-12, I-06 | | Everything a tester sees is in place |
| P5-10 | P5-04, P5-12, I-04 | | Signed build, checked, reproducibility known |

The graph has no cycles. A topological sort of the hard dependencies in this table succeeded on 2026-12-07, and every ID in it has a line in TASKS.md.

## Main Chains

```mermaid
flowchart LR
  M01[M-01 ribbon tape] --> H10[H-10 ribbon run] --> P204[P2-04 Phase 2 closure]
  H02[H-02 window] --> P202[P2-02 profile defaults] --> P204
  H06[H-06 pairing] --> P204
  H06 --> I03[I-03 pairing spike]
  Q[Q-01, Q-02] --> I01[I-01 golden tests] --> P301[P3-01 design]
  Q --> I02[I-02 fonts] --> P301
  I03 --> P301
  Q --> P303[P3-03 sim faults] --> P304[P3-04 print session]
  P301 --> P302[P3-02 baseline] --> P305[P3-05 document] --> P306[P3-06 renderer] --> P307[P3-07 preview]
  P202 --> P306
  P302 --> P308[P3-08 print flow]
  P304 --> P308
  P307 --> P310[P3-10 quick print] --> P311[P3-11 3A on hardware]
  P308 --> P310
  P307 --> P315[P3-15 editor] --> P319[P3-19 Phase 3 acceptance]
  P311 --> P319
  P319 --> P4[Phase 4] --> P406[P4-06 ribbon acceptance] --> P5[Phase 5] --> P509[P5-09 closed test and Play]
  P204 --> P4
```

Three chains constrain completion. No durations are claimed; the repository has no estimates to support them.

1. **Ribbon evidence:** M-01 → H-10 → P2-04 → P4-03 → P4-06. It starts with a purchase and is the only route to the primary use case. Nothing an agent does shortens it.
2. **Product build:** Q-01 and Q-02 → I-01, I-02, I-03 → P3-01 → P3-02 → P3-05 → P3-06 → P3-07 → P3-15 → P3-16 or P3-17 → P3-19 → P4-01 → P4-02 → P4-04 → P4-06. This is the longest sequence of agent work. Parallel streams shorten the work beside it, not the chain itself.
3. **Publication:** P4-06 → P5-04 → P5-12 → P5-09. The closed test in P5-09 runs 14 continuous days, and the account steps are the maintainer's.

Chains 1 and 2 are independent until P4-01, so the ribbon purchase and Phase 3 can proceed side by side if Q-01 allows it. If Q-01 is answered "wait", chain 2 starts only after chain 1 reaches P2-04.

## Shared Resources and Conflicts

| Resource | Constraint | Handling |
|---|---|---|
| The printer, the Pixel, the maintainer | One of each. An agent cannot run a hardware task. | `H` tasks, P3-11, P3-19 step 3, P4-06 and P5-12 run one at a time, in sessions. Agents prepare and record. |
| Tape | Adhesive: the cassette holds 4 m by the manufacturer's claim, and the recorded jobs add up to roughly 1 m, so about 3 m should remain; nobody has measured it. Ribbon: 2 m per cassette. | Each run sheet states its tape use. Order ribbon per [M-01](phase-2.md#m-01-order-satin-ribbon-tape). |
| The emulator | One instance; installs and UI tests from two agents collide. | Serialize emulator use. [I-01](investigations.md#i-01-rendering-golden-tests-on-the-jvm) decides whether rendering tests need it at all. |
| `gradle/libs.versions.toml`, `app/build.gradle.kts`, `settings.gradle.kts` | Any dependency change touches them. | Owned by P3-02, then by one named integrator. Other tasks request changes; they do not edit. |
| `AndroidManifest.xml`, `strings.xml`, `MainActivity.kt`, navigation | Every screen adds to them. | Owned by P3-09. Screen tasks send their additions through that owner, or add them in the order of the integration list. |
| `BringUpViewModel.kt` | Edited by P2-01, P3-02 and P3-04. | Order: P2-01, then P3-04, then P3-02. |
| `P12Profile.kt` and tests that hard-code dots 4 and 91 | Edited by P2-02. | No other task changes profile defaults. Golden images wait for P2-02. |
| TASKS.md | Every task updates it in its own change. | One line per task. A task edits only its own line; the integrator resolves the rest. |
| `local.properties` | Untracked and machine-local; a new worktree has none. | Copy it into each worktree before building. |
| Gradle dependency cache | Empty on 2026-12-07, so `./gradlew check --offline` failed while resolving the Android Gradle plugin. | The first build after this needs network access. Later builds in any worktree share `~/.gradle`. |

Isolation in branches or worktrees prevents file collisions. It does not prevent two tasks from disagreeing about a contract. The contracts in [phase-3.md](phase-3.md#shared-contracts) each have one owner for that reason.

## Branch and Integration Protocol (Proposed)

The repository's history is direct commits to `main`, and no branch rule is documented. Parallel work needs one; this is the proposal behind [Q-05](../PLAN.md#open-decisions). Until the maintainer confirms it, agents do not commit or push.

1. One branch per task, named `task/<ID>-<short-name>`, in its own worktree when tasks run at the same time.
2. A task's change includes its code, tests, documentation, and its own TASKS.md line.
3. Before handing over: `./gradlew check`, `git diff --check`, and `agent-profile check .`. Documentation-only tasks skip the Gradle check, as [AGENTS.md](../../AGENTS.md) says.
4. One integrator per wave merges in the order the wave states, runs `./gradlew check` on the result after each merge, and reports any failure to the task's owner instead of patching it.
5. A task that finds it needs a file another task owns stops and asks, rather than editing it.

## Waves

A wave starts when its entry conditions hold. Waves 0 and 1 can start now. The ribbon session floats: it runs whenever M-01 arrives.

### Wave 0: Decisions and Purchases

- **Tasks:** Q-01 to Q-06, M-01, M-02. Owner: the maintainer.
- **Entry:** none.
- **Exit:** each question has a recorded answer in [PLAN.md](../PLAN.md#open-decisions) or DECISIONS.md; orders are placed.
- **Unlocks:** Wave 2 (Q-01, Q-02), the ribbon session (M-01), H-08 (M-02).

### Wave 1: Phase 2 on Adhesive Tape

- **Entry:** none; Phase 2 is approved.

| Stream | Tasks, in order | Owns |
|---|---|---|
| Hardware session (maintainer) | H-01, H-02, H-03, H-04, H-05, H-06, H-07 | The printer and phone; new notes under `docs/hardware/`; RESEARCH.md rows for what was measured |
| Agent A | P2-01, then P2-02 once H-02 reports | `bringup/SampleRasters.kt`, `bringup/BringUpViewModel.kt`; then `P12Profile.kt` and the tests P2-02 lists |
| Agent B | P2-03 | The new README.md section |

- **Contracts:** none shared. P2-02 and the hardware session both touch the "Printable dots" row of RESEARCH.md; the session records the reading, and P2-02 marks the row verified with the new defaults.
- **Integration:** P2-01, P2-03, then P2-02. The app with P2-01 must be installed on the phone before the ribbon session, not before this one.
- **Optional, same session rules:** H-08 once M-02 is on hand, and H-09 only if Q-03 keeps BLE.
- **Exit:** hardware notes exist for H-01 to H-07; `./gradlew check` passes with P2-01 and P2-02 merged.
- **Unlocks:** I-03 (H-06), P3-06 (P2-02), P3-07 (H-03), P5-01 (H-07).

### Ribbon Session

- **Entry:** M-01 delivered; P2-01 installed on the phone.
- **Tasks:** H-10, then H-11 if H-10 is acceptable, then P2-04 once H-02, H-05, H-06 and P2-02 are also done. Hardware by the maintainer; P2-04 by one agent, ending in the maintainer's decision.
- **Optional:** I-05, one extra Print Master capture, only if H-10 shows mirrored text.
- **Exit:** the maintainer has approved or rejected Phase 2 as complete.
- **Unlocks:** Phase 4 (with P3-19). A failed H-10 stops the plan for revision, as [RESEARCH.md](../RESEARCH.md#failures-that-change-the-plan) says.

### Wave 2: Phase 3 Preparation

- **Entry:** Q-01 and Q-02 answered so that Phase 3 preparation may start. I-03 also needs H-06.

| Stream | Tasks | Owns |
|---|---|---|
| Printer | P3-03, then P3-04 | `printer/…/SimulatedP12.kt`, `printer/…/Transport.kt`, their tests; `bringup/LoggedTransport.kt` and `runPlan` in `BringUpViewModel.kt` |
| Spikes | I-01, I-02, I-03, each on a throwaway branch | Nothing on `main`; findings go to the design note |
| Design | P3-01 | `docs/design/phase-3.md` (proposed) |

- **Contracts first:** P3-04 publishes `JobOutcome` and the `Transport.incoming` rule. The design stream records them as given.
- **Integration:** P3-03, then P3-04 after P2-01. The spikes are not merged. P3-01 is finished only after the three spike findings and the maintainer's review.
- **Exit:** P3-01 reviewed by the maintainer; P3-04 merged with `./gradlew check` passing.
- **Minimum:** two agents (printer; spikes and design). **With more:** one agent per spike.

### Wave 3: Baseline

- **Entry:** P3-01 accepted; P3-04 merged.
- **Tasks:** P3-02, alone. It moves files and changes the build that every later branch starts from.
- **Exit:** merged; `./gradlew check` passes; the bring-up app still prints every sample to the simulator. Every later branch starts from this commit.

### Wave 4: Core

- **Entry:** P3-02 merged.

| Stream | Tasks | Owns |
|---|---|---|
| Document | P3-05, then P3-12, then P3-13 | `document`, `library` packages and their tests |
| Print flow | P3-08 | `print` package and its tests |
| Shell | P3-09 | `MainActivity.kt`, the manifest, `strings.xml`, navigation |
| Rendering | P3-06 once P3-05 and P2-02 are merged, then P3-07 once H-03 is recorded | `render` package, the preview composable, golden images |

- **Contracts first:** the document types from P3-05 land before P3-06 and P3-12 start. `render(document, profile)` lands before P3-07.
- **Integration:** P3-05, P3-09, P3-08, P3-06, P3-12, P3-07, P3-13.
- **Exit:** each package's tests pass in `./gradlew check`, or under the separate command I-01 defines for golden tests.
- **Minimum:** two agents. **With more:** four, one per stream.

### Wave 5: First End-to-End Print, and the Side Screens

- **Entry:** P3-07, P3-08 and P3-09 merged.

| Stream | Tasks | Owns |
|---|---|---|
| Quick print | P3-10, then P3-11 with the maintainer | The quick-print screen |
| Printer screen | P3-18 | The printer screen and stored profile |
| Library screen | P3-14, once P3-13 is merged | The library screen and templates |

- **Integration:** P3-10 first, so the hardware check in P3-11 can run while the other screens are built. Each screen's route is added through the shell owner.
- **Exit:** P3-11 recorded in a hardware note. A failed P3-11 stops Wave 6 until the cause is found.

### Wave 6: Editor

- **Entry:** P3-12 merged; P3-11 passed.
- **Tasks:** P3-15 alone, then P3-16 and P3-17 side by side.
- **Contracts first:** P3-15 defines how an element type adds its tools. P3-16 and P3-17 each add files of their own and one registration line.
- **Exit:** editor UI tests and golden tests pass.

### Wave 7: Phase 3 Acceptance

- **Tasks:** P3-19, one agent and the maintainer.
- **Exit:** the maintainer's decision on Phase 3.

### Wave 8: Phase 4

- **Entry:** P3-19 and P2-04 both accepted, and the maintainer's approval of Phase 4.
- **Tasks:** P4-01 and P4-03 side by side; then P4-02; then P4-04, and P4-05 if H-11 opened it; then P4-06 with the maintainer.
- **Ownership:** P4-01 owns a new pure-Kotlin layout file; P4-03 owns the presets; P4-02 and P4-04 both change the quick-print and editor screens, so they run in order.

### Wave 9: Phase 5

- **Entry:** P4-06 accepted, and the maintainer's approval of Phase 5.
- **Tasks:** I-06 first. P5-01 to P5-08 and P5-11 side by side, each in its own files except P5-04, which owns the build files. Then P5-12, I-04, and last P5-09 and P5-10.
- **Maintainer-only:** M-03, P5-09, and every publishing step.
