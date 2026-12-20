# SuperMonkeyLEDs
2024-2027 Akechi Haruka

Licensed under the GPLv3

SEGA 15093-06 board emulator for Arduino to use WS2812B (or anything else that FastLED supports).

# Setup

1. Connect a WS2812B LED strip to any PIN on the Arduino.
2. Download the code and open it in the Arduino IDE, CLion, platformio or whatever else you use.
3. Under "CONFIGURATION START", check and change any values needed.
4. Write the code to your Arduino.
5. Change the COM port to what the game expects (via Device Manager)
6. Add following to your game launch script: `mode COM123 DTR=on RTS=on`
   * Replace COM123 with the correct COM port that you assigned.
7. Run the game, and LEDs should work.

# Game specific notes

Some games expect specific firmware versions, board numbers or other things. LEDs may also be mapped differently.
You can use Sega835Cmd (https://github.com/akechi-haruka/SEGA835Lib) to set these parameters before the game starts.

See the `--set-monkey-translation` argument to remap LEDs.

## APMv3

* LED TOP: 16-21
* LED CENTER: 0-2,13-15
* LED BOTTOM: 3-12

Setup command: `sega835cmd led --set-monkey-channels Green,Red,Blue 0,0,0`

## Kantai Collection Arcade

* Gear Pop LED 1-16: 0-15

Setup command: `sega835cmd led --set-monkey-channels Green,Red,Blue 0,0,0`

## Chrono Regalia

Setup command: `sega835cmd led --monkey-reset --set-monkey-board-name 15093-06 --set-monkey-chip-number 6710A --set-monkey-version 160 --set-monkey-checksum 43603 0,0,0`

### Satellite

* top left 16-18
* top right 19-21
* bottom left 0-2
* bottom right 13-15
* bottom 3-12

### Terminal

* ALL: 0

## Fate/Grand Order Arcade

* CABINET LT 16-18
* CABINET RT 19-21
* CABINET LB 0-2
* CABINET RB 13-15
* CABINET CB 3-12
* CABINET RING OUTER 22-43
* CABINET RING INNER 44-64

## Sword Art Online Arcade: Deep Explorer

SAOAC:DE requires https://github.com/akechi-haruka/SwordArtOffline

* Backboard: 0
* Centerboard: 1
* Frontboard: 2 (white only)
* Side: 3
* QR Code: 4 (white only)


## Synchronica

Synchronica requires https://github.com/akechi-haruka/SynchronicaLEDToSega.

* LED1: 0-9
* LED2: 10-19
* LED3: 20-29
* LED4: 30-39
* LED5: 40-49
* LED L: 50,51
* LED R: 52,53
* LED CENTER: 54-61

## Kemono Friends 3:

Setup command: `sega835cmd led --monkey-reset --set-monkey-checksum 43603 --set-monkey-version 160 --set-monkey-board-name 15093-04 --set-monkey-chip-number 6704 0,0,0`

## maimai DX

Setup command: `sega835cmd led --monkey-reset --set-monkey-board-name 15070-04 --set-monkey-chip-number "" --set-monkey-version 144 --set-monkey-checksum 44535 --set-monkey-appli-mode 0 0,0,0`
