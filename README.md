# label_printer_app

A free, open-source Android app for designing and printing gift-wrapping ribbons and adhesive labels, starting with the Phomemo P12. `label_printer_app` is a working name; public branding is undecided.

## Status

Current status and open tasks are in [TASKS.md](TASKS.md). This section describes what exists.

- The `printer` module encodes P12 print jobs, decodes status replies, refuses undocumented commands, and includes a simulated printer and calibration patterns, all unit-tested without hardware.
- The `app` module is a single debug screen for hardware bring-up: it discovers devices, connects over Bluetooth Classic (SPP) or BLE, sends status queries, prints calibration patterns and text and QR samples, and logs every byte.
- On 2026-10-30 that app printed its calibration patterns on a P12 (firmware 0.1.9) over SPP on adhesive tape. The results are in [docs/hardware/](docs/hardware/). Satin ribbon and BLE have not been run.
- There is no editor or end-user app yet.

## Scope

- **Primary:** personalized gift-wrapping ribbon, including repeating messages, bows and event favors.
- **Also in scope:** general adhesive labels.
- **Long term:** functional coverage comparable to Phomemo's Print Master app, with an independent design and assets.
- **Proposed:** offline-first, no account, no ads, no subscription.
- **Hardware:** other printers come after P12 support is validated.

## Documentation

- [TASKS.md](TASKS.md): current status and open tasks.
- [docs/PRODUCT.md](docs/PRODUCT.md): requirements, workflows, and the feature matrix.
- [docs/RESEARCH.md](docs/RESEARCH.md): protocol findings with evidence labels, an audit of existing projects, Play requirements, and the hardware validation plan.
- [docs/PLAN.md](docs/PLAN.md): phased plan, acceptance criteria, open decisions, and the Phase 1 brief.
- [docs/tasks/](docs/tasks/): task specifications, investigations, the dependency table, and execution waves.
- [docs/hardware/](docs/hardware/): dated results from this project's own printer.
- [docs/agent/DECISIONS.md](docs/agent/DECISIONS.md): confirmed project decisions.
- [AGENTS.md](AGENTS.md): instructions for coding agents.

## Next Step

See [TASKS.md](TASKS.md).

## Build and Test

The build uses the Gradle wrapper and Android Studio's bundled JDK. On macOS:

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
./gradlew check
```

`check` runs the unit tests, ktlint, and Android lint. Run `./gradlew ktlintFormat` to fix formatting. The Android SDK location comes from `local.properties` (`sdk.dir=$HOME/Library/Android/sdk`), which is machine-local and not committed.

To install the bring-up app on a connected phone or emulator:

```bash
./gradlew :app:installDebug
```

The app writes its session log to app-private storage. On a debug build, read it with:

```bash
adb shell run-as io.github.princeendo.labelprinter cat files/bringup-log.txt
```

The log masks serial numbers after their first four characters and never records Bluetooth addresses.

## Acknowledgements

The protocol research relies on public work by [soburi/phomemo_p12](https://github.com/soburi/phomemo_p12), [essendyx/tapesmith](https://github.com/essendyx/tapesmith), [transcriptionstream/phomymo](https://github.com/transcriptionstream/phomymo), and [sengine-cloud/labelfab](https://github.com/sengine-cloud/labelfab). No code from these projects is included.

Phomemo and Print Master are trademarks of their respective owners. This project is not affiliated with them.

## License

[GPL-3.0-only](LICENSE) (SPDX: `GPL-3.0-only`).
