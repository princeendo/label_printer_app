# Phase 2 Task Specifications

Specifications for the remaining Phase 2 work: maintainer actions (`M`), hardware runs (`H`), and engineering tasks (`P2`). Status lives only in [TASKS.md](../../TASKS.md). Dependencies and execution order are in [execution.md](execution.md).

Phase 2 is approved. The maintainer authorized printer interaction on 2026-10-30, limited to the command allowlist in `P12CommandAllowlist`. Nothing here sends a command outside it.

## Where Phase 2 Stands

The [Hardware Validation Plan](../RESEARCH.md#hardware-validation-plan) defines the steps and the success criteria. This table maps them to evidence and to the tasks below.

| Success criterion | Evidence so far | Closed by |
|---|---|---|
| An app this project wrote prints T1–T3 on adhesive tape | Printed over SPP on 2026-10-30 ([first prints](../hardware/2026-10-30-first-prints.md)) | Met |
| Length error ≤ 1 mm per 100 mm after calibration | 100 mm measured 100.5–100.8 mm uncorrected; 300 mm "very close to 300 mm" with factor 0.994 | Met |
| The printable window identified to the dot | Provisional reading from a photo, ±1 dot: about dots 5..95 | [H-02](#h-02-printable-window-to-the-dot), [P2-02](#p2-02-set-p12profile-defaults-from-the-measured-window) |
| The QR code scans | Both codes decoded with ZXing from a photo; not tried with a phone camera | [H-01](#h-01-unit-and-capture-record-gaps) |
| Five consecutive jobs without a power cycle or Print Master | The ledger said "eight consecutive jobs", but no hardware note records such a run | [H-05](#h-05-five-consecutive-jobs) |
| Satin ribbon text legible and acceptable at a density this project can set | Not run; no ribbon tape on hand | [M-01](#m-01-order-satin-ribbon-tape), [H-10](#h-10-satin-ribbon-run) |
| No authentication, cloud, or manufacturer software needed after power-on | Jobs printed after a power cycle with only this project's app. How the printer was first paired is not recorded | [H-06](#h-06-discovery-and-pairing-record) |

Validation steps that are not success criteria still feed later work:

| Validation step | Task | Feeds |
|---|---|---|
| 3: leader and trailer | [H-03](#h-03-leader-cutter-distance-and-minimum-trailer) | Preview, tape-waste figures, ribbon layout |
| 4: 1 m job | [H-11](#h-11-one-metre-single-job) | Whether job chaining is needed |
| 5: BLE | [H-09](#h-09-ble-transport-optional) | Only whether BLE ships at all |
| 7: density | [H-04](#h-04-density-levels-on-adhesive-tape), [H-10](#h-10-satin-ribbon-run) | Density setting and media presets |
| 8: faults | [H-07](#h-07-faults-and-flow-control), [H-08](#h-08-battery-power-and-supply-ratings) | Print-session errors, recovery, user guidance |

## Rules for Every Hardware Run

- **Who:** the maintainer runs the printer. An agent may prepare the run, read the exported log, and write the hardware note, but must not describe a result as observed unless the maintainer reported it or the log shows it.
- **App:** the bring-up app, installed with `./gradlew :app:installDebug`. Button names below are the labels in `BringUpViewModel.Sample` and `BringUpScreen`.
- **Supply:** the 15 W USB-C power bank from 2026-10-30, unless the run says otherwise. A weaker supply switches the printer off on heavy rows.
- **One printer, one phone:** hardware runs cannot overlap. Force-stop Print Master before a run so it does not hold the connection.
- **Log:** after each run, export the log (the **Export** button, or `adb shell run-as io.github.princeendo.labelprinter cat files/bringup-log.txt`). The app clears its log file when it starts, so export before closing the app.
- **Record:** write results to a new note `docs/hardware/YYYY-MM-DD-<topic>.md`, with the date, firmware, supply, tape, and app commit. Keep serial numbers beyond the `Q245` prefix, Bluetooth addresses, and raw HCI logs out of Git.
- **Then:** update the matching rows in [RESEARCH.md](../RESEARCH.md) and mark them **VERIFIED** with the date and firmware, in the same change.
- **Tape budget:** lengths below are computed from the pattern row counts in `TestPatterns` at 203 dpi. They do not include tape lost at each cut.

## Maintainer Actions

### M-01: Order Satin Ribbon Tape

- **Purpose:** unblocks [H-10](#h-10-satin-ribbon-run), [H-11](#h-11-one-metre-single-job) and the Phase 4 acceptance prints. Ribbon is the primary use case; no ribbon result exists.
- **Deliverable:** 12 mm satin ribbon cassettes "for P12/P12 PRO" on hand.
- **Quantity:** a cassette holds 2 m (manufacturer claim). H-10 needs about 0.4 m and H-11 about 1.0 m, so one cassette covers Phase 2 only. Phase 4 acceptance needs a 1 m ribbon and a 10-favor batch, plus test prints. Recommended: at least three cassettes.
- **Requires:** maintainer purchase authorization (see `docs/agent/PREFERENCES.md`).

### M-02: Six AAA Batteries

- **Purpose:** unblocks [H-08](#h-08-battery-power-and-supply-ratings). The unit has only been run from USB-C with no batteries fitted, and battery power is how many P12 units are used.
- **Deliverable:** six fresh AAA alkaline cells on hand. Optional, but without it the product ships with no battery data.

## Hardware Runs

### H-01: Unit and Capture Record Gaps

- **Question:** the observations that earlier notes list under "Still to Record" and that need no new print.
- **Why it matters:** the unit record and the Print Master baseline are incomplete, and the phone-camera QR check closes a success criterion.
- **Procedure:**
  1. Read the unit's color and power type (AAA only, or AAA plus USB-C) from the unit and its box.
  2. Read the rating printed on the first charger, the one that failed on 2026-10-30.
  3. Look at the three Print Master `TEST` labels from the capture: do Light, Standard and Heavy differ visibly? Measure each label's length.
  4. Recall or re-check whether Print Master asked for sign-in or a subscription before printing.
  5. Scan both QR codes on the 2026-10-30 text and QR print with the phone camera.
- **Record in:** [the capture notes](../hardware/2026-10-30-print-master-capture.md#still-to-record) and [first prints](../hardware/2026-10-30-first-prints.md#still-to-record), replacing the "Still to Record" items.
- **Outcomes:** each item is a fact or "not recoverable" (for example, the labels were discarded). An unrecoverable item is dropped, except the QR scan, which then repeats on the next text and QR print.
- **Tape:** none.
- **Ready:** yes.

### H-02: Printable Window to the Dot

- **Question:** which head dots print on 12 mm adhesive tape on this unit?
- **Why it matters:** it sets `P12Profile` defaults and the default design height. Third-party defaults (dots 4..91) may waste the high edge and clip at the low edge.
- **Existing evidence:** a photo reading, good to ±1 dot: about 4–5 dots at the low edge do not print, and dot 95 prints. Third parties report 4..91 on another unit; the manufacturer claims 9 mm.
- **Procedure:**
  1. Print **T1 width** at Standard. Keep the 2026-10-30 T1 print as a second sample if it still exists.
  2. On each wedge, measure the inked length along the tape with a steel ruler or calipers. Each wedge is 16 steps of 1 mm; step `d` adds one dot. Unprintable dots at that edge = 16 − inked length in mm.
  3. Cross-check against the twelve byte blocks: note which of blocks 0 and 11 print in full, in part, or not at all.
  4. Cross-check against the solid bar: its inked width in mm × 8 is the number of printing dots.
  5. Compare the two T1 prints. A difference means the tape wanders across the head between prints.
- **Record:** first and last printing dot per print, the three readings, and any disagreement.
- **Outcomes:**
  - *Readings agree:* the window is known. [P2-02](#p2-02-set-p12profile-defaults-from-the-measured-window) sets the defaults.
  - *Readings differ by one dot, or the two prints differ:* take the narrower window (largest first dot, smallest last dot) and record the spread. Calibration stays user-adjustable.
  - *Prints differ by more than two dots:* the window is not stable to the dot on this tape. Record that; the design must keep a margin inside the window (an input to [P3-01](phase-3.md#p3-01-phase-3-design-specification)).
- **Stop rule:** two T1 prints at most.
- **Tape:** 61 mm per T1.
- **Ready:** yes.

### H-03: Leader, Cutter Distance and Minimum Trailer

- **Question:** how far is the print head from the cutter, and does the firmware feed tape on its own before or after a job?
- **Why it matters:** the job has no feed command. The head-to-cutter distance is the blank leader on every label, and the trailer every job needs. The preview must show both ([PRODUCT.md](../PRODUCT.md#proposed-requirements)), and ribbon and favor layouts depend on them.
- **Existing evidence:** a 2 mm trailer left a bar inside the printer; 10 mm cleared it. Print Master used 3.1 mm of blank before the content and 15.1 mm after. Third parties report about 8 mm.
- **Procedure:**
  1. Cut the tape flush with the cutter lever.
  2. Print **T3 quality** at Standard. Its raster starts with the solid block at row 0 and ends with 80 blank rows (10 mm) after the last section.
  3. Do not pull the tape. Cut again with the lever.
  4. On the cut piece measure `L1`, from the leading cut edge to the first inked row, and `L2`, from the last inked row to the trailing cut edge.
- **Expected relation:** with head-to-cutter distance `D` and no automatic feed, `L1 = D` and `L2 = 10 mm − D`.
- **Outcomes:**
  - *`L1 + L2` is about 10 mm:* `D = L1`. The minimum trailer is `D` plus a margin; record both.
  - *`L1 + L2` differs from 10 mm by more than the reading error:* the firmware feeds on its own. Record `L1`, `L2` and the difference; repeat once to confirm.
  - *The last section is cut through:* `D` exceeds 10 mm. Repeat with **T2 100 mm** and read `D` from the ruler ticks.
- **Stop rule:** two prints.
- **Tape:** 39 mm per T3. This print can double as the Standard strip of [H-04](#h-04-density-levels-on-adhesive-tape).
- **Ready:** yes.

### H-04: Density Levels on Adhesive Tape

- **Question:** do Light, Standard and Heavy (`1F 11 02 01/02/04`) look different on direct-thermal adhesive tape, and how much slower is Heavy?
- **Why it matters:** density is the only heat control this project may send. If the levels do not differ on adhesive tape, the density setting matters only for ribbon.
- **Procedure:** print **T3 quality** at Light, then Standard, then Heavy. Compare the solid block, the 1-dot checkerboard and the hairlines side by side. Read each job's "finished after N ms" line from the log.
- **Outcomes:**
  - *Visible difference:* record which level gives the cleanest checkerboard and hairlines; it becomes the adhesive default.
  - *No visible difference:* Standard stays the adhesive default. The ribbon comparison in [H-10](#h-10-satin-ribbon-run) decides whether density is worth a user setting.
- **Tape:** 117 mm.
- **Ready:** yes.

### H-05: Five Consecutive Jobs

- **Question:** do five jobs in a row complete with no power cycle and no Print Master involvement?
- **Why it matters:** it is a success criterion, and no hardware note records it.
- **Procedure:** force-stop Print Master. Power-cycle the printer. Connect over SPP. Press **5× T3** at Standard.
- **Record:** five "finished" log lines with their times, and whether all five strips are complete.
- **Outcomes:** *all five complete:* criterion met. *A job fails:* record which, the log around it, and the printer's state; this is a "Failures That Change the Plan" case and goes to the maintainer before more work.
- **Tape:** 195 mm.
- **Ready:** yes.

### H-06: Discovery and Pairing Record

- **Question:** can the phone find, pair and connect the P12 with no help from Print Master, and what does the printer look like to Android?
- **Why it matters:** the product must pair on its own. The notes say only that the P12 was "bonded" on 2026-10-30, not how. The names, device type and pairing prompt decide the pairing flow ([I-03](investigations.md#i-03-companion-device-pairing-for-a-classic-printer)).
- **Procedure:**
  1. Force-stop Print Master. In Android's Bluetooth settings, forget the P12. Power-cycle the printer.
  2. In the bring-up app press **Scan 12 s**. Record each "Found … via …" line for the printer: name, source (Classic, BLE or both), type (classic, LE or dual).
  3. Select the printer and press **SDP lookup**. Record the UUIDs.
  4. Press **Connect** with SPP selected. Record whether Android shows a pairing dialog, what it asks (PIN, confirmation, nothing), and the connect time.
  5. Press **Each query** and export the log.
- **Outcomes:**
  - *Pairs and connects from this app or Android's own dialog:* criterion evidence is complete. Record the prompt.
  - *Needs a PIN:* record how the PIN was found. The product must show it.
  - *Cannot pair without Print Master:* stop. This is a "needs manufacturer software" failure; take it to the maintainer.
- **Recovery:** if pairing fails, pair from Android's Bluetooth settings, and as a last resort from Print Master, noting which worked.
- **Tape:** none.
- **Ready:** yes. Run it after H-02 to H-05, so a pairing problem does not block them.

### H-07: Faults and Flow Control

- **Question:** what does the printer send and do when a job is interrupted, and does it throttle a long job's bytes?
- **Why it matters:** "Recoverable printing" is a proposed requirement. The print session ([P3-04](phase-3.md#p3-04-print-session-with-typed-outcomes)) and recovery ([P5-01](later-phases.md#phase-5-release-hardening-and-publication)) need the real replies. Whether the printer throttles bytes decides whether a job can be cancelled by not sending the rest, and whether progress can be shown from bytes sent.
- **Existing evidence:** the cover reply is sent unsolicited (third party). A power failure drops the link with no completion reply (this project). No fault has been observed during a job.
- **Procedure:**
  1. *Flow control:* press **300 mm**. From the log, record the time between the first and last raster `TX` lines, and the time from the last `TX` to `1A 0F 0C`. Let this job finish.
  2. *Cover:* press **300 mm** again and open the cover about 10 s in. Record every `RX` line, whether printing stops, and whether `1A 0F 0C` arrives. Close the cover; record whether printing resumes. Press **Disconnect** rather than waiting for the timeout. Reconnect and print **T3 quality** to confirm recovery.
  3. *Link drop:* press **300 mm** and turn the phone's Bluetooth off about 10 s in. Record whether the printer finishes the job, stops, or hangs. Turn Bluetooth on, reconnect, and print **T3 quality**.
  4. *No cassette:* remove the cassette, close the cover, and press **Each query**. Record the tape and media replies. Do not print without a cassette.
- **Opportunistic, not gating:** when a cassette runs out during any print, record the replies and what printed. A low-battery print belongs to [H-08](#h-08-battery-power-and-supply-ratings).
- **Outcomes and their effect:**
  - *Raster `TX` lines span most of the print time:* the printer throttles. Cancel-by-stopping and byte-based progress are possible; record for P3-04.
  - *All raster bytes go out in about a second:* the printer buffers the job. Cancel can only be a disconnect, with the behavior recorded in step 3.
  - *New reply bytes appear* (for example a `1A 0F` value other than `0C`): add them to the Status Replies table as observed, undecoded. A decoder change is part of P3-04.
  - *The printer hangs or needs a power cycle:* record the recovery; the product must tell the user.
- **Stop rule:** one attempt per step. A step that leaves the printer unresponsive ends the run after a power cycle.
- **Tape:** up to about 1 m in the worst case (three 308 mm jobs), less if the interrupted jobs stop early.
- **Ready:** yes. Run it last in the adhesive session.

### H-08: Battery Power and Supply Ratings

- **Question:** does the printer print full-band rows on AAA batteries, and which USB-C supplies are enough?
- **Why it matters:** on one charger a row of 88 burned dots switched the printer off. If batteries behave the same, bold ribbon text fails for battery users, and the product needs a heavy-row warning or limit.
- **Procedure:** fit six fresh AAA cells and unplug USB-C. Press **Each query** and record the battery reply. Press **Bar ladder** at Standard; it stops at the first failed job. If the ladder completes, press **T1 width**. Record the battery reply again. Read the rating labels of the chargers on hand.
- **Outcomes:**
  - *Ladder and T1 complete:* batteries carry full-band rows at Standard. Record the battery percentage drop.
  - *The printer switches off at N dots:* record N. This becomes a planning input for a heavy-row check ([P5-01](later-phases.md#phase-5-release-hardening-and-publication)) and for [P2-03](#p2-03-power-supply-guidance-for-users).
- **Stop rule:** stop at the first switch-off.
- **Tape:** 56 mm for the ladder, 61 mm for T1.
- **Blocked by:** [M-02](#m-02-six-aaa-batteries). Not required to close Phase 2.

### H-09: BLE Transport (Optional)

- **Question:** does the P12 print over GATT service `FF00`, and with what MTU, chunk size and pacing?
- **Why it matters:** only if BLE is to ship. SPP works, Print Master uses it, and Phase 2 needs one transport. See [Q-03](../PLAN.md#open-decisions).
- **Procedure:** validation step 5: connect with BLE selected; record the MTU and write-type log lines; print **T1 width** and **T3 quality** with the default 128-byte chunks and 20 ms pauses; record any per-write notifications.
- **Outcomes:** *prints:* BLE is a working fallback; record the settings. *Fails:* record how; no further BLE work unless Q-03 asks for it.
- **Tape:** 100 mm.
- **Blocked by:** Q-03, only if the maintainer keeps BLE in scope. Not required to close Phase 2.

### H-10: Satin Ribbon Run

- **Question:** is text on satin ribbon legible and acceptable for gift use at a density this project can set?
- **Why it matters:** it is the last open feasibility question and a Phase 2 success criterion. It also shows whether ribbon needs mirroring, a different printable window, or a command this project has not seen.
- **Existing evidence:** none from this project. Ribbon cassettes are thermal-transfer with a carbon ribbon; no source shows a ribbon-specific command.
- **Procedure, in this order, because ribbon is scarce:**
  1. Load the ribbon cassette. Press **Each query**; record the tape and media replies and compare them with adhesive tape.
  2. *Recommended:* capture a Print Master `TEST` print on ribbon at its default settings, using the [capture procedure](../RESEARCH.md#steps). Select the ribbon media in Print Master if it offers one. Compare the bytes with the [adhesive capture](../hardware/2026-10-30-print-master-capture.md#print-jobs).
  3. Print **T1 width** at Standard. Read the window as in [H-02](#h-02-printable-window-to-the-dot).
  4. Print **T3 quality** at Light, Standard and Heavy.
  5. Print **Gift message** ([P2-01](#p2-01-gift-message-sample-in-the-bring-up-app)) at the best of the three.
  6. Remove the carbon as the manufacturer describes. Judge legibility and edge sharpness. Rub the print firmly with a dry finger and record any smear or transfer. Check whether the text reads correctly or mirrored.
  7. The maintainer states whether the result is acceptable for gift use, and at which density.
- **Outcomes:**
  - *Acceptable at some density:* criterion met. That density becomes the satin preset default ([P4-03](later-phases.md#phase-4-ribbon-workflows)).
  - *Too light at Heavy:* step 2 becomes required. If Print Master sends a different density value or another command for ribbon, record it and ask the maintainer before adding it to the allowlist. If it sends the same bytes and prints better, the cause is elsewhere; stop and take it to the maintainer.
  - *Unusable at every setting:* the "Ribbon output unusable" case in [Failures That Change the Plan](../RESEARCH.md#failures-that-change-the-plan).
  - *The window on ribbon differs from adhesive tape:* record both. Media presets then carry their own window, and the design height depends on the media.
  - *Text is mirrored:* mirror becomes an R1 requirement for the satin preset.
- **Never:** do not send ESC 7 or any command not in the allowlist to raise heat.
- **Tape:** about 0.4 m of ribbon.
- **Blocked by:** [M-01](#m-01-order-satin-ribbon-tape) and P2-01.

### H-11: One-Metre Single Job

- **Question:** does a 1 m job print in full as one job?
- **Why it matters:** ribbons of 1–2 m are the real use. A failure means job chaining ([P4-05](later-phases.md#phase-4-ribbon-workflows)).
- **Existing evidence:** a 308 mm job printed in full over SPP with no pacing.
- **Procedure:** on ribbon, press **1 m** at the density chosen in H-10. Record the completion time, and check the 1000 mm end mark and the strip for gaps or streaks.
- **Outcomes:** *complete:* no chaining up to 1 m. A 2 m job stays untested, because it would use a whole cassette. *Truncated or hung:* chaining is needed; the cap is the longest verified length (308 mm) until measured more closely.
- **Tape:** 1.0 m of ribbon.
- **Blocked by:** M-01, and H-10 with an acceptable result.

## Engineering Tasks

### P2-01: Gift-Message Sample in the Bring-Up App

- **Purpose:** validation step 6 calls for "a sample gift message" on ribbon. The app's only text sample is 6 pt and 10 pt, far smaller than ribbon lettering.
- **Scope:** one new sample button that prints a short message in large type. No mirror toggle, no text entry.
- **Files:**
  - `app/src/main/kotlin/io/github/princeendo/labelprinter/bringup/SampleRasters.kt`: add `giftMessageSample(profile: P12Profile): MonoRaster` (proposed name), built from the existing `textRaster`, `stackAlongTape` and `TestPatterns.withTrailer`, the way `textAndQrSample` is.
  - `app/src/main/kotlin/io/github/princeendo/labelprinter/bringup/BringUpViewModel.kt`: add `GIFT_MESSAGE("Gift message")` to `Sample` and its branch in `print`.
- **Guidance:** one line of about 20 pt and one of about 10 pt, so the print shows both bold and fine strokes. Keep the whole job under 120 mm to save ribbon. `BringUpScreen` lists `Sample.entries`, so the button appears without a screen change.
- **Acceptance:**
  - `./gradlew check` passes.
  - On the emulator or phone, connected to **Simulated P12**, pressing **Gift message** logs `last matches sent raster: true, protocol errors: 0`, and the log's job line shows a length under 120 mm.
- **Limits:** `textRaster` uses `android.graphics`, so it has no JVM unit test; the simulator run is the check. Say so if it was not run.
- **Depends on:** nothing. **Ready:** yes.

### P2-02: Set P12Profile Defaults From the Measured Window

- **Purpose:** Phase 2 acceptance requires profile defaults from this project's measurements. The current defaults come from a third party's unit.
- **Files:**
  - `printer/src/main/kotlin/io/github/princeendo/labelprinter/printer/P12Profile.kt`: `DEFAULT_PRINTABLE_OFFSET_DOTS`, `DEFAULT_PRINTABLE_WIDTH_DOTS`, and the class comment.
  - `printer/src/test/kotlin/io/github/princeendo/labelprinter/printer/P12ProfileTest.kt`: the test named "defaults match the third-party measurement".
  - `printer/src/test/kotlin/io/github/princeendo/labelprinter/printer/TestPatternsTest.kt`: assertions that hard-code dots 4 and 91.
  - `app/src/test/kotlin/io/github/princeendo/labelprinter/bringup/SampleRastersTest.kt`: the `<= 88` bound in the QR test.
  - `BringUpViewModel.LADDER_DOTS` ends at 88; keep it within the new width.
  - [RESEARCH.md](../RESEARCH.md#raster-and-geometry) "Printable dots" row and [PRODUCT.md](../PRODUCT.md#physical-constraints): mark the window **VERIFIED** with the date and firmware.
- **Acceptance:** the defaults equal the H-02 window; tests assert the measured first and last dot; `./gradlew check` passes; no document still calls the window unverified.
- **Replanning:** if H-02 finds the window unstable, set the narrower window and record the spread in the class comment.
- **Depends on:** H-02, for the numbers.

### P2-03: Power-Supply Guidance for Users

- **Purpose:** a weak USB-C supply switches the printer off mid-job, which a user would read as an app fault.
- **Scope:** a short "Hardware notes" section in `README.md` (proposed) stating only verified facts: a 15 W USB-C power bank printed full-band rows; one charger of rating to be read in H-01 did not; the symptom is a dashed fragment and a printer that has switched off.
- **Acceptance:** every statement cites a hardware note; nothing claims a minimum rating that was not measured. `git diff --check` and `agent-profile check .` pass.
- **Revision:** update after H-01 (charger rating) and H-08 (batteries, other supplies).
- **Depends on:** nothing for the first version. **Ready:** yes.

### P2-04: Phase 2 Closure

- **Purpose:** Phase 3 implementation needs a recorded, evidence-backed statement that Phase 2 met its acceptance criteria, and the maintainer's approval.
- **Scope:**
  1. Fill the "Where Phase 2 Stands" table above with the final evidence for each criterion, each linked to a hardware note.
  2. Check that every measured fact in [RESEARCH.md](../RESEARCH.md) is marked **VERIFIED** with the date and firmware, and that [PRODUCT.md](../PRODUCT.md#physical-constraints) agrees.
  3. List the validation steps that remain open (for example H-08, H-09) and why they do not block.
  4. Ask the maintainer to approve Phase 2 as complete. Record the approval date in [TASKS.md](../../TASKS.md); prune its Done list as that file describes.
- **Acceptance:** every success criterion has a linked hardware note or is listed as failed with the plan change it triggers; the maintainer's decision is recorded. Agent analysis is not that decision.
- **Depends on:** H-02, H-05, H-06, H-10, P2-02. H-01, H-03, H-04, H-07 and H-11 should be done or explicitly deferred with a reason.
