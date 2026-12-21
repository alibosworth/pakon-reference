# Hardware photographs

Photographs of the inside of a scanner, taken for this reference, so that
claims about the hardware can be checked rather than taken on trust. They also
give an owner something to compare against when they open their own machine.

Everything on this page is **one F-135+**, serial 16402. The main board was
photographed from its component side on 24 August 2026, with the bottom
plate off and the scanner unplugged. The CCD module and the light board were
photographed on 20 December 2026, with the top case off. The film transport
was removed for the light board. The light board was also photographed with
the scanner powered and its LEDs lit.

## Opening the scanner

"The 2011 service manual" below is the Pakon *F-135 / F-135 Plus Service
Manual*. Its PDF was created on 28 February 2011, and its SHA-256 starts
`714dfb75`. "The February 2006 manual" is the *F135 Service Manual*. Its PDF
was created on 22 February 2006, and its SHA-256 starts `97cebc1c`. Both are
in the [pakon-archive](https://pakon-archive.github.io/) project.

1. Disconnect the power and USB cables.
2. Turn the scanner over. Remove the four Torx T10 screws and the bottom
   plate.
3. Remove the four cross-head screws under the bottom plate. They hold the
   plastic top case to the metal bottom case.
4. Set the scanner on its feet. Lift off the top case.

[DOCUMENTED] from the 2011 service manual, which gives the tools as a Torx
T10 driver and a medium Phillips screwdriver. [CONFIRMED] on this unit.

The 2011 service manual says that a Torx tool is kept below the film catch
bin. Its photograph of the place shows the recess under the curved end of
the case, beside the bottom plate, with a bar held across it by two clips.
[DOCUMENTED] The manual does not say what the film catch bin is. It is
probably the curved end of the top case, and the bar in the clips is
probably the tool. [INFERRED] from the photograph. This unit has no clips or
other mounting points for a tool in that recess. [CONFIRMED] on this unit. The
manual does not say which model or case is in its photograph.

The February 2006 manual calls the bottom plate screws Phillips screws. The
2011 service manual and this unit have Torx screws.

| Screws | Count | Drive | Thread | Overall length | Diameter |
|---|---|---|---|---|---|
| Bottom plate | 4 | Torx T10, not the security type | Fine, pitch about 0.5 mm | 10.3 mm | 2.91 mm |
| Plastic top case to metal bottom case | 4 | Cross-head. A PH1 bit fits. | Coarse, pitch about 1.35 mm | 14.8 mm | 3.08 mm |
| Film transport assembly to chassis | 4 | Torx T10 | Not recorded | 12.21 mm | Not measured |

[CONFIRMED] on this unit. The owner looked at the drives and the threads, and
measured the lengths and diameters with calipers. The overall length includes
the head. Each pitch is from one caliper measurement across several crests.
On a bottom plate screw, 1.5 mm from the first crest to the fourth is three
pitches. On a top case screw, 6.75 mm from the first crest to the sixth is
five pitches.

The bottom plate screws are probably M3 machine screws with the standard
0.5 mm pitch, because their pitch is 0.5 mm and their diameter is just under
3 mm. The top case screws are probably self-tapping screws for plastic. Their
pitch of about 1.35 mm is much coarser than the 0.5 mm pitch of an M3 machine
screw. [INFERRED] from the measurements. No nut or thread gauge was tried.

### The film transport and its shims

The film transport is held to the chassis by four Torx screws with two
rectangular washers. Two rectangular shims are under it. [DOCUMENTED] from
the 2011 service manual. The shims on this unit are 1.05 mm thick.
[CONFIRMED] on this unit.

The shims set the skew of the film transport. A skewed transport gives a
slanted image. Pakon set the skew when it calibrated the scanner at
manufacture. [DOCUMENTED] from the 2011 service manual.

Do not remove the bar across the back of the transport. The 2011 service
manual gives this warning without a reason. The transport is pushed against
the bar when it goes back in, so the bar probably sets its position.
[INFERRED]

Before you lift the transport, record where each shim is. Put each shim back
in the same position. Push the transport against the bar, then tighten the
four screws. Lower the transport carefully, because its light cavity fits inside the light ring on
the LED board, and it can bend the LEDs. [DOCUMENTED] from the 2011 service
manual.

The lens clamp is glued after the lens is focused with a factory fixture.
Removal of the CCD board, the lens or the film transport can put the scanner
out of focus. [DOCUMENTED] from the 2011 service manual.

> **A note about the Pakon implementation.** After the film transport is
> replaced, the 2011 service manual tells the technician to run Motor Speed
> Calibration in the OEM calibration software. The motor speeds it sets are
> per-unit values in the scanner's EEPROM. See
> [calibration](../calibration.md).

### The CCD board

Torx T10 screws hold the CCD board. [CONFIRMED] on this unit. Their number
and size were not recorded.

The 2011 service manual says that four screws hold the CCD board, and that
the two centre screws on the back of the board must not be removed.
Shims set the tilt of the CCD chip relative to the film transport, so that
both ends of the line are in focus. Pakon set the tilt at manufacture. A
replacement CCD chip needs Pakon's calibration tools. [DOCUMENTED] from the
2011 service manual.

> **A note about the Pakon implementation.** After the CCD board is replaced,
> the 2011 service manual tells the technician to run Color Calibration in the
> OEM calibration software.

## What is missing

Most of the scanner. Nothing below has been photographed, and none of it can
be inferred from what has:

- **The CCD chip.** The [CCD module](#the-ccd-module) is photographed from
  the side away from the chip. The chip's part number would give the
  sensor's total and masked pixel counts from a datasheet, which bears
  directly on the `Offset` question in [calibration](../calibration.md).
- **The light board of a base F-135.** It differs from the
  [F-135+ light board](#the-light-board): the Plus has a thermoelectric
  cooler and temperature sensing the base F-135 lacks, which is why their
  LED current ceilings differ.
- **The motor board.** The motor and its encoder are identified under
  [the motor and its encoder](#the-motor-and-its-encoder), but not
  photographed.
- **The reverse of the main board**, so whether the two EEPROMs below are the
  only ones in the scanner is not known.
- **Any base F-135.** Its main board is PCB #125039A, a separate design rather
  than a revision of the one here, so no part or marking on this page can be
  assumed to apply to it.
- **The DX sensors in place.** The sensors are photographed off the scanner
  in [DX barcode](../dx-barcode.md#the-dx-sensors-of-serial-16402). Where they
  sit along the film track has not been photographed.

## The main board

PCB #125430 REV C, marked `© 2005 PAKON, INC`.

[![The component side of an F-135+ main board](hardware-images/f135plus-mainboard.jpg)](hardware-images/f135plus-mainboard.jpg){ target=_blank rel=noopener }

## The board number

Silkscreened along the bottom edge. This is the marking to check before
reflashing a controller, because the OEM images are tied to it: `125430A`,
`125430B` and `125430C` take hardware versions `03`, `04` and `05`
respectively, and the base F-135's `125039A` takes `02`. Putting a Plus image
on a base board is the case the OEM readme warns about in capitals. See
[per-unit data and safety](../per-unit-data-and-safety.md#recovery).

[![PCB #125430 REV C silkscreened on the board's bottom edge](hardware-images/f135plus-board-number.jpg)](hardware-images/f135plus-board-number.jpg){ target=_blank rel=noopener }

## The USB bridge

`U6`, a Cypress **CY7C68013A-128AXC**: the EZ-USB FX2LP in the 128-pin
package, date code `0801`. It sits on the right of the board, below and right
of the FPGA, with its crystal alongside. This is the bridge everything the
host does passes through, described in
[USB identity and firmware](../usb-identity-and-firmware.md).

[![The Cypress CY7C68013A at U6](hardware-images/f135plus-fx2-u6.jpg)](hardware-images/f135plus-fx2-u6.jpg){ target=_blank rel=noopener }

## The two I2C EEPROMs

`U10` and `U13`, above the FPGA near the top right, both marked
`24LC64I / SN 0614 / 1KS`. A 24LC64 is 8192 bytes. These are very likely the
chips answering at `0x51` and `0x52`, though a photograph cannot say which
designator carries which address, and the strapping that decides it is not
readable here. The consequence for anyone archiving a scanner is on the
[per-unit data and safety](../per-unit-data-and-safety.md) page: if the
capacity is right, only a small part of either chip has ever been read.

The round dot on each package marks pin 1, and the address is set by strapping
pins 1, 2 and 3. Traces from each chip run to the decoupling capacitor beside
it, `C19` for `U10` and `C25` for `U13`, and the two are wired differently,
which is what two addresses on one bus requires. Which is which has not been
worked out; it would take a continuity check rather than a photograph, and
nothing in the software depends on the answer.

[![The 24LC64 EEPROMs at U10 and U13](hardware-images/f135plus-eeproms-u10-u13.jpg)](hardware-images/f135plus-eeproms-u10-u13.jpg){ target=_blank rel=noopener }

## Driving the light

Five Allegro serial-input constant-current LED drivers sit on the main board,
not on the light board: `A6277ELWT` at `U8`, `U25`, `U26` and `U29`, and an
`A6275ELWT` at `U27`. So the illuminant is driven from here, through the
connector, rather than by the light board's own controller.

[![Allegro A6277 LED drivers at U8 and U25](hardware-images/f135plus-led-drivers-u8-u25.jpg)](hardware-images/f135plus-led-drivers-u8-u25.jpg){ target=_blank rel=noopener }

Below them are **four `X9015U` digitally controlled potentiometers** at `U20`,
`U21`, `U22` and `U23`, each with a `1001` resistor alongside. `U23` is the
leftmost and sits rotated a quarter turn from the other three, so its marking
reads horizontally where theirs read vertically. Four of them,
on a scanner with four light channels, is a coincidence worth writing down: the
OEM keeps `Current_R`, `Current_G`, `Current_B` and `Current_Ir` per resolution
base and film mode, and a constant-current driver of this family sets its
output from an external resistance. A digital pot in that position would be how
a commanded current becomes an actual one.

That is a reading of the layout, not a traced circuit. Nothing here has been
followed with a meter, the pots could as easily trim the A/D rather than the
LEDs, and the count could be coincidence. [INFERRED, and weakly: from the part
functions and the channel count only.]

[![Allegro drivers and four X9015U digital potentiometers](hardware-images/f135plus-led-drivers-digipots.jpg)](hardware-images/f135plus-led-drivers-digipots.jpg){ target=_blank rel=noopener }

### The FPGA holds nothing when it is off

Spartan-IIE is SRAM-based, so `U18` has to be given its bitstream every time
the scanner powers up, exactly as the FX2 is given `Pakon7.hex`. There is no
configuration PROM beside it, and the FX2 image is far too small to contain a
150K-gate bitstream, so the configuration arrives from somewhere else. The OEM
package carries a "CCD FPGA file" alongside its controller images.

The CCD module has a second FPGA, a Spartan-II at `U13`, with a part beside
it that is probably its configuration PROM (see
[the CCD module](#the-ccd-module)). The name "CCD FPGA file" fits `U13` as
well as `U18`. Which FPGA the file configures is not known. [INFERRED]

The consequence for the rest of the reference: the scan-window and gain
registers described in [calibration](../calibration.md) are registers in logic
the **host itself loads**, not fixed silicon. Whatever those banks mean is a
property of the bitstream in use.

## Power

`U15` is an `LP3965ES-2.5` and `U17` an `LP3964ES-1.8`, National low-dropout
regulators supplying the 2.5 V and 1.8 V rails the FPGA and memory need.

[![LP3965 and LP3964 regulators at U15 and U17](hardware-images/f135plus-regulators.jpg)](hardware-images/f135plus-regulators.jpg){ target=_blank rel=noopener }

## Also identified

Read off the same board, without a photograph good enough to reproduce here:

| Designator | Part | What it is |
|---|---|---|
| `U39` | LMD18200T | National 3A/55V H-bridge, the transport motor driver |
| `U9` | Micron `MT46V16M16P-75 F` | 256 Mbit DDR SDRAM, date code `0708` |
| `U5` | IDT `71V124 SA12YG` | 1 Mbit SRAM, date code `H0805P` |
| `U18` | Xilinx `XC2S150E`, `FTG256`, speed `7C/6I` | Spartan-IIE FPGA, 150K system gates, 256-ball BGA. The scan-window and gain register banks live behind it |
| `U34`, `U11` | `125506A`, `125507A`, both dated `2208` | 44-pin QFPs whose Pakon number is printed on a **white label stuck to the package**, not moulded or laser-marked into it, which is why neither carries a manufacturer logo. The original marking is probably underneath. `U11` has a second line whose lower edge is just visible and could not be read |
| `D13` | `B340LA` | Schottky rectifier |

Marks that have been read but not identified, in case someone recognises one:

| Designator | Mark | Note |
|---|---|---|
| `U14` | `LTBBW e3` | Linear Tech logo. A top-mark code rather than a part number, so decodable from LTC's marking list by anyone who has it. Nothing else is printed on the package |
| `U33` | `JM83AB` over `SOOO2VB` | National logo, 16-pin. The second line is where a part number belongs but does not resemble one, so this may be house-marked like `U34` and `U11`. Read as letter `O` rather than zero, though the two are hard to tell apart on a chip mark |
| `U16` | `CJAB 2995M` | National logo, 8-pin, beside the DDR |
| (bottom right) | `X30` over `UF400` | a vertical part, logo like two overlapping Vs |

`JM83AF` on the `U39` motor driver and `JM83AB` on `U33` share a prefix, so
that field is a National lot code rather than part of either part number.

## The CCD module

The silkscreen reads `F135 CCD Module`, `(C) Copyright 2003 Pakon, Inc`,
`Made in USA` and `PCB:125451 RevA`. A label reads `2F9518`, `Rev A4` and
`0931`. A second label carries a barcode and `SSVYK6`. [CONFIRMED] on this
unit. `0931` is probably a date code, 2009 week 31. [INFERRED] from the
format.

The photographs show the side of the board away from the CCD chip, with the
board in the scanner. The leads of the CCD chip come through the middle of
the board in two rows.

[![The CCD module of an F-135+, from the side away from the CCD chip](hardware-images/f135plus-ccd-module.jpg)](hardware-images/f135plus-ccd-module.jpg){ target=_blank rel=noopener }

| Designator | Marks | What it is |
|---|---|---|
| `U1` | Analog Devices logo, `AD9826K`, `#0809`, `1388111.1` | Analog Devices AD9826, a 16-bit analog front end for CCD sensors, with three channels. Each channel has correlated double sampling, a programmable gain amplifier and an offset DAC. Date code `0809` |
| `U13` | Xilinx logo, `SPARTAN`, `XC2S30`, `VQG100AMS0705`, `D3062437A`, `5C` | Xilinx Spartan-II FPGA, 30K system gates, 100-pin quad flat package, speed grade 5, commercial temperature range |
| `U12` | white label `125266C`, `0824` | A 20-pin package with a Pakon part number on a label stuck to it, as on `U34` and `U11` of the main board |
| `JP1` | none | A 2 × 7 pin header beside `U12` and `U13` |
| `U3`, `U4` | Fairchild logo, `74ACTQ244`, `PJ7AA` | Octal buffers with three-state outputs |
| `U5`, `U6` | Fairchild logo, `74ACTQ574`, `PJ7AA` | Octal D flip-flops with three-state outputs, beside the ribbon cable connector |
| `U8`, `U9`, `U10`, `U11` | Linear Technology logo, `1763`, `17635`, `176333`, `176325` | Linear Technology LT1763 low-noise regulators |
| `U7` | not legible in the photographs | A crystal oscillator in a metal case |
| `LED1` to `LED4` | none | Four small surface-mount LEDs |

[CONFIRMED] the marks, read from the photographs. The functions are
[DOCUMENTED] from the manufacturers' part numbers.

The suffixes on `U8` to `U11` probably give the output voltages: adjustable,
5 V, 3.3 V and 2.5 V. [INFERRED] from the top marks. `U12` is probably the
configuration PROM of `U13`, and `JP1` the header that programs them.
[INFERRED] from the positions of the parts. `U1` is probably the part that
the OEM programs with the CCD gain and offset before a scan (see
[calibration](../calibration.md)). [INFERRED] from the part's function.

The ribbon cable to the main board carries a label that starts `JP-2 SIDE`.
The rest of the label was not legible. [CONFIRMED] on this unit.

[![U1, the AD9826 analog front end, and the regulators U8 and U9](hardware-images/f135plus-ccd-module-ad9826-u1.jpg)](hardware-images/f135plus-ccd-module-ad9826-u1.jpg){ target=_blank rel=noopener }

[![U13, the Spartan-II FPGA, the buffers U3 and U4, and the regulators U10 and U11](hardware-images/f135plus-ccd-module-fpga-u13.jpg)](hardware-images/f135plus-ccd-module-fpga-u13.jpg){ target=_blank rel=noopener }

[![The flip-flops U5 and U6 and the ribbon cable connector](hardware-images/f135plus-ccd-module-connector.jpg)](hardware-images/f135plus-ccd-module-connector.jpg){ target=_blank rel=noopener }

The February 2006 manual lists the CCD board as part number `125038` and the
CCD chip as part number `123528`. [DOCUMENTED] That manual covers the base
F-135. Whether `125038` is the same module as the `2F9518` in this F-135+ is
not known.

## The light board

A label on the board reads `2F9520A`, `Rev A4` and `0930`. A second label
carries a barcode and `SSVY32`. [CONFIRMED] on this unit. `0930` is probably
a date code, 2009 week 30. [INFERRED] from the format.

The board has ten LEDs, inside a circle about 30 mm across. A white plastic
ring, held by two screws, surrounds them. [CONFIRMED] on this unit.

| Row | LEDs | Colour |
|---|---|---|
| 1 | `D1`, a power LED under a clear dome | blue |
| 1 | `D2`, a power LED under a clear dome | green |
| 2 | four 5 mm LEDs with purple-tinted lenses, in two pairs | infrared |
| 3 | four 5 mm LEDs with clear lenses, in two pairs | red |

The rows are numbered from the edge of the board where `D1` and `D2` sit.

[CONFIRMED] on this unit. The blue, green and red LEDs were seen lit. The
infrared LEDs were identified with only the infrared channel driven, at
current 6 and duty 400 of 599. The four LEDs of row 2 then showed a faint
glow on a phone camera and on a laptop webcam. The eye saw no light. The
glow stopped when the drive stopped.

[![The F-135+ light board, with each LED labelled](hardware-images/f135plus-light-board-annotated.jpg)](hardware-images/f135plus-light-board-annotated.jpg){ target=_blank rel=noopener }

[![The LEDs of the F-135+ light board, with the blue, green and red LEDs lit](hardware-images/f135plus-light-board-lit.jpg)](hardware-images/f135plus-light-board-lit.jpg){ target=_blank rel=noopener }

The red and infrared LEDs point outwards, away from the centre of the ring.
With the scanner assembled, a white cylinder on the film transport sits over
the LEDs. The light leaves the cylinder through a slit in its side.
[CONFIRMED] on this unit. The cylinder probably mixes the light of the
separate LEDs. [INFERRED]

The spectra of the red, green and blue LEDs are in
[light spectra](light-spectra.md).

The board also carries `D11`, a diode near the connector, `V1` and `C1`. A
part of the scanner covers the lower edge of the board in the photographs.

## The motor and its encoder

The owner of the unit read the marks off the parts. The parts were not
photographed.

| Part | Marks | What it is |
|---|---|---|
| Motor | `Globe Motors`, `415A836 12 VDC`, Pakon part number `12488`, date code `0845`, serial number `4946` | A 12 V DC motor made by Globe Motors |
| Encoder, the black plastic part at the end of the motor that takes the cable | `HEDS-5505 F04`, `0822 A` | An Avago (formerly Agilent and HP) HEDS-5500 series optical encoder |

[CONFIRMED] on this unit: the marks. The motor serial number belongs to the
motor, not to the scanner.

In the HEDS-5500 ordering code, `F` is 256 cycles per revolution on two
channels, and `04` is a 5/32 inch shaft. [DOCUMENTED] from the Avago
HEDS-55xx/56xx datasheet ordering table, as read from a copy at
[Digi-Key](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/2988/HEDM-55xx,560x,%20HEDS-55xx,56xx.pdf).
Two quadrature channels at 256 cycles give 1024 counts per revolution of the
motor shaft.

The motor is a brushed DC motor with a feedback encoder, not a stepper motor.
The motor driver at `U39` is an H-bridge, which drives a brushed DC motor.
[INFERRED] from the parts. The date codes `0822` and `0845` are probably
year and week, 2008 weeks 22 and 45. [INFERRED] from the format, which
matches the dated parts on the main board.

## Contributing

Photographs of anything under [what is missing](#what-is-missing) would be
welcome, the CCD board most of all.

Photographs here are by Ali Bosworth
([alibosworth](https://github.com/alibosworth)) and carry the same CC BY 4.0
licence as the rest of the reference. Contributed photographs need to be
compatible with that.
