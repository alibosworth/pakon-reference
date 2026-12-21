# Backlight spectra

The emission spectra on this page are from the backlight of one Pakon
F-135+, serial 16402. They were measured on 20 December 2026. If you can
contribute data from other units, please get in touch or
[open a pull request](https://github.com/alibosworth/pakon-reference/pulls).

The light board holds one blue power LED, one green power LED, four 5 mm red
LEDs and four 5 mm infrared LEDs. [CONFIRMED] on serial 16402. For more
information and photographs, see
[the light board](hardware-images.md#the-light-board) on the hardware
photographs page.

## The LEDs

| LED | Peak wavelength | Half-peak band (FWHM) | Centroid |
|---|---|---|---|
| Red | 673 nm | 660.6 nm to 685.7 nm (25.1 nm wide) | 672.1 nm |
| Green | 523 nm | 506.9 nm to 541.5 nm (34.6 nm wide) | 527.3 nm |
| Blue | 457 nm | 445.3 nm to 468.3 nm (23.1 nm wide) | 459.2 nm |

The full spectral power distribution (SPD) for each narrowband RGB LED is in
[`f135plus-16402-leds.csv`](light-spectra/f135plus-16402-leds.csv) (see
[Data](#data)).

![Normalised emission spectra of the Pakon F-135+ serial 16402 blue, green and red LEDs](light-spectra/f135plus-16402-leds.svg)

[CONFIRMED] on serial 16402. Each value is from the mean of three readings,
with the baseline subtracted. At each wavelength, the three readings of an
LED agree to within 0.3% of the peak.

The green LED was also read at 5% of its calibrated duty. The peak did not
change. The centroid moved by 0.2 nm, and the width by 0.3 nm. The total
output at 100% was 20.6 times the total output at 5%, and the peak was 20.5
times higher. The ratio of the duties was 20.6.
[CONFIRMED] on this unit. So the output of the green LED is proportional
to its duty. [INFERRED] from two duties.

The infrared LEDs were not measured. Their light is outside the range of
the meter.

### Method

The spectral data for this unit (serial 16402) was collected with an X-Rite
ColorMunki Photo spectrophotometer, read with ArgyllCMS 3.5.0 `spotread` in
emissive mode. It reads from 380 nm to 730 nm
[in 3.3 nm steps](https://www.argyllcms.com/doc/instruments.html).
The same instrument was later sold as the X-Rite i1Studio, and then as the
Calibrite ColorChecker Studio.

The meter reports 10 nm steps on its own. The high-resolution mode of
ArgyllCMS, used here, reports 3.3 nm steps. The optical bandwidth of the
meter is not published. Each width in the tables includes it, so the true
width of a light source is the same or narrower. [INFERRED]

The film transport was removed, so the white cylinder did not cover the
LEDs. A sheet of milky acrylic, 4.6 mm thick, rested about 16.5 mm above the
light board.
The meter rested on the sheet and was not moved between readings.

Each LED was lit alone by a light hold in a development branch of
[open-pakon](https://github.com/jorshhh/open-pakon). The hold set the current and the duty below, with the motor
stopped. The currents and the 100% duties are this unit's values from an
open-pakon light calibration earlier the same day.

| LED | Current | Calibrated duty | Duty read, as a share of the calibrated duty |
|---|---|---|---|
| Red | 3 | 469 | 23 (5%) |
| Green | 7 | 392 | 392 (100%) and 19 (5%) |
| Blue | 6 | 138 | 6 (5%) |

Each duty is a count out of a period of 982.

The red LED saturated the meter at 25% of its duty. The baseline is a
reading with the scanner on and no LED lit. Its largest value was 0.0005, against peaks of
1.4 to 57.

The acrylic does not pass all wavelengths equally. Its transmission was
measured separately against a light panel. Across the band of each LED it
changes by less than 0.08. Dividing a spectrum by the transmission changes
its width by less than 0.1 nm and moves its centroid by less than 0.3 nm.
The peak stays at the same step, except for green at 5%, where it moves one
step across the flat top of the band. So the acrylic does not change the
values in the table by more than 0.3 nm. [CONFIRMED] by calculation.

The acrylic passes about 0.6 of the light at the blue LED's wavelengths and
about 0.73 at the red LED's. Each LED was also read at a different current
and duty. So the readings do not show how bright the LEDs are compared with
each other.

### Data

[`f135plus-16402-leds.csv`](light-spectra/f135plus-16402-leds.csv) holds
every reading as `spotread` reported it, with the baseline in its own
column. Nothing is subtracted. The values are relative. The meter rested on
the acrylic, not at a calibrated distance, so they are not an absolute
measure of the light.
