# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.3.1] — 2026-12-26

### Fixed

- On a PT-P300BT, labels on 12 mm tape lost 0.85 mm of the text at the top and
  bottom. The printer's head is 9 mm wide, not the 128 dots (18 mm) assumed for
  an unknown model, and the layout now stays inside it (#8).

## [0.3.0] — 2026-11-27

### Added

- The RFCOMM channel can be set by hand: `ptouch-studio setup --channel N`, or
  the channel box in the setup wizard. `ptouch-studio channels` lists the
  printer's Bluetooth services and their channels, and the diagnostics report
  now includes them next to the configured channel.
- The background tape check can be slowed down or switched off: Printer → Check
  tape automatically (off, every 20 seconds, every minute, every 5 minutes).
  Every check opens and closes the Bluetooth connection, which some desktops
  announce with a notification and a sound each time. The check before printing
  happens regardless ([#4](https://github.com/tombueng/ptouch-studio/issues/4)).
  Checks on window activation now follow the same interval, and none run while a
  job is printing.
- Diagnostics report for bug reports: "Help → Save diagnostics report …" in the
  interface, or `ptouch-studio diagnostics [file]` on the command line. It bundles
  build and system details, the print queue and its PPD, the available P-touch
  drivers, the Bluetooth and RFCOMM state and a session log. Finding, setting up,
  querying and printing to a printer are now logged to
  `~/.local/state/ptouch-studio/session.log`, and the CUPS backend records the
  bytes it sends and every status reply from the printer — enough to tell a blank
  feed caused by an empty raster from one caused by a printer error.
- Pictures, QR codes and Code 128 barcodes beside the text, on either side.
  Barcode width follows from the module width, not from the space available:
  below roughly 0.25 mm per bar no scanner reads them, and both codes warn when
  the tape is too narrow for the content.
- Batch printing from a list file, one label per line.
- Templates for recurring labels.
- Translations: English, German, French, Spanish, Italian, Dutch and Polish,
  picked from the system language.
- Several copies now print as one continuous strip with a single cut at the end.
  Each cut costs the tape the distance between print head and cutter, so cutting
  per label could waste more tape than the labels themselves used.
- The setup wizard finds USB printers as well and skips pairing, the RFCOMM
  service and the custom backend for them.
- USB support. The printer is found through its IEEE 1284 device ID, so other
  printers on `/dev/usb/lp*` are left alone; setup needs neither pairing nor the
  RFCOMM service nor the custom backend over USB, and printing is roughly twenty
  times quicker.
- Printable heights now depend on the model: the narrower of tape width and print
  head decides. Two dozen models and the tape widths 21 and 36 mm were added,
  using the figures maintained by ptouch-print (GPL-3.0) — the numbers only, none
  of its code.

### Fixed

- With the printer switched off, a status query, `ptouch-studio reset` and the
  CUPS backend no longer wait forever. Opening the RFCOMM port never fails on its
  own: the kernel hangs the half-open port up and starts the open over, paging
  the printer every five seconds. Status queries now give up after 8 seconds with
  "no connection to the printer", and the backend tries for about two and a half
  minutes and then holds the job instead of leaving it in "processing".
- The Bluetooth setup no longer assumes RFCOMM channel 1. It asks the printer
  over SDP which channel its serial port is on — a PT-P710BT with newer firmware
  has Apple's iAP2 service on channel 1 and the serial port on channel 2, and
  binding the wrong one made every status reply garbage while print jobs were
  reported as done ([#3](https://github.com/tombueng/ptouch-studio/issues/3)).
  If the printer cannot be reached during setup, the previous channel is kept.
- A port bound to the iAP2 service is now named as such: the status shows
  "wrong RFCOMM channel" instead of a made-up tape width, and the CUPS backend
  fails the job instead of reporting it as printed.
- Arch package would not install: it depended on `ptouch-driver`, which does not
  exist. The dependency is now `printer-driver-ptouch` (AUR), and
  `bluez-deprecated-tools` was added for `/usr/bin/rfcomm`, which Arch split out of
  `bluez-utils`.
- AppImage: "Set up now" failed with "Permission denied" because the privileged
  step was started from the per-process FUSE mount, which root cannot read. It now
  re-execs through `$APPIMAGE`. The sub-commands also crashed from the command line
  with 'Could not find the Qt platform plugin "offscreen"'; the plugin is now
  bundled.
- Labels were cut a few millimetres short: the cutter sits behind the print head,
  so the tape has to travel that distance before it can be cut. Anything drawn
  near the end was lost.
- Printable heights were too conservative on 9, 12 and 18 mm tape — 12 mm now
  uses 10.72 instead of 9.88 mm, verified against the device with a frame.
- On tape wider than the print head the label was shifted and clipped along one
  edge: the page handed to CUPS was wider than the head, and the driver drops the
  excess from one side. The page is now never wider than the head, and the
  driver's own tape size check is turned off — the application asks the printer
  for the tape width itself, before every job.
- Status bytes were read one position off: byte 18 is the kind of reply, byte 19
  the phase. An idle printer could look busy, and a blinking one ready.
- Status frames arrive unprompted on phase changes and errors, so a query could
  return a stale frame. Waiting replies are now discarded before asking.
- The command line silently assumed 12 mm when the tape width could not be read
  and printed on whatever was loaded. It stops instead.
- A USB port that moved after replugging left the printer unreachable; the port
  is now looked up again when the configured path is gone.
- Closing the window during a status query could abort the application.
- The application aborted at random while it was polling the printer. The status
  worker is a QThread and declared a finished() signal of its own, which hides
  the one QThread emits after its run() has returned. The delete was connected to
  that shadowed signal, so it could run while the thread was still going, and
  destroying a running QThread is fatal. The worker's signal is now called
  ready(), and a query that never returns no longer takes the process down when
  the window closes on top of it.
- Switching the automatic cut off cut the tape anyway, and a run of copies came
  out of the printer in two pieces. The driver knows two separate settings: one
  cuts between labels, the other feeds and cuts once the job ends. Only the first
  was ever set, and the second defaults to cutting, so the end of every job was
  severed — including the end of the first of the two jobs the copies were split
  across. Copies now travel in a single job, and switching the cut off turns off
  both.

## [0.2.0] — 2026-07-27

### Added

- Symbols and emoji on labels, with a palette for inserting them. Outline symbols
  print as vectors; colour pictographs are rendered as a greyscale image, because
  colour bitmap glyphs cannot be embedded into a PDF and would otherwise vanish
  between preview and tape.
- Font fallback to symbol families for characters the chosen font lacks.

### Fixed

- The application could abort when the window was closed while a status query was
  still running.

## [0.1.0] — 2026-07-27

First release.

### Added

- Label designer for Brother P-touch tape cassettes with a true-to-scale preview
  that marks the strip the print head cannot reach.
- Tape width read from the printer over Bluetooth: on start, periodically in the
  background, and again immediately before every print. A mismatch between the
  loaded tape and the layout is reported before material is spent.
- Automatic font size that fills the printable tape height, measured from the
  glyph extents rather than the font metrics.
- Any installed font, bold and italic, alignment, automatic or fixed label length,
  side margins, line spacing, frame, mirroring, copies.
- Setup wizard in the interface and as `ptouch-studio setup` on the command line:
  finds the device, pairs it, creates the RFCOMM service, the udev rule, the CUPS
  backend and the print queue.
- Sub-commands `print`, `status`, `scan`, `setup` and `check`.
- Own CUPS backend for RFCOMM ports that waits for the printer to finish, so
  multi-copy jobs come out complete.
- Packages for Debian/Ubuntu, Fedora/openSUSE and Arch, plus an AppImage.

[0.3.1]: https://github.com/tombueng/ptouch-studio/releases/tag/v0.3.1
[0.3.0]: https://github.com/tombueng/ptouch-studio/releases/tag/v0.3.0
[0.2.0]: https://github.com/tombueng/ptouch-studio/releases/tag/v0.2.0
[0.1.0]: https://github.com/tombueng/ptouch-studio/releases/tag/v0.1.0
