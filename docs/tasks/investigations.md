# Investigations

Bounded checks that settle a question before work depends on the answer. Status lives only in [TASKS.md](../../TASKS.md). Hardware investigations are the `H` tasks in [phase-2.md](phase-2.md); this page holds the desk and code investigations (`I`), and ranks all of them.

None of these may be merged as product code. A spike's output is a written finding. Code it needs lives on a throwaway branch.

## Ranking by Decision Value

Ordered by how much later work an answer protects against how little it costs.

| Rank | Task | Cost | What a surprise would change | Essential |
|---|---|---|---|---|
| 1 | [H-06](phase-2.md#h-06-discovery-and-pairing-record) pairing without Print Master | No tape | Whether the product can work without the vendor app at all | Yes |
| 2 | [H-02](phase-2.md#h-02-printable-window-to-the-dot) printable window | 61 mm tape | Design height, profile defaults, every golden image | Yes |
| 3 | [H-10](phase-2.md#h-10-satin-ribbon-run) satin ribbon | 0.4 m ribbon, waits on a purchase | Whether the P12 serves the primary use case | Yes |
| 4 | [I-01](#i-01-rendering-golden-tests-on-the-jvm) golden tests on the JVM | One small spike | Test framework, whether `./gradlew check` covers rendering, how parallel agents validate | Yes, for Phase 3 |
| 5 | [H-03](phase-2.md#h-03-leader-cutter-distance-and-minimum-trailer) cutter distance | 39 mm tape | Preview, tape waste, ribbon and favor layout | Yes, for the preview |
| 6 | [H-07](phase-2.md#h-07-faults-and-flow-control) faults and flow control | Up to 1 m tape | Print-session error model, cancel, progress | Yes, for recovery |
| 7 | [I-03](#i-03-companion-device-pairing-for-a-classic-printer) companion-device pairing | One small spike | Permissions and the pairing flow | Yes, for Phase 3 |
| 8 | [I-02](#i-02-fonts-and-icons-for-a-1-bit-strip) fonts and icons | Desk work plus one print | Bundled assets, text quality | Yes, for Phase 3 |
| 9 | [H-08](phase-2.md#h-08-battery-power-and-supply-ratings) batteries | 0.12 m tape, needs batteries | Heavy-row warning, user guidance | Before release |
| 10 | [H-11](phase-2.md#h-11-one-metre-single-job) 1 m job | 1 m ribbon | Job chaining | Before Phase 4 |
| 11 | [I-04](#i-04-reproducible-release-build) reproducible build | One small spike | Whether one signature can serve F-Droid | Before Phase 5 |
| 12 | [I-06](#i-06-store-requirements-re-check) store requirements | Desk work | Target API, forms, verification steps | At Phase 5 start |
| 13 | [H-04](phase-2.md#h-04-density-levels-on-adhesive-tape) density on adhesive | 117 mm tape | Adhesive default density | Useful |
| 14 | [H-09](phase-2.md#h-09-ble-transport-optional) BLE | 100 mm tape | Only whether BLE ships | Optional |
| 15 | [I-05](#i-05-print-master-mirror-semantics-optional) mirror semantics | One capture | Only if a transfer medium needs mirroring | Optional |

## I-01: Rendering Golden Tests on the JVM

- **Question:** can a JVM unit test render text with a bundled font through the Android `Canvas` and get the same 1-bit raster the device produces?
- **Why it matters:** [PLAN.md](../PLAN.md#testing-strategy) calls for golden-image rendering tests and leaves the framework open. If the JVM result matches the device, golden tests run in `./gradlew check`, with no emulator, and several agents can validate in separate worktrees. If not, golden tests need an emulator, which is one shared resource.
- **Existing evidence:** `textRaster` in `app/.../bringup/SampleRasters.kt` renders with `android.graphics` and thresholds at mid-grey. It has no JVM test, because the Android unit-test classpath has no graphics implementation. The plan names Roborazzi on Robolectric and instrumented tests as candidates.
- **Competing approaches:** Robolectric with native graphics; instrumented tests on an emulator; or a comparison with a tolerance.
- **Smallest experiment:**
  1. On a throwaway branch, add Robolectric as a test dependency of `app`.
  2. Bundle one open-licensed TTF as a test resource and render one fixed string at two sizes with a copy of `textRaster` that loads that font.
  3. Hash the `MonoRaster.packedBytes()` on the JVM.
  4. Run the same code on the API 37 emulator and on the Pixel through a temporary debug button, and log the same hashes.
- **Inputs:** network access to download Robolectric; the emulator; the Pixel.
- **Record in:** a short note under `docs/design/` (proposed directory), with the versions used and the hashes.
- **Outcomes:**
  - *Hashes match on JVM, emulator and Pixel:* golden tests run on the JVM. [P3-06](phase-3.md#p3-06-renderer-from-document-to-monoraster) uses them.
  - *JVM differs from the device, but emulator and Pixel match:* golden tests are instrumented. `./gradlew check` does not cover rendering; add a separate documented command, and treat the emulator as a serialized resource in [execution.md](execution.md#shared-resources-and-conflicts).
  - *Emulator and Pixel differ:* exact golden images are not portable. Compare with a stated tolerance, or render text without anti-aliasing; decide in [P3-01](phase-3.md#p3-01-phase-3-design-specification).
  - *Inconclusive* (Robolectric does not run on this toolchain): record the error and fall back to instrumented tests.
- **Stop rule:** one font, one string, two sizes, three environments.
- **Blocks:** P3-01, and through it P3-06. **Meanwhile:** the `printer` stream (P3-03, P3-04) does not depend on it.
- **Gate:** [Q-01](../PLAN.md#open-decisions), because it adds a dependency on a branch.

## I-02: Fonts and Icons for a 1-Bit Strip

- **Question:** which open-licensed fonts and which icon set stay legible in a strip about 88 dots tall at 1 bit per pixel, and under what licenses?
- **Why it matters:** the first release bundles "a curated set" of fonts and icons ([PRODUCT.md](../PRODUCT.md#feature-matrix)). The bring-up app uses the platform's default face, which differs between devices and so cannot back golden images. A license must be recorded with its source and revision before anything is copied in.
- **Existing evidence:** 6 pt and 10 pt platform sans-serif printed "crisp and legible" on adhesive tape. No font has been chosen. The plan proposes OFL fonts and Material Symbols (Apache-2.0).
- **Smallest experiment:**
  1. List up to eight candidate families across the styles a gift ribbon wants (a sans, a serif, a script, a display face), each with its license, source URL and revision.
  2. Render one sample line of each at three heights in the bring-up preview, on a throwaway branch. No commit of font files.
  3. Print the shortlist as one strip on adhesive tape. This step needs the maintainer and the printer.
  4. Do the same for about ten icons from the candidate icon set at two sizes.
- **Record in:** the design note for P3-01, with the license table.
- **Outcomes:** *a shortlist the maintainer accepts:* P3-01 names the bundled set. *No script or display face survives 1-bit rendering:* the first release ships fewer styles; record which. *A candidate's license is unclear:* drop it.
- **Stop rule:** eight families, one printed strip.
- **Blocks:** P3-01, and through it P3-06 and the starter templates.
- **Gate:** Q-01, and the open-materials default in [Q-02](../PLAN.md#open-decisions).

## I-03: Companion-Device Pairing for a Classic Printer

- **Question:** does `CompanionDeviceManager` find and associate the P12 over Bluetooth Classic on the supported Android versions, and does a connection then work without scan or location permission?
- **Why it matters:** the plan proposes it for pairing. It would remove `ACCESS_FINE_LOCATION` on Android 11 and older and `BLUETOOTH_SCAN` on newer versions, which simplifies the permission flow and the Data safety form. The bring-up app scans directly instead.
- **Existing evidence:** Android's documentation says it scans Classic and BLE devices without the location permission but does not connect ([RESEARCH.md](../RESEARCH.md#android-and-google-play-requirements)). Nothing is tested. The printer's advertised names and device type come from [H-06](phase-2.md#h-06-discovery-and-pairing-record).
- **Smallest experiment:** on a throwaway branch, add an association request filtered on the name from H-06 to the bring-up screen. Run it on the Pixel, then connect with `SppTransport.connect`. Run the association dialog alone on API 26 and API 30 emulators, which cannot reach a printer.
- **Record in:** the design note for P3-01: the dialog shown, whether bonding happened, and the permissions actually needed on each API level.
- **Outcomes:** *works on the Pixel:* the product pairs this way; P3-01 fixes the manifest permissions. *Does not find a Classic device, or cannot connect afterwards:* keep the bring-up app's scan with its permissions. *Works only on newer versions:* use it there and fall back below; record the split.
- **Stop rule:** one device filter, three API levels.
- **Blocks:** P3-01, and through it [P3-08](phase-3.md#p3-08-printer-connection-and-print-flow).
- **Gate:** Q-01. **Depends on:** H-06.

## I-04: Reproducible Release Build

- **Question:** does a release build of this project come out byte-identical on two machines?
- **Why it matters:** the [signing decision](../agent/DECISIONS.md) expects F-Droid to publish under the developer's signature, which F-Droid allows only for reproducible builds. If builds are not reproducible, F-Droid signs with its own key and users cannot move between F-Droid and the other channels.
- **Smallest experiment:** once a release build type exists, build the unsigned APK twice from a clean checkout, on two machines or two clean directories, and compare.
- **Outcomes:** *identical:* keep the one-signature plan. *Different:* find the cause; if it cannot be removed, the maintainer decides whether F-Droid uses its own key, which revisits the signing decision's consequences.
- **Blocks:** the F-Droid part of Phase 5. **Gate:** Phase 5.

## I-05: Print Master Mirror Semantics (Optional)

- **Question:** what does Print Master's mirror setting do to the raster?
- **Why it matters:** only if [H-10](phase-2.md#h-10-satin-ribbon-run) shows mirrored text, or iron-on fabric comes into scope.
- **Smallest experiment:** capture one Print Master `TEST` print with mirror on, using the [capture procedure](../RESEARCH.md#steps), and compare the raster with the 2026-10-30 capture.
- **Outcomes:** the raster is flipped across the tape, along it, or not at all. Record it in RESEARCH. **Tape:** one label.

## I-06: Store Requirements Re-Check

- **Question:** what do Google Play, developer verification and F-Droid require on the day release work starts?
- **Why it matters:** the requirements in [RESEARCH.md](../RESEARCH.md#android-and-google-play-requirements) were read on 2026-10-22. The target API level rises yearly, and global developer-verification enforcement was announced for 2027.
- **Smallest experiment:** re-read the cited official pages and update that section with the new date.
- **Outcomes:** a changed target API, form or registration step becomes a Phase 5 task. **Gate:** Phase 5 start.
