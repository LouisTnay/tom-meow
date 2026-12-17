# Tom → meow

An ESP32-S3 that listens for the name **"Tom"** and answers with a cat meow.
Everything runs on the board: [ESPHome](https://esphome.io) with
[microWakeWord](https://github.com/kahrendt/microWakeWord). There's no Wi-Fi,
no Home Assistant and no cloud.

## What you need

- **ESP32-S3-DevKitC-1** with an **N16R8** module (16 MB flash, 8 MB octal PSRAM)
- **INMP441** I2S microphone
- **MAX98357A** I2S amplifier + a small 4–8 Ω speaker
- A USB cable for the board's **UART/COM** port (the DevKitC has two USB ports; use that one)
- Optional: 1–2 LEDs that light while it meows (see [LEDs](#leds-optional))

## Wiring

| Signal | ESP32-S3 GPIO | Module pin |
|---|---|---|
| Mic WS (LRCLK) | 4 | INMP441 WS |
| Mic SCK (BCLK) | 5 | INMP441 SCK |
| Mic data | 6 | INMP441 SD |
| Amp data | 7 | MAX98357A DIN |
| Amp BCLK | 15 | MAX98357A BCLK |
| Amp LRCLK | 16 | MAX98357A LRC |
| LED(s), optional | 17 | see below |

Power:
- **INMP441:** VDD → the board's **3V3** pin (never 5 V), GND → GND, L/R → GND
- **MAX98357A:** VIN → **5V**, GND → GND, SD and GAIN unconnected

You can power everything from the USB cable, using the board's 5V pin for the amp. Or use an external 5 V supply (at least 1 A, 2 A is comfortable), which is how this one is built:

- Supply 5V → the board's **5V** pin, and directly → the amp's VIN
- The mic still takes 3V3 from the board
- Join all the grounds (supply, board, amp, mic)

⚠️ **Don't connect USB and the external supply's 5V to the board at the same time.**
- Espressif's board guide calls USB, the 5V pin and the 3V3 pin "mutually exclusive" power inputs.
- To flash or read logs, disconnect the supply → board 5V wire first, keeping GND connected, then plug in USB.
- Unplug USB before reconnecting the wire.

### LEDs (optional)

GPIO17 goes HIGH while the meow plays. How to wire it depends on the LED colour:

- **Red, orange, yellow** (need ~2 V): straight off the pin. Use up to two LEDs, each wired GPIO17 → **220 Ω** → LED long leg (+), short leg (−) → GND.
- **White, blue, true green** (need ~3–3.3 V, too close to the pin's 3.3 V): drive them from 5V through a small NPN transistor (2N2222, S8050 or BC547).

  | From | Through | To |
  |---|---|---|
  | 5V | 150 Ω | LED 1 long leg (+) |
  | 5V | 150 Ω | LED 2 long leg (+) |
  | LED 1 and LED 2 short legs (−) | | transistor collector (C) |
  | GPIO17 | 1 kΩ | transistor base (B) |
  | transistor emitter (E) | | GND |

  Give each LED its own resistor. Check your transistor's leg order (E-B-C or C-B-E depends on the model).

To keep the LEDs lit through the 1.5 s cooldown after the meow, move the
`output.turn_off: meow_led` line in [`tom-meow.yaml`](tom-meow.yaml) below
`delay: 1500ms`.

## Flash it with Claude Code

1. Clone the repo. On Windows, use a short path with no spaces, or the build fails on Windows' path-length limit:
   ```
   git clone https://github.com/LouisTnay/tom-meow C:\esp\tom-meow
   ```
2. Plug the board in by its UART/COM port.
3. Open the folder in Claude Code and ask:
   > Set up ESPHome and flash tom-meow.yaml to my ESP32.

Claude Code reads [`CLAUDE.md`](CLAUDE.md), which has the setup steps, the pin
map and the pitfalls already solved. The first build downloads the ESP-IDF
toolchain and takes 10–30 minutes; later builds take about a minute.

## Flash it by hand

Use Python 3.13 (3.15 breaks the ESP-IDF setup).

Windows (PowerShell):
```powershell
py -3.13 -m venv .venv
.venv\Scripts\python -m pip install esphome==2026.11.3
.venv\Scripts\python -m esphome run tom-meow.yaml --device COM5
```

macOS / Linux: the same commands, with `python3.13` instead of `py -3.13`,
`.venv/bin/python` instead of `.venv\Scripts\python`, and a port such as
`/dev/ttyUSB0`.

Say "Tom": the log shows `Heard Tom -> meow` and the speaker meows. If it can't
connect, hold **BOOT**, tap **RESET**, release **BOOT** and try again.

Only the amp wired so far? Flash `speaker-test.yaml` first. It meows every 3 s.

## Tuning

All in [`tom-meow.yaml`](tom-meow.yaml); reflash after changing:

| Setting | Default | Change it when |
|---|---|---|
| `probability_cutoff` | `70%` | Lower (65%) if it ignores "Tom"; raise (80%) if it meows at similar words or TV |
| `gain_factor` | `8` | Raise if it can't hear you from a few metres away |
| `volume_initial` | `0.8` | Lower if the board resets when it meows (brownout) |

## Status

The current model is **v2** ([`models/v2`](models/v2), also at the top level as
`tom.json` + `tom.tflite`). It was trained with
[`training/tom_microwakeword_training_v3.ipynb`](training/tom_microwakeword_training_v3.ipynb)
on TTS voices plus 108 real recordings, with near-miss words ("tomorrow",
"tomato", "Tim", "Tam"…) as negatives.

- **Tested on a PC only so far**, not yet on the device.
- In that test, v2 caught 107/108 of the real recordings (v1: 8/108) and
  didn't meow at any near-miss word at a 70% cutoff.
- Voices it never heard in training are its weak spot: at 70% it caught
  24 of 36 "Tom"s from unseen voices.
- The PC test couldn't check for false meows from TV or normal conversation.

The first model, [`models/v1`](models/v1), was trained on TTS voices only. It
didn't recognise high-pitched voices and meowed at "Tim" and "Tam".

## Retraining

The notebooks in [`training/`](training) run on Google Colab (free T4 GPU) and
output a new `tom.tflite` + `tom.json`. The real voice recordings used for v3
aren't in this repo. Skip Cells 1b and 8b to train on TTS voices only, or
upload your own zip of 16 kHz mono 16-bit WAVs of people saying "Tom".

## Credits

- [microWakeWord](https://github.com/kahrendt/microWakeWord) by Kevin Ahrendt
- Training notebook based on [pafernanr/custom-microwakeword-training-colab](https://github.com/pafernanr/custom-microwakeword-training-colab)
- [ESPHome](https://esphome.io) and [Piper](https://github.com/rhasspy/piper) TTS voices
