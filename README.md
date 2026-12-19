# N4B: Stand-alone Portable QO-100 Transceiver

**English** | [Türkçe](README.tr.md)

N4B is a portable QO-100 (Es'hail-2) ground station that needs no PC. Its parts:

- an **ESP32-S3** board, which is the transceiver itself;
- an **ADF4351** synthesiser as the local oscillator (an ADF4360 is planned, see [Status](#status-and-open-work));
- an **up-converter** that moves the LNB's output, 739 MHz from a standard TV LNB or any other IF, to 2.4 GHz.

The ESP32-S3 receives and transmits on 2.4 GHz with its own Wi-Fi radio. It transmits **USB, LSB, CW, AM and FM** straight on
the QO-100 uplink (2400.050–2400.300 MHz). It hears the downlink (10489.550–10489.800 MHz) after the LNB and the up-converter.
A 2.8" TFT with a waterfall, an encoder, buttons and a microphone make the front panel. Everything boots from the flash, so the
station can run from one battery, carried by hand or as a manpack.

N4B follows **N3B**, the RP2040-based QO-100 SDR transceiver of the same author: N4B uses its front panel and its 739 MHz receive
idea. Its firmware began as **ESP32-RTX-SA**, the stand-alone 13 cm all-mode transceiver. This repository starts from
ESP32-RTX-SA's `feature/adf4351-lo` branch (December 2026) as a fresh history; the earlier history stays in that repository.

> **Built on:**
> - **[ESP32-RTX-SA](https://github.com/barisdinc/ESP32-RTX-SA)**: the firmware this project grew from (receiver, transmitter,
>   front panel, settings, the ADF4351 control). Its commits up to the split are there.
> - **N3B**: [hardware](https://github.com/barisdinc/N3B_SDR_Transceiver_HW), [firmware](https://github.com/barisdinc/N3B_SDR_Transceiver_FW),
>   [V2](https://github.com/barisdinc/N3B_SDR_VUSHF_Transceiver_V2): the portable QO-100 SDR transceiver that receives the
>   LNB's 739 MHz and transmits on 2.4 GHz; its ILI9341 front panel and 20-pin header J1 are used here.
> - **[esp32-sdr-trx](https://github.com/jochenhammes/esp32-sdr-trx)** by Jochen Hammes ([@jochenhammes](https://github.com/jochenhammes)):
>   the research that turns the ESP32-S3's Wi-Fi radio into a transmitter and receiver (polar modulation of the PHY test tone,
>   the gain curve, the SSB modulator, the thermal drift model; 0BSD). It builds on **[eSpDR](https://github.com/h0m3us3r/eSpDR)**
>   by h0m3us3r (radio bring-up, LO tuning).
>
> See [NOTICE](NOTICE) for which file comes from where.

## Part of the yATOLYE QO-100 work

N4B is the latest in the **yATOLYE** group's series of projects that make QO-100 easy to reach:

- [QO-100_UpConverter](https://github.com/barisdinc/QO-100_UpConverter): a 28 / 144 MHz to 2.4 GHz up-converter for HF / VHF transceivers
- [ARDUINO-ADF4351-QO-100](https://github.com/barisdinc/ARDUINO-ADF4351-QO-100): an Arduino driving an ADF4351 as a QO-100 converter's LO
- [QO100-Partable](https://github.com/barisdinc/QO100-Partable): the design ideas of a portable QO-100 station. No PC; GPS
  reference input; beacon tracking against LNB and LO drift; external PA / RX-TX control; handheld or manpack for emergency use
- [N3B](https://github.com/barisdinc/N3B_SDR_Transceiver_HW) ([firmware](https://github.com/barisdinc/N3B_SDR_Transceiver_FW),
  [V2](https://github.com/barisdinc/N3B_SDR_VUSHF_Transceiver_V2)): a V/U/SHF and QO-100 SDR transceiver on a Raspberry Pi Pico.
  It is based on Arjan te Marvelde's [uSDR-pico](https://github.com/ArjanteMarvelde/uSDR-pico/), itself after Guido's uSDX,
  with Analog Devices IQ modulator and demodulator chips in place of the Tayloe detector
- [ESP32-RTX-SA](https://github.com/barisdinc/ESP32-RTX-SA): the stand-alone 13 cm ESP32-S3 transceiver N4B grew from
- [ESP32-DATV-SA](https://github.com/barisdinc/ESP32-DATV-SA): a stand-alone DVB-S2 (DATV) transmitter on an ESP32-C3; the model for the front panel's controls

> [!IMPORTANT]
> **Transmitting needs an amateur radio licence** that covers the frequency, the mode and your call sign.
>
> **The ESP32's output** is about **100 mW** at 2.4 GHz. To reach the satellite it still needs a filtered PA and a dish with a 2.4 GHz feed.
>
> **The receiver is a Wi-Fi front end:** expect Wi-Fi-class sensitivity. The LNB and the up-converter supply the gain in front of it.

## The station

![N4B portable QO-100 station](docs/images/qo100-station.svg)

```
            downlink 10489.5-10490 MHz                                        uplink 2400.05-2400.3 MHz
 dish --- LNB (LO 9750 MHz) --- 739.5-740 MHz IF --- up-converter --- 2400-2400.5 MHz ---+
           ^ DC 13/18 V on the coax (bias-T)          MAX2671 + ADF4351 LO (1660.5 MHz)  |
                                                     + 2.4 GHz band-pass               RF switch (GPIO 12)
                                                                                         |
                                         helix feed --- PA (+ band-pass) ------------- ESP32-S3 RF port
                                                                                         |
                                     ILI9341 TFT, encoder, K1 K2 K3, PTT, paddle, MAX9814 mic, PWM audio
```

**Receive.** A standard universal LNB in its low band (LO 9750 MHz, 13 V on the coax, no 22 kHz tone) puts the narrowband
downlink at 739.5–740 MHz. The up-converter mixes it with the ADF4351's LO, **1660.5 MHz**, to 2400.0–2400.5 MHz. A band-pass
filter after the mixer keeps that and removes the LO and the lower product (LO − IF, about 921 MHz). The ESP32-S3 receives it
in **QO-100 mode**. The total conversion is 9750 − 1660.5 = **8089.5 MHz**, the same as the transponder's
(10489.5 − 2400), so the screen shows the real downlink frequency and the dial is also the uplink frequency.

**Other LNBs.** For any LNB local oscillator, choose the ADF4351 frequency so that the sum stays 8089.5 MHz:

| LNB LO | IF of the beacon (10489.75 MHz) | ADF4351 LO = LNB LO − 8089.5 MHz |
|---|---|---|
| 9750 MHz (universal, low band) | 739.75 MHz | **1660.5 MHz** (the default) |
| 9739 MHz (some PLL LNBs) | 750.75 MHz | 1649.5 MHz |
| 10000 MHz | 489.75 MHz | 1910.5 MHz |
| 10600 MHz (high band) | none: the downlink is below the LO | - |

The LO is set on the panel (LO field → LO setup: frequency, output power, reference) and kept in the flash. The residual error
of the LNB's crystal is taken up by the **RX** offset. The ADF4351's 35 MHz–4.4 GHz range also allows other IF plans. An LNB
whose crystal was replaced to put its LO at 8089.5 MHz (25 MHz × 390 → 20.742 MHz × 390) needs no up-converter at all.

**Transmit.** The ESP32-S3 transmits on the dial (2400.xxx MHz) through the RF switch to a PA, for example a Skyworks
(SKY) PA module and, as a final stage, a Wi-Fi booster. Put a 2.4 GHz band-pass filter after the last stage, and check that
boosters made for short bursts survive continuous SSB / CW duty. GPIO 12 is **high while transmitting, low while receiving**:
it drives the RF switch, the PA and LNA enables or a sequencer. Give it a 10 kΩ pull-down so that it starts in RX.

**Hearing yourself.** The satellite is geostationary at 25.9° E, so the dish stays fixed. Your own signal comes back
about a quarter of a second later. With one RF port the ESP32 cannot receive while it transmits, so you hear the return
once PTT is released. The board switches from TX back to RX in about 21 ms.

**The up-converter's parts.** The mixer is a **MAX2671** (Maxim) up-converter mixer: the LNB's IF and the ADF4351's LO go in,
the 2.4 GHz product comes out. **MAX2650** low-noise amplifiers (Maxim) are the LNA stages that make up for the mixer's loss
and the cable's. Around them: a bias-T that feeds the LNB, the IF filter and the 2.4 GHz band-pass. The schematic is not part
of this repository yet.

## Features

| | |
|---|---|
| QO-100 | uplink straight from the ESP32-S3 (2400.050–2400.300 MHz); downlink through LNB → up-converter → 2.4 GHz, the screen showing the real downlink frequency (dial + 8089.5 MHz) |
| Local oscillator | ADF4351 (35 MHz–4.4 GHz), 1660.5 MHz by default for a 9750 MHz LNB; frequency, output power and reference set on the panel; lock shown on the screen and re-locked by itself |
| Band | 2320.000–2450.000 MHz, 10 Hz steps: the 13 cm band (2300–2450 MHz) from where the transmitter reaches |
| Modes | CW (PTT as a straight key), CW-P (iambic paddle), USB, LSB, AM, FM (narrow, ±2.5 kHz) |
| Power | about 100 mW at 2.4 GHz, always the full level of the chip; an attenuator or the amplifier sets the power (see Known limitations) |
| CW | 5–40 WPM, 5 ms rise and fall; CW-P: iambic A keyer with an element memory on GPIO 10 (dot) and 11 (dash) |
| TX equaliser | LOW (shelf at 500 Hz), MID (peak at 1.2 kHz), HIGH (shelf at 2 kHz), levels 1–10: 5 is flat, 3 dB a step (−12 to +15 dB) |
| Display | **ILI9341 2.8" 320×240 SPI TFT** (the default; ILI9488 4" 480×320 with `make SCREEN=ili9488`), or a 128×64 OLED, **SH1106 (1.3") or SSD1306 (0.96")** (`make SCREEN=oled`, `OLED_SH1106`; found at I2C address 0x3C or 0x3D); see [ILI9341 display](#ili9341-display) |
| Controls | EC11 encoder with push button, K1 K2 K3, PTT, a CW paddle (optional); operated like [ESP32-DATV-SA](https://github.com/barisdinc/ESP32-DATV-SA) |
| Settings | frequency, mode, WPM, equaliser, crystal drift correction (X), QO-100 mode, its offsets and the volume are kept in the flash |
| Offsets | RX and TX of ±999.99 kHz from the dial, in every mode |
| QO-100 | the screen shows the downlink (dial + 8089.5 MHz); PTT transmits in the selected mode as usual |
| Frequency stability | the thermal drift correction of esp32-sdr-trx (on-chip temperature sensor and a crystal model), switched off on the panel (X) for a GPSDO reference; a crystal offset is set at build time |
| Receiver | USB, LSB, CW, AM, FM (only USB checked on the air); 250 ksps IQ, LO 50 kHz below the dial, AGC, PWM audio on GPIO 18 |
| RX/TX | GPIO 12 high while transmitting, for an external LNA and PA; the RGB LED green in RX, red in TX |
| Host | none. The image boots from the flash; USB is needed only to write the image |

## Block diagram

![Block diagram](docs/images/block-diagram.svg)

The firmware runs bare-metal on core 0 as one loop that runs every 25 µs (40 kHz). Each pass:
- reads the encoder and buttons and advances the display by a few I2C bits;
- every fifth pass (8 kHz) takes a microphone sample through the band-pass filter (300–2700 Hz) and the AGC;
- computes the next carrier update: a gain code, plus a frequency offset that goes into the low byte of the RF PLL's
  sigma-delta word.

In SSB this polar modulation uses the analytic signal of a 31-tap Hilbert transformer. AM changes only the level, FM only the
frequency, and CW switches the carrier with ramps. Each pass takes at most 21 µs of its 25 µs budget, display included, as measured
with an instrumented build.

## Parts

| Part | Notes |
|---|---|
| ESP32-S3 dev board | ESP32-S3-DevKitC-1 or a compatible board with a WROOM-1 module (PCB antenna) or WROOM-1U (u.FL) |
| TFT 320×240, SPI | 2.8" **ILI9341** module (VCC GND CS RESET DC SDI SCK LED SDO), as in the N3B front panel; the touch controller, if there is one, is not used |
| or OLED 128×64, I2C | 1.3" **SH1106** or 0.96" **SSD1306**, 4 pins (GND VCC SCL SDA); the modules have their own pull-ups (`make SCREEN=oled`) |
| Rotary encoder | EC11 or a KY-040 module (CLK DT SW); 4 transitions per detent (`ENC_TRANSITIONS` in `panel.c` for others) |
| 4 push buttons | K1, K2, K3, PTT, each to GND |
| CW paddle (optional) | dot and dash contacts to GND, for CW-P |
| Up-converter | **MAX2671** mixer, **MAX2650** LNA stages, **ADF4351** LO (EVAL board, 25 MHz reference), bias-T for the LNB, 2.4 GHz band-pass (see [The station](#the-station)) |
| Microphone module | **MAX9814** (with AGC) or MAX4466 at 3.3 V; a bare electret is far too weak for the ADC |

## Wiring

![Wiring](docs/images/wiring.svg)

| ESP32-S3 GPIO | Connects to | |
|---|---|---|
| 3V3 / GND | VCC / GND of the display, encoder and microphone; the TFT's LED (backlight) to 3V3 | the other side of every button goes to GND |
| **8** | TFT **SDI** (MOSI) / OLED **SDA** | TFT: SPI at 6.7 MHz; OLED: bit-banged I2C |
| **9** | TFT **SCK** / OLED **SCL** | |
| **13** | TFT **DC** (RS) | data / command |
| **14** | TFT **RESET** | |
| **21** | TFT **CS** | low during each transfer |
| **5** | encoder **DT** (B) | swap 5 and 6 if it turns the wrong way |
| **6** | encoder **CLK** (A) | |
| **7** | encoder **SW** (push) | = K3 |
| **15** | **K2** | previous field / cursor left; hold: cancel |
| **16** | **K3** | edit / confirm (saves) |
| **17** | **K1** | next field / cursor right |
| **4** | **PTT** | transmit while held |
| **10** | paddle **dot** | CW-P |
| **11** | paddle **dash** | CW-P |
| **12** | **RX/TX** out | high while transmitting, low while receiving: switches an external LNA and PA (or a sequencer) |
| 48 and 38 | RGB LED | the board's own WS2812: green while receiving, red while transmitting (v1.0 boards and most copies use 48, v1.1 uses 38; both are driven) |
| **1** | microphone **OUT** | ADC1 channel 0, 0 to 3.1 V |
| **39** | ADF4351 **CLK** | the synthesiser, written at start-up (bit-banged) |
| **40** | ADF4351 **DATA** | |
| **41** | ADF4351 **LE** | |
| **42** | ADF4351 **CE** | high: chip on (or tie CE to 3V3 on the board) |
| **2** | ADF4351 **MUX** | its digital lock detect: low for 10 ms, and the synthesiser is written again (then not before 1 s) |
| **18** | audio **out** | PWM, 156 kHz carrier: two RC low-pass stages (1 kΩ + 100 nF, then 10 kΩ + 10 nF) and a small amplifier to a speaker or headphones; with a single stage a class D amplifier (PAM8403) whistles, its switching beating with the carrier |

**ADF4351.** An ADF4351 EVAL board with its own 25 MHz reference makes 1660.5 MHz on RFOUT A at −4 dBm by default (the VCO at
3321 MHz divided by 2; INT 132, FRAC 21, MOD 25, the output muted until it locks). It is powered from its own input; the
grounds are joined. The LO field opens the LO setup (ILI9341): frequency, output power (−4, −1, +2, +5 dBm) and reference
(10 to 100 MHz), saved with the settings; `adf_plan()` in `firmware/src/main.c` makes the registers from them. While receiving, a lost lock stops the
run for the 0.4 ms the writing takes; the receiver then starts again. The board's lock LED shows the same lock detect.

All inputs use the internal pull-ups and are active low. GPIO 12 floats for a few milliseconds after a reset: give the
LNA / PA switch a 10 kΩ pull-down so that it starts in RX. GPIO 0, 3, 45 and 46 (strapping pins), 19 and 20 (USB) and 26–37
(flash, PSRAM) are not used. Pins are `#define`s in `firmware/src/panel.h` and `main.c`.

## ILI9341 display

![ILI9341 screens](docs/images/ili9341-screens.png)

<sub>Rendered on a PC by the firmware's own drawing code (`panel.c`, `tft.c` and the pictures of `ui.bin`, the ILI9341
emulated); the signals in the waterfall are simulated. Left: receiving in QO-100 mode, the needle at S8, the beacon, a voice
at the dial and a CW signal below it. Middle: a frequency digit being edited (amber). Right: the LO setup of the ADF4351.</sub>

A 2.8" 320×240 module with an ILI9341 controller on SPI, the one in the N3B V/U/SHF & QO100 transceiver's front panel:

| Area | Shows |
|---|---|
| top left | an analog S meter lit from behind; its needle follows the receiver's AGC level with a little mass, as a real meter's |
| panel, first row | **VFO A**, the mode (USB, CW, ...), the S reading, **RX** on green or **TX** on red |
| second row | **WPM** (CW-P only), **SPAN**, **LVL**, **VOL** |
| frequency | the MHz turned on its side at the left (read upwards; `10489` in QO-100 mode), the kHz and 10 Hz in large LED digits (`777.00`) |
| fourth row | **QO-100 / QO OFF**, **X ON / X OFF**, **EQ**, **LO** (green: the ADF4351 is locked) |
| bottom | **RIT** and **XIT**: the receive and transmit offsets in kHz, lit when not zero |
| right | the waterfall and, at the edge, the spectrum |

A selected field has an amber line under it; while it is edited it turns amber (the frequency, the offsets and the LO
frequency: only the digit under the cursor). **EQ** and **LO** open their screens over the panel: the equaliser (**LOW**,
**MID**, **HIGH**, each with a bar of ten segments) and the LO setup (**FREQ**, **POWER**, **REF**). K3 on the screen's
title, or K2 held, returns to the main screen.

**Waterfall and spectrum.** The right of the screen shows the received band around the dial, the frequency running down
(the lowest at the top, the dial in the middle on a line): a waterfall whose newest line enters at the right and moves left,
and beside it the spectrum of that line, bars from the waterfall's side with a pale yellow trace along their ends. **SPAN**
chooses the width: 5, 10, 25 or 50 kHz (the default); **LVL** (1–9, 5 by default) moves the colour scale 3 dB a step, a higher
level showing weaker signals. The scale spans 36 dB above a noise floor it follows. Both take effect at once and are not
saved. The work is on core 1, between the capture's polls (`firmware/src/spectrum.c`): the 250 ksps IQ is shifted so the
dial is at 0 Hz, halved 2 to 5 times by half-band filters, and taken through a 256-point FFT with a Hann window; the power is
averaged over the blocks made while the screen draws the line before (30 a second at 5 kHz, 170 at 50 kHz). About 8 lines a
second reach the screen. Core 0 only draws: the controller's vertical scroll moves the waterfall, so a new line is one column
of pixels. After a retune the first line only finds the noise floor and is not shown.

**Wiring** (module → ESP32-S3): SDI (MOSI) → GPIO 8, SCK → 9, DC/RS → 13, RESET → 14, CS → 21, LED → 3V3, VCC → 3V3 (or 5 V
if the module has its own regulator), GND → GND. SDO (MISO) and the touch pins (T_*) stay open. These are the OLED's two pins
plus three: the encoder, buttons, PTT, paddle and microphone stay where they are. On the N3B front panel's 20-pin header J1:
pin 1 DC, 2 CS, 3 MOSI, 4 SCK, 5 RESET, 6 +5 V (display and backlight), 18–20 GND; 11–13 K2, K3, K1 (GPIO 15, 16, 17), 14–16
encoder B, A, push (GPIO 5, 6, 7), 17 PTT (GPIO 4). Pin 8 carries +12 V: leave it, and 7, 9 and 10, unconnected.

**How it is drawn.** A frame buffer does not fit in the ESP32-S3's RAM. The look (the meter, the panel, the LED digits, the
badges and the fonts) is drawn on the PC by `firmware/tools/ui/uigen.c` into `ui.bin`, which `make flash` writes at 0x150000.
The firmware (`firmware/src/tft.c`) sends only a box that changed, in RGB565, reading its picture from the flash in runs of
21 pixels while the main loop goes on. The needle is computed over the meter's background row by row, and the waterfall
moves with the controller's vertical scroll, so a new line is one column. The SPI clock is 6.7 MHz (80 MHz / 12): the module
on the N3B panel, through its header and wires, worked up to 8 MHz and lost commands at 10 MHz. While receiving, the screen
gets a step only every 8 ticks (`TFT_RX_TICKS`), because core 0 has about 1 % to spare. CS goes high between transfers, so
a glitch on the clock line cannot shift the bytes for good.

**If the picture is wrong** (in `firmware/src/tft.c`):
- upside down: `MADCTL` 0xE8 → 0x28;
- red and blue swapped: `MADCTL` 0xE8 → 0xE0 (an RGB module);
- tones the wrong way round (black as white, dark tones light): `INVERT` 0 → 1 (a module that needs the inversion);
- noise, missing parts or nothing: a larger `SPI_DIV`, shorter wires, a second ground wire.

`make SCREEN=ili9488` builds for a 4" 480×320 ILI9488 module instead (the same pins, larger digits, 42×84 pixels); that build
has not been run on a module yet.

## Operation

![The ILI9341 main screen](docs/images/ili9341-main.png)

At power-up the radio receives (**RX**) until PTT is pressed, or in CW-P a paddle.

| | Browse (a field is underlined) | Edit (the field is inverted) |
|---|---|---|
| Encoder | select the next / previous field | change the value |
| K1 | next field | frequency: cursor one digit right (smaller step) |
| K2 | previous field | frequency: cursor one digit left; other fields: cancel |
| K2 held 0.8 s | – | cancel, back to the old value |
| K3 or encoder push | edit the field; on **EQ**: open the equaliser | confirm; the settings are written to the flash |

- **Frequency.** The kHz and 10 Hz digits are shown large, the MHz digits small at the left under the mode. Its cursor moves over the 10 MHz, 1 MHz, 100 kHz, 10 kHz, 1 kHz, 100 Hz and 10 Hz digits. The radio follows the
  encoder while you turn it, and a cancel returns to the old frequency.
- **Mode.** CW → CW-P → USB → LSB → AM → FM. In CW, PTT keys a plain carrier (a straight key).
- **CW-P.** The paddle keys an iambic keyer (mode A, with an element memory) at the WPM speed: a dot is 1.2 s / WPM, a dash
  three dots, with a one-dot gap. Both paddles squeezed alternate dots and dashes. After a word gap (seven dots) without a
  paddle the radio receives again. PTT still keys a plain carrier.
- **WPM.** 5–40.
- **X ON / X OFF.** The thermal drift correction of the crystal, on by default. Turn it off when the board's 40 MHz comes from a
  GPSDO instead of its crystal: the reference does not drift with the chip's temperature then.
- **EQ.** K3 opens the equaliser screen: **LOW**, **MID** and **HIGH**, each 1–10 with a bar. They shape the microphone's sound
  before the AGC, so the overall level stays the same. K3 on **EQ** at the top, or K2 held, returns to the main screen.
- **QO OFF / QO-100.** QO-100 mode, see below.
- **RX, TX.** The receive and transmit offsets in kHz, in every mode: the radio receives at the dial plus RX and transmits
  at the dial plus TX. K1 and K2 move the cursor over the 100 kHz to 10 Hz digits.
- **VOL.** The receive volume, 0 (off) to 20 in 2 dB steps; 17 is the level the radio had before there was a control. It
  changes while you turn the encoder, and a cancel returns to the old level.

### QO-100 mode

To hear your own signal come back from the satellite, the downlink (10489.5–10490 MHz) has to reach the board at 2.4 GHz, for
example from an LNB whose local oscillator is changed to 8089.5 MHz. With **QO-100** selected:

- The frequency on the screen is the downlink: the dial plus 8089.5 MHz (`10489.777.00` for a dial of 2400.277 MHz).
- The **RX** offset takes up the error of the LNB's oscillator, the **TX** offset that of the board's crystal (the offsets apply
  in every mode).
- PTT transmits in the selected mode as in any other mode; released, the board receives.

## Build and flash

Requires [ESP-IDF v5.5](https://docs.espressif.com/projects/esp-idf/en/release-v5.5/esp32s3/get-started/). The build uses its
toolchain, headers, ROM linker scripts and PHY library, but not its build system.

```sh
. ~/esp/esp-idf/export.sh
cd firmware
make                                  # build/rtx-sa.bin (ILI9341)
make SCREEN=ili9488                   # build-ili9488/rtx-sa.bin
make SCREEN=oled                      # build-oled/rtx-sa.bin (SSD1306 / SH1106)
make flash PORT=/dev/ttyACM0          # bootloader 0x0, partition table 0x8000, image 0x10000, TFT start-up logo 0x110000,
                                      # ILI9341 pictures 0x150000 (tools/splash.py needs Python with Pillow; overwrites the flash)
```

Later updates only need the image: `esptool.py --chip esp32s3 --port /dev/ttyACM0 write_flash 0x10000 build/rtx-sa.bin`. The
settings live in sector `0x9000` (`nvs` partition). `esptool.py erase_region 0x9000 0x1000` returns to the defaults.

Build-time settings at the top of `firmware/src/main.c`:
- the defaults for frequency, mode and WPM
- `OLED_SH1106`, the OLED type (with `SCREEN=oled`): 1 SH1106, 0 SSD1306 (either shows, only 2 pixels apart)
- `XTAL_PPB`, the crystal correction, e.g. `+23000` if the carrier is 55 kHz low at 2400 MHz
- the AM depth, the FM deviation, the SSB pilot carrier (`SSB_CARRIER`, off) and the SSB pause gate (`SSB_GATE`)
- the thermal model (`TH_*`; switched on and off on the panel with X).

To check the receiver without the display or an audio amplifier, build a debug image. While receiving, it sends the IQ around
the station, the demodulated audio and the input level over the board's native USB port. `tools/rx_debug.py` reads them:

```sh
make BUILD=build-debug DEFS="-DRX_DEBUG=1"   # optional: -DRADIO_GAIN=N, receive gain selector (default 24)
esptool.py --chip esp32s3 --port /dev/ttyACM0 write_flash 0x10000 build-debug/rtx-sa.bin
python3 tools/rx_debug.py /dev/ttyACM1 4 spectrum.png audio.wav   # the native USB port, not the UART
```

## Measured

On one ESP32-S3-DevKitC-1 compatible board, received with a PlutoSDR. A 1 kHz test tone replaced the microphone for the voice modes.

| | Result |
|---|---|
| CW-P | 15 WPM, paddle simulated in the firmware: dots 80 ms, dashes 240 ms, gaps 80 ms; squeezed: dot and dash alternate; back to receiving after the word gap |
| USB | tone 1.0 kHz above the carrier; other sideband below −34 dB |
| LSB | tone 1.0 kHz below the carrier; other sideband −32 dB |
| TX equaliser | USB, five equal tones (500–2500 Hz) instead of the microphone, levels relative to the strongest: flat 0 / −1.5 / −2.5 / −4.0 / −5.9 dB; LOW 10, HIGH 1: 0 / −7.2 / −10.7 / −16.0 / −22.4 dB; MID 10, LOW and HIGH 1: −14.6 / 0 / −3.1 / −14.3 / −22.6 dB |
| SSB carrier | USB, two tones (700 and 1900 Hz) for 2 s, then 2 s of silence: carrier −45 dBc (PEP) with the tones, −38 dBc in the pauses, at the dial frequency; with espdr-tx's 5 % pilot and no gate it was −19 and −10 dBc. Third-order IMD about −30 dBc |
| AM | sidebands −8 / −11.5 dBc at ±1 kHz (about 65 % modulation; the asymmetry is the gain control's phase shift) |
| FM | Bessel lines at ±1, 2, 3, 4 kHz with the carrier nulled: modulation index 2.4, i.e. 2.4 kHz deviation |
| Timing | worst loop pass 16.3 µs of 25 µs in USB with the display redrawing all the time (the screen is drawn in 41 parts, at most 6.4 µs each) |
| Receiving with the ILI9341 screen | debug image, `tools/rx_debug.py`: core 0 has about 1 % to spare while receiving (extra work of 4 µs every 16 ticks was tolerated; 1 µs every tick, or 2 µs every 4, made the capture miss its banks and restart, heard as dropouts). The S meter's needle had caused that; with a screen step every 8 ticks and no step longer than about 7 µs, no restart in 2 minutes of the screen redrawn all the time |
| Waterfall and spectrum | debug image, `tools/rx_debug.py`, QO-100 beacon at 10489.750: the beacon above the dial where USB hears it; 5 kHz span 29.6 blocks and 8.6 lines a second, 50 kHz 173 blocks and 7.7 lines; no capture restart in 25 s at each span, the audio continuous; the longest step on core 1 9 µs |
| Settings | written to and read back from the flash; frequency and WPM restored after a reset |
| Receiver | USB, a PlutoSDR tone at 0 dB gain, read with `tools/rx_debug.py`: 47–52 dB above the noise in the 31.25 ksps IQ, a 1.1 kHz audio tone 80 dB above its spectrum's median; no lost samples; the tone appeared 4.5 kHz above the PlutoSDR's setting |

### Known limitations

- **Receiver.** Only USB has been checked on the air. The chip has a strong spur at exactly 2400.000 and 2440.000 MHz
  (esp32-sdr-trx's receiver guide): a test tone there was not heard; the same tone a few hundred kHz higher was.
- **Crystal error.** The board's frequency is only as good as its 40 MHz crystal. This one was 55 kHz low at 2400 MHz (PlutoSDR
  reference error included); set `XTAL_PPB` to correct it.
- **Thermal drift.** The model numbers are those of esp32-sdr-trx's board 1, not of every board. On another board, the first 16 s
  of CW drifted −160 Hz with the correction and +60 Hz without it. Fit your own with esp32-sdr-trx's `scripts/drift/`.
- **Phase jumps.** About every 105 ms the carrier jumps by roughly 100° in phase for 0.5 ms. The image of esp32-sdr-trx shows
  the same jumps, so they come from the chip, not from this code.
- **Spurious lines.** Some lines 4–6 kHz below the carrier sit about 30 dB down, also in plain CW.
- **No power setting.** On this board the gain codes span only 13–15 dB, and the AGC holds the speech peaks about 6 dB under
  the strongest code. Quiet parts of the envelope cannot go lower, so the transmitter switches the tone off in pauses
  (`SSB_GATE`). A lower level would push the speech peaks down to the weakest code, where USB and LSB lose their envelope and
  keep only the phase, so the transmitter always runs at full level. Set the power with an attenuator or the amplifier.
- **The PLL's quantisation noise.** It leaves a pedestal around the carrier; esp32-sdr-trx's transmitter guide gives the
  numbers.

## Status and open work

What has been checked, as of December 2026:

| | |
|---|---|
| Verified | USB receive on the air (PlutoSDR tone); USB, LSB, AM, FM, CW and CW-P transmit (see Measured); TX equaliser; settings in the flash; ILI9341 screen with waterfall and spectrum on the N3B front panel (pins K1 17, K2 15, K3 16, encoder A 6 / B 5 confirmed); receiving without capture restarts while the screen draws |
| Built, not tested on hardware | **ADF4351 control**: start-up programming, the LO setup screen, lock detect on GPIO 2, rewrite after a lost lock |
| Not tested | the up-converter chain with a real LNB and the satellite; LSB / CW / AM / FM receive; the ILI9488 build |
| Planned | **ADF4360** as an alternative LO (the code drives only the ADF4351 now); the up-converter schematic; GPS / GPSDO reference (the X field already turns the thermal correction off for an external 40 MHz) |

Open questions and decisions:

- **ADF4351 output power.** The default is −4 dBm (`DEFAULT_LO_POWER` in `main.c`). A mixer may need +5 dBm: set it on the LO
  screen, or change the default.
- **Per-tick work while receiving.** Core 0 has about 1 % to spare while receiving. Any new work in `rx_tick` (as the
  ADF4351's MUXOUT check) must be checked with the debug image's stop counters (`rx_debug_why`, read by `tools/rx_debug.py`).
  If the capture misses its banks (`ESP_FAIL_LATE_POLL / START / LATE_PREPARE`), the run restarts and the audio drops out.
- **SSB pause gate.** `SSB_GATE` keys the carrier off in pauses, but at low output levels the whole envelope is under the
  weakest gain code and the gate never opens. It needs a decision before a power setting can return.
- **Crystal error.** One board was 55 kHz low at 2400 MHz on transmit, but its receiver showed only +4.5 kHz against a
  PlutoSDR. This has not been reconciled.
- **Spurs.** The chip has strong spurs at exactly 2400.000 and 2440.000 MHz: keep the dial a few kHz away from them.

## Continuing development on another computer

Everything needed is in this repository except ESP-IDF itself and the vendor PHY library it supplies.

1. **Clone**
   ```sh
   git clone https://github.com/barisdinc/N4B_Standalone_Portable_QO100_Transceiver.git
   cd N4B_Standalone_Portable_QO100_Transceiver
   ```
2. **ESP-IDF v5.5** (Linux, in `~/esp/esp-idf`). Only its toolchain, headers, ROM linker scripts and `libphy.a` are used; its
   build system is not.
   ```sh
   mkdir -p ~/esp && cd ~/esp
   git clone -b release/v5.5 --recursive https://github.com/espressif/esp-idf.git
   cd esp-idf && ./install.sh esp32s3
   ```
3. **Build** (each new shell needs the `export.sh` line):
   ```sh
   . ~/esp/esp-idf/export.sh
   cd firmware && make            # build/rtx-sa.bin + build/ui.bin (ILI9341 pictures, drawn by tools/ui/uigen.c with the host cc)
   ```
   The logo needs Python with Pillow (`tools/splash.py`). The ESP-IDF shell's Python may not have it; then use the system Python.
4. **Flash** through the board's UART port (on the DevKitC, the CH34x / CP210x USB port):
   ```sh
   ls /dev/serial/by-id/                    # the port names change between computers and resets
   make flash PORT=/dev/serial/by-id/usb-1a86_...   # bootloader, partitions, image 0x10000, logo 0x110000, UI 0x150000
   ```
   Later only the image: `esptool.py --chip esp32s3 --port PORT write_flash 0x10000 build/rtx-sa.bin`.
   Factory settings: `esptool.py --chip esp32s3 --port PORT erase_region 0x9000 0x1000`.
5. **Debug the receiver** through the board's *native* USB port (USB-JTAG, a different port from the UART):
   ```sh
   make BUILD=build-debug DEFS="-DRX_DEBUG=1"
   esptool.py --chip esp32s3 --port UART_PORT write_flash 0x10000 build-debug/rtx-sa.bin
   python3 tools/rx_debug.py /dev/serial/by-id/usb-Espressif_USB_JTAG_serial_debug_unit_...-if00 4 spectrum.png audio.wav
   ```
6. **Bench notes**
   - A PlutoSDR is the reference transmitter and receiver (pyadi-iio; find it with `iio_info -s`). Stopping a pyadi TX script
     with SIGTERM leaves its cyclic buffer transmitting: `iio_attr -u usb:X.Y.Z -c ad9361-phy altvoltage1 powerdown 1`.
   - TX drifts about +40 Hz/s after a cold start, until the board warms up.
   - PTT can be tested with a jumper from GPIO 4 to GND.
   - The settings record is at flash 0x9000 (`settings.c`, magic `RTX8`; RTX5 to RTX7 records are still read).
7. **Where to start next:** flash the current image with the ADF4351 EVAL board wired (see Wiring), check the lock LED and the
   LO screen, then run the debug image and look at the stop counters while receiving. Then connect the LNB and the up-converter
   and listen for the beacon at 10489.750 MHz.

## Repository

```
firmware/
  src/main.c        PTT: receive or transmit; modes, microphone, CW, thermal correction
  src/rx.c          receiver: NCO, filters, demodulators, AGC, PWM audio
  src/capture.c ... IQ capture and decimator (from esp32-sdr-trx)
  src/panel.c       front panel: fields, encoder, buttons, screen
  src/tft.c         ILI9341 / ILI9488 driver: SPI, text boxes sent a few pixels a tick, the waterfall's scroll
  src/spectrum.c    waterfall and spectrum lines, made on core 1
  src/oled.c        SSD1306 / SH1106 driver, non-blocking bit-banged I2C
  src/font.c        the 5x7 font of both displays
  src/settings.c    settings record in the flash (ROM SPI flash routines)
  src/radio.c ...   radio bring-up, receiver and transmitter entry points (from esp32-sdr-trx)
  flash/            ESP-IDF bootloader and partition table
  tools/rx_debug.py reads the receiver's debug stream (RX_DEBUG=1)
  tools/ui/         the ILI9341 screen's pictures and fonts, drawn on the PC into ui.bin
display-demo/       ESP-IDF demo and PC simulator of the screen design
docs/images/        drawings (SVG) and the screens rendered on the PC
```

## Credits and licence

- **[ESP32-RTX-SA](https://github.com/barisdinc/ESP32-RTX-SA)** and **N3B** ([HW](https://github.com/barisdinc/N3B_SDR_Transceiver_HW),
  [FW](https://github.com/barisdinc/N3B_SDR_Transceiver_FW), [V2](https://github.com/barisdinc/N3B_SDR_VUSHF_Transceiver_V2)),
  Baris DINC (OH2UDS / TA7W) and the yATOLYE group: the base of this project.
- **Jochen Hammes ([@jochenhammes](https://github.com/jochenhammes)).**
  [esp32-sdr-trx](https://github.com/jochenhammes/esp32-sdr-trx) is the original research and code of the transmitter this
  project uses.
- **h0m3us3r.** [eSpDR](https://github.com/h0m3us3r/eSpDR), the ESP32-S3 radio bring-up that esp32-sdr-trx builds on.
- **[ESP32-DATV-SA](https://github.com/barisdinc/ESP32-DATV-SA).** The model for the front panel's controls.
- Ported, extended and documented with Claude Code (Anthropic) as the coding assistant. Every measurement above was taken on
  hardware.

Licence: [Zero-Clause BSD](LICENSE), as esp32-sdr-trx and eSpDR. The bootloader and partition table in `firmware/flash/` are
Espressif's (Apache-2.0). See [NOTICE](NOTICE).
