# TFT + joystick test board

Test board for a 2.8" 240x320 ILI9341 SPI display (JC2432S028, with or without touch), driven by an ESP32-C3 SuperMini, with 2 potentiometers and 4 push buttons (12x12 mm) laid out as a joystick.

![Board, top side](v1/board_top.png)

- KiCad project: [`v1/tft_joystick_test.kicad_pro`](v1/tft_joystick_test.kicad_pro)
- Schematic: [`v1/tft_joystick_test_schematic.pdf`](v1/tft_joystick_test_schematic.pdf)
- PCB: 100 x 100 mm, 2 layers, M3 holes 92 mm apart

## Pins

| Function | GPIO |
|---|---|
| SPI SCK / MOSI / MISO | 6 / 7 / 5 |
| TFT CS / DC / RST | 10 / 20 / 21 |
| Touch CS | 1 |
| MENU knob (RV2) / VALUE knob (RV1) | 4 / 3 |
| Joystick (resistor ladder, ADC) | 0 |

GPIO 2, 8 and 9 are boot strapping pins and are left free. The backlight is always on.

## 5 V input

Power the board from the SuperMini's USB-C, or from one of these (+ is pin 1 on both):

| Ref | Connector | LCSC |
|---|---|---|
| J2 | JST-PH 2-pin, 2.0 mm, side entry | C173752 |
| J3 | Phoenix-style screw terminal, 2.54 mm | C5188442 |

Use a regulated 4.8 to 5.2 V supply, not a single LiPo cell. Each input has its own SS14 diode (D1, D2), which blocks a reversed plug and back-feed from USB. Use J2 or J3, not both. Check the polarity of your JST cable first: they are not all wired the same way.

## Joystick levels on GPIO0 (calculated, mV)

| Up | Left | Right | Down | Up+Left | Up+Right | Down+Left | Down+Right |
|---|---|---|---|---|---|---|---|
| 2245 | 1361 | 798 | 579 | 1140 | 717 | 463 | 374 |

Accept a reading within 40 mV of a level. Use 1 % resistors.

## Status

v1 has not been built or tested yet. The display outline (about 86 x 50 mm) is an estimate: measure your module before ordering. The KiCad electrical rules check (ERC) still has to be run.

The potentiometer circuit, 5 V input parts, SuperMini pads and 3D models come from [learn_morse](https://github.com/abourdim/learn_morse).
