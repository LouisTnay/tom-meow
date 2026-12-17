# Tom → meow

ESP32-S3 device that listens for the name "Tom" and plays a cat meow. Runs
fully offline on the board: ESPHome + `micro_wake_word`, no Wi-Fi, no Home
Assistant.

Whoever is working with this may be new to ESPHome; the original author came
from Arduino IDE. When an ESPHome-specific concept comes up, explain it briefly.

## Flashing from a fresh clone

The usual request is "flash this to my ESP32". Do it in this order:

1. **Check the hardware** against the Hardware section.
   - The board must have an **N16R8** module (16 MB flash, 8 MB *octal* PSRAM).
   - On a different module, `esp32: flash_size` and `psram: mode` in both YAMLs must change first. For example, an N8R2 needs `flash_size: 8MB` and `mode: quad`. Ask before editing.
   - Ask whether the mic and amp are wired as in the pin table. With only the amp wired, flash `speaker-test.yaml` first.
2. **Install ESPHome 2026.11.3** in a virtual environment inside the clone, with Python **3.13**. 3.15 is known to break the ESP-IDF setup; see Toolchain.
   - Windows: `py -3.13 -m venv .venv`, then `.venv\Scripts\python -m pip install esphome==2026.11.3`
   - macOS/Linux: `python3.13 -m venv .venv`, then `.venv/bin/python -m pip install esphome==2026.11.3`
   - Run ESPHome as `<venv python> -m esphome ...`. `.venv/` is git-ignored.
3. **Validate:** `<venv python> -m esphome config tom-meow.yaml`. This takes a few seconds.
4. **Find the serial port.** Use the board's **UART/COM** USB port, not the native-USB one (see Toolchain).
   - If the board is powered from an external 5V supply on its 5V pin (see Hardware → Power), have the person disconnect that wire before plugging in USB.
   - Windows: `[System.IO.Ports.SerialPort]::GetPortNames()` in PowerShell, or Device Manager (CP210x/CH34x = UART).
   - macOS: `/dev/cu.usbserial-*`, `/dev/cu.SLAB_USBtoUART` or `/dev/cu.wchusbserial*`.
   - Linux: `/dev/ttyUSB0`; the user may need to be in the `dialout` group.
5. **Build and flash:** `<venv python> -m esphome run tom-meow.yaml --no-logs --device <port>`.
   - The **first** build downloads the ESP-IDF toolchain (1–2 GB) and takes 10–30 min. Run it in the background or with a long timeout.
   - On Windows, the clone must sit on a short path with no spaces (e.g. `C:\esp\tom-meow`), or the build hits the 260-character path limit.
6. **Check it works:** stream logs with a timeout (`logs` never exits on its own) and ask the person to say "Tom". A hit logs `Heard Tom -> meow` and the speaker meows.

## Hardware

- **Board:** ESP32-S3-DevKitC-1, module **N16R8** (16 MB flash, 8 MB **octal** PSRAM)
- **Mic:** INMP441 I2S MEMS mic
- **Amp:** MAX98357A I2S amp + small 4–8 Ω speaker

| Signal | GPIO | Module pin |
|---|---|---|
| Mic WS (LRCLK) | 4 | INMP441 WS |
| Mic SCK (BCLK) | 5 | INMP441 SCK |
| Mic data in | 6 | INMP441 SD |
| Amp data out | 7 | MAX98357A DIN |
| Amp BCLK | 15 | MAX98357A BCLK |
| Amp LRCLK | 16 | MAX98357A LRC |
| Meow LED(s) | 17 | HIGH while the meow plays (`output: meow_led`), added 2026-12-17 |

Power (external 5 V supply since 2026-12-17; before that, everything ran from USB):
- **Supply 5V** → the board's **5V** pin, which powers the ESP32; the board's own regulator makes 3V3. It also goes **directly** to the MAX98357A's VIN, not through the board.
- **All grounds joined:** supply, board, amp, mic.
- **Never connect USB and the supply's 5V to the board at the same time.**
  - Espressif's ESP32-S3-DevKitC-1 guide calls USB, the 5V pin and the 3V3 pin "mutually exclusive" power inputs.
  - To flash or read logs, disconnect the supply → board 5V wire first, keeping GND connected. The amp can stay on the supply. Then plug in USB.
  - Unplug USB before reconnecting the wire. A jumper or switch on that wire makes this easy.
- **Supply size:** at least 1 A, preferably 2 A. The amp's current peaks during the meow are the main load.

Remaining pins:
- **INMP441:** VDD → the board's 3V3 pin (never 5 V); GND → GND; L/R → GND, which is why the config has `channel: left`.
- **MAX98357A:** VIN → supply 5V; GND → GND; SD and GAIN left unconnected.
- **LEDs on GPIO17** (optional; the firmware is the same either way):
  - Red/orange/yellow/yellow-green (Vf ≈ 2 V): straight off the pin, GPIO17 → 220 Ω → LED → GND, one resistor per LED, max 2 LEDs (~6 mA each).
  - White/blue/true green (Vf ≈ 3–3.3 V) is too close to 3.3 V to drive directly. Use an NPN low-side switch:
    - GPIO17 → 1 kΩ → base; emitter → GND.
    - Each LED gets its own resistor: 5V → 150 Ω → LED → collector.
  - A mix of colours goes through the transistor too, each LED with the resistor for its own colour.
  - LEDs can't go in series: two white need ~6.2 V.

Pins to avoid:
- 19/20: native USB
- 33–37: octal PSRAM
- 43/44: UART0
- 0, 3, 45, 46: strapping pins
- 48: RGB LED on some board revisions

## Files

Layout:
- **Top level:** only what the firmware uses. ESPHome resolves `file:` / `model:` relative to the YAML, and `tom.json` finds `tom.tflite` next to itself, so these stay at the top.
- **Subfolders:** `training/`, `models/`, `sounds/`, plus `logs/`, which isn't in the repo.

Top level:
- `README.md`: the human-facing overview.
- `tom-meow.yaml`: the main firmware.
  - Uses the trained "Tom" model (`tom.json` + `tom.tflite`) since 2026-12-17. Bring-up used the stock `hey_jarvis` model.
  - `tom.tflite` is the notebook output `stream_state_internal_quant.tflite`, renamed; the manifest expects the name `tom.tflite`.
- `speaker-test.yaml`: speaker-only test that plays the meow every 3 s. No mic needed.
- `meow.wav`: the meow that plays, 0.86 s, 16 kHz mono 16-bit (was `sounds/meow_alt_B.wav` until 2026-12-16).
  - It gets embedded in the firmware, so changing it means reflashing.

`models/`:
- `models/v1/`: `tom.json` + `tom.tflite` of the first model (Piper only, 2026-12-17). Still on the author's board until v2 is flashed.
- `models/v2/`: the second model (v3 notebook, 2026-12-17), the same pair as the top-level files.
  - After a retrain, the new pair replaces the top-level `tom.json` + `tom.tflite`. Keep the previous pair here as `models/vN/` so you can roll back.

`sounds/`:
- `sounds/meow_alt_B.wav`: the original 0.65 s meow, from a WhatsApp voice note, with harmonic-only denoising and a 4 kHz low-pass.
- `sounds/meow_alt_C.wav`: another alternative, 0.98 s, same format.

`logs/` (author's PC only, git-ignored): output of earlier ESPHome `config` / `compile` / `run` commands. Write new logs here.

`training/`:
- `training/training-data/` (author's PC only, git-ignored): 108 real recordings of "Tom" (`Tom 01.wav` … `Tom 108.wav`), mostly a high-pitched voice (~300–400 Hz). Originals; don't edit.
  - The format is 48 kHz stereo (both channels identical), and the recording app padded every clip with exactly 0.5 s of digital silence at each end.
- `training/training-data-16k/` + `training/training-data-16k.zip` (author's PC only, git-ignored): the training copies, `tom_001.wav` … `tom_108.wav`.
  - 16 kHz mono 16-bit, 0.9–2.4 s each, with the 0.5 s padding trimmed off and a 5 ms fade at each end.
  - Trimmed because the trainer adds its own ~0.2 s of silence after the word; with the padding left in, the word would end ~0.7 s before the end of the clip instead.
- `training/tom_microwakeword_training_v2.ipynb`: the author's copy of the Colab notebook. Compared with the upstream notebook it uses en_US voices, has a fresh-start cell, Cell 6b (pitched-up copies of the TTS clips), Cell 10b (near-miss negatives) and a Cell 12 that downloads `tom.tflite` + `tom.json`.
- `training/tom_microwakeword_training_v3.ipynb`: v2 plus real recordings. Use this one.
  - Cell 1b uploads `training-data-16k.zip`; Cell 8b builds `real_augmented_features` (same augmentation as Cell 8, 20 augmented versions per clip for training).
  - Cell 10 gives that set `REAL_SHARE` = 25% of the positive weight (1.5 Piper + 0.5 real, total still 2.0). Skipping 1b/8b falls back to TTS only.
  - The real clips are their own feature set rather than files dropped into `generated_samples`. That way Cell 6b doesn't pitch-shift them (they are already high-pitched), and training draws them by weight instead of by file count.
  - Without the author's recordings, skip 1b and 8b, or zip your own: 16 kHz mono 16-bit WAVs, trimmed to the word.
  - Cell 7's AudioSet download was fixed on 2026-12-17.
    - The Hugging Face dataset `agkphysics/AudioSet` moved from `data/bal_train09.tar` (now 404) to Parquet shards: `data/bal_train/NN.parquet`, ~690 MB and 500 clips each.
    - Each shard's `audio` column is `struct<bytes, path>` holding FLAC, mostly 48 kHz.
    - With the old link, Cell 7 still printed "Augmentation data ready" but left `audioset_16k` empty, so the clips got music-only background noise.
    - The v2 notebook (and upstream microWakeWord's notebook) still has the broken link.

## Toolchain

- **Python:** use **3.13**.
  - Python 3.15 fails with `Install ESP-IDF 5.5.6 Python dependencies for core failure`. ESP-IDF 5.5's pinned packages have no ready-made 3.15 wheels.
  - On the author's Windows PC, ESPHome is installed into Python 3.13 directly and run as `py -3.13 -m esphome ...`. Plain `esphome` may resolve to a broken 3.15 install there.
  - If a build was ever attempted with 3.15, run `<python> -m esphome clean-all <yaml>` **once** after switching to 3.13. It wipes the half-built ESP-IDF environment.
- **ESPHome version:** 2026.11.3 (both configs validated against it).
- **Author's PC:** Claude sessions there may run as a different Windows user (`C:\Users\User`) with no ESPHome; `py -3.13 -m esphome` then fails with `No module named esphome`. Either ask the author to run the ESPHome commands, or set up a `.venv` as in "Flashing from a fresh clone".
- **GitHub:** public repo `LouisTnay/tom-meow`.
  - On the author's PC, this folder pushes through the `gh` CLI (repo-local credential helper), so `gh`'s active account must be **LouisTnay** (`gh auth switch -u LouisTnay`).
  - Commits use LouisTnay's no-reply email (repo-local `user.email`).
  - Never push this project to the other signed-in account.
- **Project path (Windows):** keep it short with no spaces (e.g. `C:\esp\tom-meow`). ESP-IDF build paths hit Windows' 260-character limit.
- **Port:** flash and read logs through the board's **UART/COM** port. The configs set `logger: hardware_uart: UART0`; the S3's default is USB_SERIAL_JTAG, i.e. the other port.

Commands (`<python>` = the Python that has ESPHome; `<port>` = e.g. `COM5` or `/dev/ttyUSB0`):

| Command | Use |
|---|---|
| `<python> -m esphome config X.yaml` | Validate only, a few seconds |
| `<python> -m esphome compile X.yaml` | Build only |
| `<python> -m esphome run X.yaml --no-logs --device <port>` | Build + flash, then exit |
| `<python> -m esphome logs X.yaml --device <port>` | Stream logs. **Never exits on its own**: run it with a timeout or in the background. |

If flashing can't connect: hold BOOT, tap RESET, release BOOT, then retry.

## Config decisions and gotchas

These are already handled in the YAML; don't undo them.

- **Audio player:** `media_player: platform: speaker` requires a network component, so it fails validation offline. The configs use `speaker_source` + `audio_file` + `media_source` instead, and play with `media_player.play_media` / `media_url: "audio-file://meow_sound"` / `announcement: true`.
- **`micro_wake_word.start`** takes no id: write `- micro_wake_word.start:`.
- **Self-mute:** `stop_after_detection: true` pauses detection after each hit. The automation waits for the announcement to finish plus 1.5 s, then restarts detection, so the device can't hear its own meow.
- **INMP441:** `bits_per_sample: 32bit`, because it sends 24-bit samples in 32-bit frames. Digital gain is `gain_factor: 8` in `tom-meow.yaml` (raised from 4).
- **PSRAM:** must be `mode: octal`, because the module is an R8.

## Hardware troubleshooting

- **No sound from the amp:** some clone boards lack the SD pull-up resistor, so the amp stays shut down. Wire SD → VIN.
- **Brownout resets** (`Brownout detector was triggered` in the logs): put a 220–470 µF capacitor across the amp's VIN/GND, or lower `volume_initial`.

## Status and next steps

1. **Speaker test.** Done 2026-12-16. Amp moved from 3V3 to 5V; speaker test at `volume_initial: 1.0`.
2. **Bring-up with the stock model.** Done: mic wired, `tom-meow.yaml` flashed.
3. **Train the "tom" model.** First model done 2026-12-17 with the Colab notebook at https://github.com/pafernanr/custom-microwakeword-training-colab (Piper TTS synthetic samples).
   - Now flashed with `probability_cutoff: 85%`, `gain_factor: 8`.
   - Test results: the cutoff was lowered step by step to 30%. At 30% it meowed at "Tim" and "Tam", but still not at a **high-pitched "Tom"**. The mic and audio path work; the model doesn't generalise to high-pitched voices.
4. **Model v2 trained 2026-12-17** with the v3 notebook: real recordings at 25% of the positives, near-miss negatives, AudioSet fix. It's at the top level and in `models/v2/`, with `probability_cutoff: 70%` in `tom-meow.yaml`, but not flashed or device-tested yet.
   - Offline test on the PC with `pymicro_wakeword`, which uses the same front end and sliding-window average as ESPHome:
     - **Real recordings:** v2 107/108 at 85% (but it was trained on ~80% of them); v1 8/108.
     - **Windows TTS voices (David/Zira/Huihui, unseen):** v1 meowed at almost every near-miss word (Tim, Tam, time, calm, ton: 18/18 each).
     - **v2 near-misses:** 0/180 false meows at ≥70% cutoff; at 60–65%, only "ton" got through.
     - **v2 on an unseen-voice "Tom":** peaks of 0.57–0.90, so a cutoff of 70% caught 24/36 and 85% only 1/36.
     - So for v2, ~70% is the lowest cutoff with no near-miss false meows in this test. The test can't measure false meows from general speech or TV.
5. **Earlier retrain plan** (done in v2 unless noted):
   - Add real recordings of the people who'll say it, especially the high-pitched voice. Recorded and converted 2026-12-17; wired into `training/tom_microwakeword_training_v3.ipynb`, trained into v2.
   - Use more Piper speakers, including female and child-like voices.
   - Negative/adversarial phrases: tomorrow, tomato, tom yam, atom, mom, Tim, Tam, Tum, Ton.
   - Output `tom.tflite` + `tom.json` (v2 manifest). The notebook's Cell 12 already renames `stream_state_internal_quant.tflite` to `tom.tflite`.
   - If it's still unreliable, add server-side verification: the board streams the ~1 s clip to a PC or home server running Whisper, which confirms before the meow.

## Ruled out

- **ESP-SR MultiNet:** it only recognises commands after its WakeNet wake word fires, so the user would have to say "Hi ESP, Tom".
- **Picovoice Porcupine:** its free-tier keys were disabled on 30 June 2026.
