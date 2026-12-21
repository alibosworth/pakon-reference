# Changelog

What changed in the reference, when, and whether each change added a fact,
tightened one, or reversed one. Reversals are listed as such: a fact that
carried a confidence marker and turned out wrong is a normal event here,
and hiding it would defeat the markers. Dates are when the change was
published; each entry links the page it touched. Newest first.

## 2026-12-21

- **Update, `resources/backlight-spectra.md`:** renamed `resources/light-spectra.md`
  to `resources/backlight-spectra.md`, added a normalised SVG plot of the red,
  green and blue LED emission spectra (`f135plus-16402-leds.svg`), summarised
  the light board LED layout, added standard spectral terms (peak wavelength,
  FWHM, SPD, narrowband RGB) and source links, and moved the DX light CSV link
  directly onto `dx-barcode.md`.

- **Correction, `calibration.md`:** the page said that the lamp lights only
  while the film transport runs, so the bright calibration pass must be
  taken with the motor moving. [INFERRED] It now says the LEDs light with the
  motor stopped, and that the pass does not need the motor. On serial 16402
  a light hold lit each LED with the motor stopped and the transport
  removed.

- **Correction, the thermoelectric cooler:** `scanner-family.md`,
  `command-reference.md` and `usb-identity-and-firmware.md` said the cooler
  cools the CCD and is on the F-135+ only. `per-unit-data-and-safety.md` and
  `resources/hardware-images.md` said the base F-135 has no cooler, and that
  this is why the LED current ceilings differ. The pages now say that both
  models have a cooler under the LED assembly, and that why the ceilings
  differ is not known. The service manuals put the LED assembly on top of
  the TE cooler, and the February 2006 manual, which covers the base F-135,
  lists the cooler as a part. The base F-135's firmware readme records
  improved light board temperature control, and open-pakon's captures show
  a base F-135 init sending the same cooler writes.

- **Correction, `resources/hardware-images.md`:** the opening said that
  everything on the page needs only the bottom plate off, and that nothing
  needs the scanner powered. The CCD module and the light board need the top
  case off, the light board needs the film transport out, and one photograph
  shows the LEDs lit. The opening now says how each part was reached. The
  FPGA section no longer calls the "CCD FPGA file" the obvious candidate for
  `U18`, since the next paragraph says which FPGA it configures is not
  known. The warning about the bar across the back of the transport now
  comes before the step, and says the manual gives no reason.

- **Correction, `dx-barcode.md`:** the follow-up list still named the DX
  illuminator as a candidate cause of the DX fault, though a dead light
  source is ruled out. It now names a DX light weaker than designed. The
  proposed `0x93` test no longer rests on the imaging light as a background,
  an argument removed earlier. The half-peak edges of the DX light are now
  given to 0.1 nm, to match the width.

- **Addition, `resources/light-spectra.md`:** a new page with the spectra of
  the red, green and blue LEDs of the F-135+ serial 16402: peak, width at
  half the peak, and centroid, from three readings each, with the method and
  the readings as CSV. It also shows that the green LED's output is
  proportional to its duty, and holds the readings of the DX light as CSV.
  The light board section and the DX page link to it. The DX page now says
  that the width of the DX light includes the meter's optical bandwidth.

- **Addition, `resources/hardware-images.md`:** a section on the light board
  of the F-135+ serial 16402 (label `2F9520A` Rev A4), with a labelled
  photograph and a photograph with the LEDs lit. It identifies each LED:
  `D1` blue and `D2` green power LEDs, four infrared LEDs and four red LEDs.
  The infrared LEDs were identified by driving the infrared channel alone
  and watching them on two cameras. "What is missing" now lists only the
  light board of a base F-135.

- **Addition, `resources/hardware-images.md`:** a section on the CCD module
  of the F-135+ serial 16402 (PCB `125451` Rev A, label `2F9518` Rev A4),
  with four photographs of the side away from the CCD chip. It identifies an
  Analog Devices AD9826 analog front end at `U1`, a second FPGA (a Xilinx
  Spartan-II XC2S30) at `U13`, a Pakon-labelled part at `U12` that is
  probably its configuration PROM, and four Linear Technology LT1763
  regulators. It adds the part numbers of the CCD board and the CCD chip
  from the February 2006 service manual. "What is missing" now lists the
  CCD chip instead of the whole board.

- **Correction, `resources/hardware-images.md`:** "The FPGA holds nothing
  when it is off" treated the main board's `U18` as the scanner's only FPGA,
  and gave the OEM's "CCD FPGA file" as the obvious source of its
  configuration. The CCD module has a second FPGA, so the section now says
  that the file could configure either one, and that which one is not known.

## 2026-12-20

- **Correction, `resources/hardware-images.md`:** the page said four security
  screws hold the bottom plate of the F-135+ serial 16402. It now says four
  plain Torx T10 screws, which a standard T10 bit fits. The owner of the unit
  checked the screws. "Security" told a reader to buy a tamper-proof bit that
  is not necessary.

- **Addition, `resources/hardware-images.md`:** an "Opening the scanner"
  section. It gives the order in which the covers come off, and the drive,
  thread, length and diameter of the screws, measured with calipers on the
  F-135+ serial 16402. It adds facts from two Pakon service manuals in the
  pakon-archive project: the Torx tool kept below the film catch bin, which
  serial 16402 has no mounting points for, the
  washers and shims under the film transport, and the warnings about the
  transport bar, the LEDs, the glued lens and the CCD board's centre screws.
  The shims set the skew of the transport at manufacture. The ones on serial
  16402 are 1.05 mm thick.

- **Addition, `resources/hardware-images.md`:** the marks on the motor and
  its encoder in the F-135+ serial 16402, read by the owner of the unit. The
  motor is a Globe Motors `415A836`, 12 V DC. The encoder is an Avago
  `HEDS-5505 F04`, which its datasheet gives as 256 cycles per revolution on
  two channels.

- **Addition, `dx-barcode.md`:** sections on the DX sensors and the DX light
  of the F-135+ serial 16402. Each sensor is a slotted, transmissive optical
  sensor with one light source and two receivers. The page gives the body,
  the clear liner, the marks, the five-wire cable and which wires go to which
  side, with two photographs. The light source of the entrance sensor was
  measured with a spectrometer: its peak is at 623 nm, 19.8 nm wide at half
  the peak, and no light was measured from 715 nm to 730 nm, the top of the
  meter's range. The opening paragraph now calls the DX sensor optical
  instead of infrared.

- **Correction, `dx-barcode.md`:** the page said DX reading uses a separate
  IR path, marked as documented in "the service description". It now says a
  separate optical path, and that on serial 16402 the light source emits
  visible red-orange light at 623 nm. Whether it also emits infrared is not
  known. The cited source was never identified: none of the three F-135
  service manuals in pakon-archive mentions infrared. A measurement shows
  visible light. The DxPots fact the paragraph also held is now sourced to
  the OEM driver's DX commands, and the page adds the DX sensor's part
  number, `125154`, from the February 2006 service manual.

- **Correction, `dx-barcode.md`:** the page explained the four DX bytes as
  two sensors, each able to read either side of the film. It now explains
  them as two sensors with two receivers each, one receiver over each of
  the barcode's two tracks, because a reader needs both the clock track and
  the data track. The old explanation did not account for
  two receivers in one sensor. Both explanations are inferences. The page
  also called a dead DX illuminator a leading candidate for the failure to
  decode on serial 16402. It now says a dead light source does not cause the
  fault, because both light sources are lit and the measured light is
  visible at 623 nm. The page also argued that the imaging light could
  reach the DX receivers as background. That argument is removed: the DX
  light source is measured directly.

## 2026-11-17

- **Addition, `CONVENTIONS.md` and `AGENTS.md`:** a "What to leave out" part
  of the Writing section. The STE rules set how a sentence is written, but not
  what a page should say. The new rules cover what to leave out: text that
  describes the page, sentences that repeat what a table holds, clause
  headings, detail a reader does not need, and policy on fact pages.

- **Correction, `index.md`, `ppb-protocol.md`, `image-stream.md` and
  `scanner-family.md`:** the August 2026 hardware confirmations were credited
  to the open-pakon project (then called pakon-macos) driving an F-135+. That
  project's own scanner at the time was an original F-135. The F-135+ that was
  driven was the reference's own unit, serial 16402, using open-pakon's code,
  as open-pakon's README now also says. The facts are unchanged, and their
  source is now stated correctly. The strides now also cite PakonX, which
  streams film at the same strides on a second F-135+, serial 17373.

- **Correction, `index.md` and the README:** the timeline no longer lists
  first-open-only handshake replies or the motor run/stop register among the
  August results. No record of the first-open-only observation has been
  found, and the run/stop finding is being reinterpreted: the register that
  was written is the CCD control word, whose bit 0 turns acquisition on and
  off. The pages that state these facts are unchanged for now.

- **Addition, `index.md`:** the timeline now links to this changelog for
  changes since August 2026.

## 2026-11-15

- **Addition, `CONVENTIONS.md`:** a Writing section. The reference now
  follows the writing rules of ASD-STE100 (Simplified Technical English), but
  not its dictionary. Until now the reference had no written style, and
  contributors had no way to know how its pages were meant to read. Some
  pages warn people what not to send to a scanner, and a short sentence with
  one meaning is hard to misread. The section also sets where corrections go: the page states the
  current fact, and the changelog says what was replaced and why. A note stays
  on the page only when the old claim was unsafe to act on.

- **Addition, `CONVENTIONS.md`:** a date in a confidence marker or in the
  changelog must come from a record, such as a capture's timestamp or a
  commit. An estimated date looks the same as a recorded one, and a reader
  cannot tell them apart.

## 2026-08-24 (later)

- **Addition, `resources/hardware-images.md`:** a new page with photographs of
  the inside of a real scanner, the first the reference has carried. The point
  is checkability rather than illustration: where the board number is printed,
  which parts are fitted, and what an owner will actually see. The board-number
  shot also appears beside the reflashing warning in
  `per-unit-data-and-safety.md`, which until now told people the wrong image
  could damage a board without showing them how to tell which board they have.
  Everything on the page is one F-135+, and the page says so, along with what
  has not been photographed: the board's reverse, the three sub-boards, and the
  base F-135, whose main board is a separate design.

- **Addition, `per-unit-data-and-safety.md` and
  `usb-identity-and-firmware.md`:** the boot EEPROM at I2C `0x51` has now been
  read directly, on serial 16402, with the `wValue 0x00A3` select against the
  application firmware. It holds the 8-byte personality record, then one byte
  outside that record, then `0xFF` to the end of its 256 bytes, which closes
  the open question about what else is on that chip. One unit only, so it is
  marked as such.

- **Clarification, `per-unit-data-and-safety.md`:** the personality read the
  stage-1 loader serves (`0xA9` with `wIndex 0`) is not a way to dump that
  chip, and the page now says so. It returns 8 bytes, which are the chip's
  first 8, so the ninth byte is missing from it, and the loader is gone once
  the application firmware is running. Archiving the chip needs the `0x00A3`
  select instead. The distinction matters because the two are easy to conflate
  and only one of them produces a file that could restore anything.

- **Addition, `per-unit-data-and-safety.md`:** a photograph of an F-135+
  motherboard (PCB #125430 REV C) shows two 8-pin EEPROMs at `U10` and `U13`,
  both marked **24LC64**, 8192 bytes each. Neither chip's capacity had been
  established. Taking them to be the parts at `0x51` and `0x52`, which the
  photograph supports but cannot prove, only a small fraction of either has
  ever been read: the calibration sections end at `0xA24`, and just the first
  256 bytes of the boot chip have been requested. What is in the rest is now
  an open question rather than an assumption that there is nothing there. The
  page also records what has *not* been looked at: the reverse of that board,
  the CCD, light and motor sub-boards, any of which could carry storage, and
  the base F-135, which uses a different main board (PCB #125039A) that nobody
  has examined. Everything here describes one F-135+.

- **Clarification, `usb-identity-and-firmware.md`:** "personality" was being
  used for three different things across the reference, which made the pages
  hard to reconcile: an 8-byte structure read over USB, the 9 bytes on the boot
  chip, and the key `F235_AA07` that picks a firmware image. The personality
  mechanism section now defines each. The **personality** is the 8-byte Cypress
  C0 boot record at the start of chip `0x51`; the **boot EEPROM** is the chip it
  sits on, which also holds one byte outside the record and then `0xFF`; the
  **personality key** is a label the host forms from two of the record's fields
  and is stored nowhere. The other pages now follow that, and the boot-personality
  row in `per-unit-data-and-safety.md`, which had described a 9-byte personality,
  is corrected.

- **Tightening, `calibration.md`:** the select's generality was marked
  confirmed on hardware for the read direction, which in practice meant chip
  `0x52` alone. It now holds for `0x51` as well, so the claim rests on a
  demonstration rather than on the disassembly it was read from.

## 2026-08-24

- **Addition, `resources/eeprom/`:** a new page collecting the
  decoded per-unit EEPROM contents of every unit read so far, five at time
  of writing, with the raw dumps alongside. One unit cannot show which
  fields a factory calibration actually measured and which are defaults;
  the spread can. It also records that **two of the five carry a damaged
  primary copy of section A with a good backup**, with different damage in
  each case, which is the strongest argument yet for the page's insistence
  on reading both copies. Contributed by Mats Fagerberg ([thetalkingdrum](https://github.com/thetalkingdrum)), who read
  three of the five, with the partial dump from
  [pakon-mac](https://github.com/gazzdingo/pakon-mac)'s unit as the fifth.

- **Addition, `calibration.md`:** the word at `0x00C` is the **scanner
  type**: 1350 on a base F-135, 1351 on an F-135 Plus. It matches the OEM
  client's own error-log text ("Scanner Type 1351") on a unit whose EEPROM
  decodes to 1351, and holds across five units. The field had been decoded
  but left unnamed by pakon-mac. So model and serial are both readable from
  a raw dump without running the OEM software. `0x008` (400 everywhere)
  remains the one unexplained scalar in section A.

- **Reversal, `calibration.md`:** the page said the colour matrices "are
  per-unit factory values, not shared constants". That is true of NegMatrix
  but **wrong for PosMatrix**, which is bit-identical on every complete dump
  read, across both models: the plain 0.25 diagonal. It is a shared
  constant. The original claim was made from a single unit, where the two
  matrices were indistinguishable in kind.

- **Tightening, `calibration.md`:** section B is a factory default scoped
  **per model**, not universal. It is byte-identical on all four F-135 Plus
  units read, and the one base F-135 differs in exactly one payload byte
  (third motor-adjust word `0x03F0` against the Plus's `0x03E8`). The
  base-model side rests on a single unit and is marked as such.

- **Tightening, `calibration.md`:** the observed `Offset` spread widens to
  27–34 at base 4 and 54–68 at base 16, which is 14 px on a 2000 px line, more
  variation than the two previously known units suggested. Consistent with
  the reading that `Offset` records per-unit optical alignment.

- **Addition, `per-unit-data-and-safety.md`:** the recovery table said a
  lost EEPROM could be restored "only from a backup you made. There is no
  other source." A same-model donor dump is now acknowledged as a lossy last
  resort, because when both copies of a section fail the OEM engine warns
  and runs on whatever it read, so a blank chip is worse than a slightly
  wrong one. The new page indicates the likely scale of the error from the
  differences seen between the few units read, explicitly not as bounds and
  untested on hardware. Making your own backup remains the only way to
  recover *your* unit's values.

## 2026-08-20 (later)

- **Addition, `dx-barcode.md`:** the F-135 service manual settles the DX
  sensor arrangement, which the page had been guessing at from observed
  behaviour. There are two DX sensors, staggered along the film track, placed
  so that between them they read the code on either side of the film, and the
  exit-side sensor doubles as the scanner's film-presence sensor. That
  accounts for the four levels in PICL register `0x93` and for their timing,
  one stagger darkening about four seconds before the other as a strip
  advances, which the page had recorded without explaining. The reference
  unit's DX sensors are therefore alive and seeing both light and film while
  never reporting a decoded code, so the remaining candidates are the DX
  illuminator, the optics, the gain, and the controller's decoder.

- **Addition, `dx-barcode.md`:** a follow-up item asking for the DX
  detector-to-CCD distance to be measured on the machine. Two of the engine's
  constants are plainly distances (26.7 mm for the shift applied to a
  half-frame code, 15.9 mm for the nominal film-found offset, at a 38 mm frame
  pitch), and both are currently attributed to that gap on plausibility alone.
  A physical measurement would confirm one, or show the constants are
  something else.

- **Correction, `dx-barcode.md`:** "DX sensor" was used throughout as though
  the subsystem were one component, and the reference unit's fault was
  attributed to "a failed DX IR sensor", which reads as the detector. The path
  has two halves, an emitter one side of the film and four photodetectors the
  other, and the page now says so where the subsystem is introduced. The
  attribution was also weaker than the page's own evidence: the detectors read
  about 248 with no film and drop to 110-135 when film covers them, which they
  could only do if the emitter were lit. **That inference was wrong and is
  withdrawn**: the imaging illuminant's own IR channel shines across the film
  path for Digital ICE, and a DX detector near it would see that as background
  whether or not the DX emitter works, with film attenuating it the same way.
  Nor is it established that those four detectors are the DX barcode readers.
  A dead or weak emitter is in fact a leading candidate, since all four failing
  identically points at the one element they share. The page now says the cause
  is not narrowed, and names the two measurements that would separate the
  cases: reading the detectors with the lamp off, and identifying which of the
  four are the DX readers.

- **Addition, `dx-barcode.md`:** the page now says at the top why a reader
  would care about supplying a DX code rather than reading one. The frame
  numbers become the frame labels and the default filenames, so a roll with no
  readable code saves as a single file, and two ordinary situations cause
  that: a failed DX sensor, common on machines this old, and film that carries
  no edge code at all. The page's method is introduced there too: the
  engine's requirements were established by replaying substituted sensor
  replies and watching which conditions it tested. Previously the word
  "synthetic" appeared thirteen times without ever being introduced. The
  vocabulary is now consistent, and a section heading that read "What a
  synthetic scan needs" no longer uses "scan" to mean a run of replayed
  replies. The registry-switch paragraph now carries the
  conventions' "A note about the Pakon implementation" callout, so a reader is
  not left to work out that those settings belong to the OEM software rather
  than to the scanner.

- **Correction, `dx-barcode.md`:** two claims about the "A" half-frame code
  are withdrawn, both of which assumed a fixed relationship between the edge
  code and the pictures. There is none: the code is imprinted at the factory
  at a constant pitch and the frames are exposed later by the camera at
  whatever phase the loading produced, so a picture may fall over a
  whole-frame label, over its "A" label, or across both (see
  [35mm-dx-edge-code](https://github.com/alibosworth/35mm-dx-edge-code)).
  So an "A" code arriving where a plain one was expected is not in itself an
  error, and the engine's fixed shift for "A"-slot codes is not a correction
  for code spacing: it is about 0.70 of a frame at every resolution, roughly
  27 mm of film, where the code pitch is 19 mm. The page now states the shift
  and the measured synthetic-sequence phase as what they are, measurements of
  one arrangement, without the causal reading. It also now says plainly that a
  strip labelled `1A, 2A, 3A, 4A` is a correct reading rather than a fault:
  any phase is legitimate, and a synthetic sequence aims at the whole-frame
  series only because it is tidier.

- **Removal, `dx-barcode.md`:** "Because it reads the film edge, DX is legible
  even on cut strips" is deleted. It did not say what it meant, and the
  comparison it implied does not hold: film reaches one of these scanners
  developed and cut, with the cassette long since discarded, so the latent
  edge barcode is not merely still legible, it is the only DX the scanner
  could ever read. Added in its place, under Follow-up work, the question the
  cut-strip case actually raises: a cut through a code leaves a partial one at
  each end of a strip, and what the controller and the numbering pass do with
  that is not known.

## 2026-08-20

- **Addition and one reversal, `dx-barcode.md`:** the host-side DX read is
  rewritten with everything established through 2026-08-20 and reproduced from
  synthetic replies across all six resolution and Digital ICE configurations.
  New: the `0x91` (SetScanLineParams) value that names each configuration, with
  a table matched to OEM Windows captures; the engine's expected frame pitch
  `width x 38400 / 23700`; the per-configuration divisor (4/6/8, doubling to
  8/12/16 with Digital ICE); the half-frame slot shift `width x 0x695F / 23700`
  the engine adds to "A"-slot codes; the film-found offset clamping (the engine
  records the film start but usually substitutes a nominal offset for it); and
  the code-to-picture unit conversion. **Reversal:** the earlier draft's
  reading that synthetic codes were "placed about twice as densely as real
  film" is withdrawn. It rested on the unreconciled 2-counts-per-image-row
  figure; the accepted pitch is close to a frame's length in image rows, so
  the density is normal. The counter-to-film-travel relation stays marked
  unresolved. Command/reply captures of all six configurations are published
  at pakon-captures and linked.

## 2026-08-19

- **Addition, `resources/dx-product-code-table.md`:** a new Resources section,
  starting with the OEM's DX product-code table: all 361 assigned
  (product, generation) pairs with their ISO speeds and the file's own
  product-line labels, plus the original `common-ProdCodeTable.dpi` text.
  Carrying that file is a stated exception to the "facts, not artifacts"
  rule, argued in `CONVENTIONS.md`: the assignments are PIMA's rather than
  the OEM's, and a lookup table summarised is a lookup table wasted.

- **Addition, `dx-barcode.md`:** frame numbering is now reproduced live with
  synthetic replies, upgrading the numbering facts from decompilation-only
  to confirmed. The key requirement, found by decompilation and confirmed
  on hardware: a type-7 film-start event (byte 1 bit 1) must precede the
  codes or the numbering pass declares DX unusable without looking at them.
  The accepted geometry settles the pitch units (810 position counts per
  code at Base 4, table lines = counts / 4). Also corrected: the engine's
  DX debug table is `DxCode.txt`, switched on by `DxCreateDebugFiles`
  (the page previously said that switch produced no file on a 135-line
  unit; the earlier attempt had not restarted the engine), and
  `PakonDxLog.txt` stays empty even on a successful pass.


- **Addition, `dx-barcode.md`:** a "How the host reads it" section: the
  sensor read is event-driven (service flag → acknowledge → `0x90`), the
  34-byte reply layout, the position counter (resets at `0x91`, 2 counts per
  scan line at Base 4), the type-3 byte layout and its 19-bit parity, the
  type-5 position event a code depends on, the type 7/8 edge events, the
  engine's frame-numbering acceptance rule, and what the DX registry
  switches actually do. Two follow-up items closed by it. Sourced from live
  observation on an F-135+ through a logging bridge (with synthetic replies
  for the layout claims) and from `TLB.dll` 3.1.0.28. Frame numbering from
  synthetic replies is explicitly not yet achieved.
- **Tightening, `dx-barcode.md`:** the reference unit's DX fault narrowed:
  all four photodetectors respond (register `0x93`), no barcode modulation,
  no type-3 ever returned.
- **Addition, `command-reference.md`:** `0x93` ReadDxSensors; notes on
  `0x90`/`0x91`/`0x92`; the sensor-response open question rewritten.

- **Addition, `index.md`:** a standing request for corrections and
  additions, with what a useful report contains; the same line in the site
  footer. "This author" replaced with the name in the credits and in
  `image-stream.md`, since the phrase assumes a single author.

## 2026-08-18

- **Addition, `calibration.md`:** the EEPROM select request's `wValue` is
  `((0x50 | n) << 1) | direction`: it reaches any I2C EEPROM at
  `0x50`–`0x57`, and bit 0 is the direction, so a write is the even-valued
  select followed by `0xA2` instead of `0xA9`. From the engine's own read
  routine, read out by pakon-mac for its transport allow-list; the read
  direction confirmed on hardware, the write direction from disassembly
  only. Also `per-unit-data-and-safety.md`: a read tool "issues" the OEM's
  sequence rather than "replays" it (nothing is played back).

## 2026-08-17

- **Correction, `calibration.md`:** the first word of each per-resolution
  triple in the EEPROM had been called an "optical offset" as if that were
  known. The OEM's name for it is `Offset` and it says nothing about its
  meaning; the page now gives the name, the values seen, and the reason for
  reading it as the per-base start of the imaged CCD region, marked
  inferred. Also states pakon-mac's read-once EEPROM report as one
  project's observation, linked, rather than as a property of the parts.
- **Addition, `per-unit-data-and-safety.md`:** a new page for anyone running
  unofficial code against these scanners: what data is per-unit and where
  it lives (EEPROM vs registry), how to back it up with the OEM's own read
  sequence and nothing else, and what host software can damage (the FX2
  wedge, PIC bootloader row erase, blind writes to the I2C EEPROMs, LED
  current ceilings), each pinned to the file and commit where it was
  observed. Reads with pakon-tlx-macos's `eedump.py`; layout and the
  incident reports from pakon-mac.
- **Addition and correction, `calibration.md`:** the read the OEM does at
  start-up over vendor requests `0xA4`/`0xA9`, previously an undecoded
  "parameter table", is the scanner's per-unit EEPROM (serial, per-resolution
  `Offset` word and motor speeds, motor-adjust words, the two 3x10 colour
  matrices; not the light calibration). Documents the read, the two-copy
  layout with CRC-32, the field map, and how the OEM falls back to the
  backup copy on a bad primary (first good copy wins, no repair, warning
  only if both fail), confirmed by the engine's own routine and by the
  registry it populates. Closes the matching open questions on the PPB and
  USB/firmware pages. Layout from pakon-mac; reads with pakon-tlx-macos's
  `eedump.py`, extended to verify both copies.
- **Correction, `scanner-family.md`:** the F-135 and F-135+ are lit by an
  LED array with per-channel current and duty control (R, G, B, IR), not a
  lamp. The at-a-glance table had taken the OEM's own word "lamp" literally.
  The F-235 stays a lamp (as documented, not observed); the F-335 stays LED.
- **Addition and correction, `scanner-family.md`:** a section on the OEM
  host software stack. The shipped COM server is a `tlx.dll` facade over
  three per-model engine builds, and two things about it are not what the
  names suggest: the letters A/B/C do not follow the model numbers 135/235/
  335 (`TLB.dll` serves the F-135 and F-135+, `TLA.dll` the F-235,
  `TLC.dll` the F-335), and the F-135 and F-135+ share one engine despite
  different controller boards. **Reverses** the earlier description of the
  host software as a single shared "TLX/TLA" stack, and re-attributes facts
  this reference had sourced to "TLA.dll": those were read from the F-235
  engine, or from captures of 135-line hardware, and are labelled
  accordingly. Established from the binaries' own string tables and
  `tlx.dll`'s dispatch, and confirmed on both 135-line generations.
- **Correction, `CONVENTIONS.md`:** cite OEM binaries by PE file version
  (every engine, the facade and the demo client are 3.1.0.28), and hash the
  copy actually analysed, since installed engine DLLs are sometimes patched
  by tooling; name the engine DLL a fact came from, since they are
  per-model builds.
- **Scope note, `color-pipeline.md`:** the LUT+matrix path documented on
  that page is the F-235 engine's; the 135-line engine resolves that kernel
  but never calls it for colour negatives and applies a per-unit 3x10
  transform instead. The 135-line colour path is now an explicit open
  question rather than an implied match.
- **Correction, `image-stream.md`:** the 20480-byte bulk transfer size is
  the OEM host's ring-packet choice (the driver only enforces a 0x5000
  ceiling on a host-supplied value), not a property of the endpoint, whose
  own maximum packet size is 512 bytes.
- **Addition, front page:** a directory of the third-party Pakon clients,
  and a sources-and-credit list separated from it. Automatic site
  deployment on every merge (the site had been a manual snapshot and had
  gone stale).

## 2026-08-14

- **Addition, every page:** an "Open questions" section per page, and a
  statement that the reference is not comprehensive.

## 2026-08-13

- **Additions from hardware, several pages:** the F-135+ driven end to end
  by open-source code (the pakon-macos project). Added the reply direction
  of the protocol (reply-frame structure, the `0x88` READ marker byte,
  first-open-only handshake replies), per-resolution image strides, that
  IR-off scans carry no IR lane, and the motor run/stop register behaviour,
  all marked `[CONFIRMED on hardware, August 2026]`. **Under review** as of
  17 August: independent implementations dispute the stride table and the
  run/stop register (the value written may be the CCD acquire word rather
  than a speed); those markers stand until the reference's own captures are
  re-checked, and will be corrected here if they fall.
- **Addition, `CONVENTIONS.md`:** the scope rule separating what the
  hardware and OEM software do from how the OEM's code is structured.
- **Addition:** credit for contributing projects (FX35, libpakon,
  pakon-macos); the MkDocs site.

## 2026-07-10

- **Addition, `color-pipeline.md`:** the exact ColNeg inversion LUT,
  `D(x) = 3500 * log10(16383 / x)`, and the LUT-then-matrix ordering, from
  numeric analysis. (Now scoped to the F-235 engine; see 2026-08-17.)

## 2026-06-03

- **Addition, `calibration.md`:** the fixed-pattern-correction gain
  formula, partial (prefix terms and clamp still open).

## 2026-05-02

- **Additions:** USB identity and firmware loading; the scanner-family
  page; calibration register banks.

## 2026-05-01

- **Addition, `dx-barcode.md`:** the DX barcode subsystem: encoding, the
  product-code table, hardware, per-model differences.

## 2026-03-13

- **Addition, `image-stream.md`:** the bulk image stream: chunking,
  interleave, IR lane, the exported raw format.

## 2026-03-08

- **First publication:** scaffold, the PPB protocol, and the command
  reference from the March findings.
