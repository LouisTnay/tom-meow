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

## Wiring

| Signal | ESP32-S3 GPIO | Module pin |
|---|---|---|
| Mic WS (LRCLK) | 4 | INMP441 WS |
| Mic SCK (BCLK) | 5 | INMP441 SCK |
| Mic data | 6 | INMP441 SD |
| Amp data | 7 | MAX98357A DIN |
| Amp BCLK | 15 | MAX98357A BCLK |
| Amp LRCLK | 16 | MAX98357A LRC |

Power:
- **INMP441:** VDD → **3V3** (never 5 V), GND → GND, L/R → GND
- **MAX98357A:** VIN → **5V**, GND → GND, SD and GAIN unconnected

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
| `probability_cutoff` | `85%` | Lower if it ignores "Tom"; raise if it meows at similar words |
| `gain_factor` | `8` | Raise if it can't hear you from a few metres away |
| `volume_initial` | `0.8` | Lower if the board resets when it meows (brownout) |

## Status

The current model ([`models/v1`](models/v1), also at the top level as
`tom.json` + `tom.tflite`) was trained on synthetic TTS voices only. It doesn't
recognise **high-pitched voices** well yet. A retrain with real recordings and
near-miss words ("tomorrow", "tomato", "Tim"…) is prepared in
[`training/tom_microwakeword_training_v3.ipynb`](training/tom_microwakeword_training_v3.ipynb).

## Retraining

The notebooks in [`training/`](training) run on Google Colab (free T4 GPU) and
output a new `tom.tflite` + `tom.json`. The real voice recordings used for v3
aren't in this repo. Skip Cells 1b and 8b to train on TTS voices only, or
upload your own zip of 16 kHz mono 16-bit WAVs of people saying "Tom".

## Credits

- [microWakeWord](https://github.com/kahrendt/microWakeWord) by Kevin Ahrendt
- Training notebook based on [pafernanr/custom-microwakeword-training-colab](https://github.com/pafernanr/custom-microwakeword-training-colab)
- [ESPHome](https://esphome.io) and [Piper](https://github.com/rhasspy/piper) TTS voices
