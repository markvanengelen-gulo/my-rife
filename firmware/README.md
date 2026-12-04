# Frequency Watch firmware (LilyGO T-Watch S3)

Firmware that turns a LilyGO T-Watch S3 (e.g. K222, 915 MHz) into a standalone frequency player, using the same lists as the web app.

## Install (easiest)
Open `https://markvanengelen-gulo.github.io/my-rife/flash.html` in **Chrome or Edge on a computer**, plug in the watch with a data USB cable, and click **Install on my watch**.

## What it does
- **40 Hz and up:** sine tone through the speaker (MAX98357A amplifier), generated at 96 kHz with an exact 32-bit phase accumulator (no frequency drift). Realistically audible from a few hundred Hz to roughly 15 kHz on a speaker this small.
- **Below 40 Hz:** the vibration motor (DRV2605) is used, since no watch speaker can reproduce those frequencies. Default is **pulsing** (motor switched on/off at the chosen rate); the player screen has a button to switch to a **steady** constant vibration. The choice is remembered.
- **Radio silent:** the LoRa radio's power rail (AXP2101 ALDO4) is switched off; WiFi and Bluetooth are never started (their start-up code isn't linked into the firmware at all).
- Battery charging is limited to 100 mA, per LilyGO's guidance to stay under 130 mA.
- Volume and tone length are remembered between restarts.

## Controls
Hold a button for **0.5 s** to press it: it's outlined when touched and a bar fills across it; when the bar is full it fires once, with a short buzz. Let go early or slide off to cancel. Nothing else can be pressed until you lift your finger.

On first start the watch asks you to press and hold three **+** targets. This lines the touch layer up with the screen, then a check screen shows a dot under your finger; short-press the side button when it looks right.

| Screen | Control | Action |
|---|---|---|
| List | `<` `>` | Change list |
| List | Tap a frequency row | Play it |
| List | `UP` / `DN` | Previous / next page of the list |
| List | `3m` (etc.) | Cycle tone length: 1, 2, 3, 5, 10 min |
| List | `ALL` | Play the whole list in order |
| Player | `STOP` / `VOL -` / `VOL +` / `NEXT` | Stop, volume, skip (NEXT only when playing a list) |
| Any | Side button short press | Screen on/off (playback continues) |
| List | Side button hold ~2 s | Redo touch alignment |
| Any | Side button hold 6 s / 2 s | Power off / on |

The screen turns off after 20 s; tap to wake.

**Sleep:** after 5 minutes with no taps and nothing playing, the watch goes into light sleep (about 2.4 mA, so days of standby on a charge instead of hours). Touch the screen or press the side button to wake it; it returns to the list screen. After **10 minutes** without use it switches itself off completely (no battery drain); press and hold the side button for about 2 s to turn it back on. Neither happens while USB power is connected, so installing firmware always works.

## Building it yourself
Arduino IDE with the **esp32 by Espressif 2.0.x** core. Board: *ESP32S3 Dev Module*, USB CDC On Boot: Enabled, Flash Size: 16MB, PSRAM: OPI.
Libraries: LovyanGFX, XPowersLib, Adafruit DRV2605 (+ Adafruit BusIO).

To rebuild the one-file image used by the install page:
```
esptool.py --chip esp32s3 merge_bin -o build/FrequencyWatch-merged.bin --flash_mode dio --flash_freq 80m --flash_size 16MB \
  0x0 FrequencyWatch.ino.bootloader.bin 0x8000 FrequencyWatch.ino.partitions.bin 0xe000 boot_app0.bin 0x10000 FrequencyWatch.ino.bin
```

## Battery shows "no batt" or 0%
The T-Watch S3 has a small battery switch on the circuit board, under the back cover. It ships in the OFF position, so the battery is disconnected until you slide it to ON.

## If something looks off
Pins come from LilyGO's official T-Watch S3 hardware reference. The firmware compiles cleanly but hasn't been run on a watch yet. Settings at the top of `FrequencyWatch.ino` fix the likely first-run issues:
- Red and blue swapped → `DISPLAY_RGB_ORDER 1`
- Taps landing in the wrong spot → `TOUCH_SWAP_XY` / `TOUCH_MIRROR_X` / `TOUCH_MIRROR_Y`

To go back to LilyGO's factory firmware, see the `firmware` folder of [Xinyuan-LilyGO/LilyGoLib](https://github.com/Xinyuan-LilyGO/LilyGoLib).

This is an audio/vibration tool, not a medical device, and has no proven health effect.
