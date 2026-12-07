# Product

`label_printer_app` (working name) is a free, open-source Android app for designing and printing gift-wrapping ribbons and adhesive labels. Its application ID is `io.github.princeendo.labelprinter`; the public name is undecided.

Confirmed decisions are recorded in [DECISIONS.md](agent/DECISIONS.md). Everything else on this page is a **proposed** requirement until the maintainer accepts it.

## Users and Use Cases

- **Primary:** personal gift wrapping. A name, message or motif printed on satin ribbon tape, sometimes repeated along the ribbon.
- **In scope:**
  - personalized bows;
  - event favors (the same message on many short pieces);
  - repeating ribbon messages;
  - general adhesive labels for home and organizing.
- **Not targeted for the first release:** business and inventory labeling at scale (barcodes, spreadsheets). These come later.

## Proposed Requirements

These are proposed, not yet accepted:

- **Offline-first.** No account, no network permission in the first release, no analytics or ads, no subscription.
- **Local saved designs.** Designs are stored on the device, with a portable file format for export, import and full backup.
- **Two entry points:**
  - **Quick print:** type text, pick a preset, print.
  - **Editor:** a richer visual editor for composing a design.
- **Faithful preview.** What you see is the actual 1-bit raster at 203 dpi, including printable width, leader/trailer waste, and the total length.
- **Simulated printer.** Developers and testers without hardware can use a simulated printer that renders the exact bytes that would be sent.
- **Recoverable printing.** Clear status and recovery when the printer disconnects, the cover opens, or the tape runs out.
- **Independent materials.** Original UI, bundled fonts under OFL or a similar license, and icons under a GPLv3-compatible license. No Print Master assets or branding.
- **Android support.** `minSdk` 26 (proposed) and `targetSdk` 36, as Play requires for new apps.

## Core Workflows

1. **Quick ribbon:**
   1. Type a message.
   2. Choose "satin ribbon" and a length, or a repeat count.
   3. Preview.
   4. Print.
2. **Designed ribbon:**
   1. Compose a motif from text, icons and shapes.
   2. Set the repeat spacing and end margins, so the bow tails stay blank.
   3. Preview the full length.
   4. Save and print.
3. **Event favors:** one short design printed N times, with optional cut marks or spacing between copies.
4. **Adhesive label:** design a fixed-length label (e.g. 40 mm), save it, and reprint it later.
5. **Library:** browse saved designs and starter templates; duplicate, export, import, and back up everything.
6. **Printer setup:**
   1. Pair a printer.
   2. View its status (battery, cover).
   3. Calibrate the printable offset and length factor.
   4. Set density per media type.

## Physical Constraints

From [RESEARCH.md](RESEARCH.md). "Verified" means measured by this project on 2026-10-30 (firmware 0.1.9, adhesive tape); see [hardware/](hardware/). Everything else is a third-party or manufacturer figure.

- **Printable area:** the tape is 12 mm wide but the printable band is narrower. A third party measured 88 dots (about 11 mm) at 203 dpi on another unit; the manufacturer says 9 mm; a provisional reading on this project's unit suggests about 91 dots. Task H-02 settles it. Designs are therefore one strip, about 88 px tall, of arbitrary length.
- **Blank tape:** the job has no feed command (verified), so every label starts with a blank leader as long as the head-to-cutter distance, and needs a blank trailer at least that long. A 10 mm trailer cleared the cutter and a 2 mm trailer did not (verified). Third parties report about 8 mm. Task H-03 measures the distance. Short labels waste tape; the preview must show this.
- **Long ribbons:** a 308 mm job printed as one job (verified). 1 m and longer are untested, so long ribbons may still need several jobs.
- **Power:** a weak USB-C supply switches the printer off on rows with many burned dots (verified). Battery power is untested.
- **QR codes:** a version 1 QR code needs 21 modules plus a quiet zone. At 3–4 dots per module, the band caps QR codes at small payloads such as a short URL. Codes with 3-dot and 4-dot modules both decoded from a photo of this project's print (verified). Linear barcodes run along the tape and are limited by bar height, not length.

## Feature Matrix

**Print Master evidence key:**

- **Doc:** documented in the Phomemo help portal or store listing.
- **Retail:** retailer claim only.
- **Inspect:** needs current-app inspection.
- **Business only:** documented only for other printer models.

**Planned release:**

- **R1:** first public release.
- **R2:** the next release.
- **Later:** after R2.
- **—:** not planned.

| Area | Print Master evidence | P12 / model notes | Planned |
|---|---|---|---|
| Text: font, size, bold/italic, alignment, letter and line spacing, multiline | Doc (134 fonts; character pitch, line spacing) | Multiline is limited by the 88-dot height | R1 (a curated set of bundled open fonts) |
| Vertical text, auto-fit to height | Inspect | | R1 auto-fit; vertical text later |
| Icons and symbols | Doc; Retail says 1,000+ | | R1 (a curated open-licensed set) |
| Borders, lines, shapes | Doc; Retail says 500+ borders | | R1 basic shapes and borders |
| Image import (threshold or dither) | Doc | 1-bit output | R1 basic; R2 adjustments |
| Layout: move, resize, rotate, layer, lock, group | Partly Inspect | | R1 move, resize, rotate, layer; R2 group and lock |
| Ribbon length, repeated motifs, spacing, end margins | Not documented; "unlimited length" is Retail | 308 mm printed as one job; longer is untested | **R1 (core)** |
| Mirror (for transfer media) | Doc (quick start guide), semantics unclear | Needs a hardware check | R1 if hardware testing shows it is needed |
| Fixed-size adhesive labels | Doc for business printers; QR code on the box identifies media | P12 tape is continuous | R1 (a fixed length on continuous tape) |
| Saved designs and starter templates | Doc; saving reportedly gated in 2026 (reviews) | | **R1 (local, free)** |
| Export, import, backup | Not documented (cloud saving needs login) | | R1 |
| Print history | Doc | | R2 |
| QR codes and barcodes | Doc (symbologies: Inspect) | Size limits above | R2 |
| Dates and times | Doc | | R2 |
| Serial numbering | Inspect | | R2 |
| CSV batch and variable fields | Doc for Excel import | | Later (CSV before XLSX) |
| Tables | Doc | Little room in 88 dots | Later |
| OCR, code scanning, voice input | Doc | Common libraries pull in Play Services, which conflicts with F-Droid | Later, with FLOSS options only |
| Printer status (battery, cover) | Doc | Cover status is inverted on the P12; tape-out is unreliable | R1 |
| Density | Doc | `1F 11 02 n`, three levels, decoded 2026-10-30; the visible effect is not yet recorded | R1 |
| Feed, copies, cancel | Inspect | No copies or cancel commands known; Print Master sends no feed command, and blank rows feed the tape | R1 (copies by repeating jobs; best-effort cancel) |
| Calibration (offset, length factor) | Not documented | Measured variation exists | R1 |
| PDF printing | Business only | Not useful for 12 mm tape | — (revisit with other printers) |
| Accounts, cloud sync | Doc (optional login) | | — unless a concrete need appears |
| Additional printers | Print Master supports many models | | After P12 validation |
