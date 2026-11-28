# SMC-PAD × Home Assistant

[日本語](README.md) | **English**

Turn the **M-VAVE SMC-PAD**, a small Bluetooth MIDI pad, into a physical remote for Home Assistant.

[![Video: a glowing MIDI pad as a whole-house light switch](https://img.youtube.com/vi/3_LVViHaMD0/hqdefault.jpg)](https://youtu.be/3_LVViHaMD0)

Video (Japanese narration, English subtitles — turn on CC): https://youtu.be/3_LVViHaMD0

- 16 pads × 2 pages = 32 buttons, 8 knobs × 2 banks = 16 knobs
- Pressing a pad fires a Home Assistant event, and your automations control lights, appliances and locks
- Knobs adjust brightness and fan speed. **The direction you turn always matches the direction the brightness moves** (see "Knob behavior" below)
- 3D-printable label plates for the pads and a two-color label plate for the knobs (STL / SCAD)

![Pad label plate](overlay/preview_v6_top.png)

> **Let an AI set it up for you**: send this line to an AI that can run commands (Claude Code, Codex CLI, Gemini CLI, etc.):
> "Read https://github.com/bey-jp/smc-pad-ha/blob/main/AI_INSTRUCTIONS.md and follow it to turn my SMC-PAD into a Home Assistant switch. Please talk to me in English."
> It will guide you from Bluetooth pairing to creating automations ([AI_INSTRUCTIONS.md](AI_INSTRUCTIONS.md) is written in Japanese, but the AI can read it and answer in English).

## How it works

```
SMC-PAD ──BLE MIDI──▶ Raspberry Pi (SMC-PAD.sh + midi.py) ──HTTP──▶ Home Assistant
                                                          event: smc_pad_event
```

- `SMC-PAD.sh`: scans with bluetoothctl → trust → connect → starts midi.py. If the connection drops, it starts over
- `midi.py`: receives MIDI and posts it to the Home Assistant event API (`POST /api/events/smc_pad_event`)
  - Event data: `{"type": "note_on" | "control_change", "note": <note or CC number>, "value": <value>}`
  - Knob messages are throttled (the first one is sent immediately, then the latest value every 0.25 s, and the final value is always sent)
  - Knobs move relative to the light's current brightness in HA (see below)
  - Also opens `:5001/set_led` (Flask) so HA can set the pad LEDs (optional)

Log messages from the scripts are in Japanese. The important ones are explained in the steps below.

## Setup (tested on Raspberry Pi OS)

### 1. Pair the SMC-PAD over Bluetooth

Turn the SMC-PAD on, then run:

```bash
bluetoothctl --timeout 5 scan on > /dev/null 2>&1 && bluetoothctl devices   # find the MAC address of "SMC-PAD"
bluetoothctl pair    XX:XX:XX:XX:XX:XX
bluetoothctl trust   XX:XX:XX:XX:XX:XX
bluetoothctl connect XX:XX:XX:XX:XX:XX   # "Connection successful" means OK
```

### 2. Install the software

```bash
sudo apt update
sudo apt install -y python3-rtmidi libasound2-dev
pip3 install mido python-rtmidi requests flask --break-system-packages
git clone https://github.com/bey-jp/smc-pad-ha.git
cd smc-pad-ha
```

### 3. Check the button numbers (`test_midi.py`)

```bash
python3 test_midi.py
```

Press a pad and you will see something like `MIDI受信: note_on channel=0 note=104 velocity=127` ("MIDI received").
If `SMC-PAD:SMC-PAD Bluetooth` is not in the port list, go back to `connect` in step 1.

### 4. Create a Home Assistant long-lived access token

In HA, click your user name (bottom left) → **Security** → **Long-lived access tokens** → "Create token". The token is shown only once, so copy it.

### 5. Edit `midi.py` and `SMC-PAD.sh`

- `HA_URL` in `midi.py` (e.g. `http://192.168.0.10:8123`)
- The token (step 4): the easiest way is to create `ha_token.txt` in the same folder and paste it there (`midi.py` reads it automatically). You can also write it into `HA_TOKEN`
- `KNOB_SOURCE` in `midi.py` (the entity_id of the light the knobs control; leave empty if you don't use the knobs)
- `MAC_ADDR` in `SMC-PAD.sh` (the MAC address from step 1)

Test: run `bash SMC-PAD.sh` and press a pad. The log should show something like `[HA送信成功] Type: note_on, Note/CC: 104, Val: 40` ("sent to HA successfully"). `[HA送信エラー]` means sending to HA failed — check `HA_URL` and the token.

### 6. Start it automatically (systemd)

Edit `User`, `WorkingDirectory` and the path in `ExecStart` in `systemd/smc-pad.service` to match your system, then:

```bash
sudo cp systemd/smc-pad.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now smc-pad.service
systemctl status smc-pad.service      # "active (running)" means OK
journalctl -u smc-pad.service -f      # follow the log
```

`SMC-PAD.sh` keeps repeating "find → connect → start midi.py", so if you turn the SMC-PAD off and on again, it reconnects by itself.

### 7. Create Home Assistant automations

Make one automation per button (`automations_example.yaml` has real examples: lock toggle, knob for brightness, color temperature and fan speed). The basic form:

```yaml
triggers:
  - trigger: event
    event_type: smc_pad_event
    event_data: {type: note_on, note: 104}
actions:
  - action: light.toggle
    target: {entity_id: light.hallway}
```

In the UI: Automations → New → Trigger "Manual event" → event type `smc_pad_event`, event data `type: note_on` and `note: 104`.

### 8. Pad colors (optional)

Set each pad's backlight color in M-VAVE's app **MidiSuite** (saved on the device).
`midi.py` also has `:5001/set_led` for sending LED colors from HA, but on my unit, changing colors from HA did not work.

## Button numbers (measured on my unit)

| | Normal | BANK button ON |
|---|---|---|
| Pads | Note 100–115 | Note 52–67 (PAD BANK) |
| Knobs 1–8 | CC 30–37 | CC 38–45 (KNOB BANK) |

Pad layout (from the top row): `112-115 / 108-111 / 104-107 / 100-103`. Numbers may differ depending on firmware and settings.

## Knob behavior

The SMC-PAD knobs remember their own position (0–127), and it can't be changed from outside.
Without a fix, turning a knob at position 10 to the right on a light that is at 100% would suddenly dim it to 1%.

When you start turning a knob, `midi.py` reads the light's current brightness from HA and maps:

- Turning right: "knob position → 127" onto "current brightness → max"
- Turning left: "knob position → 0" onto "current brightness → off"

So wherever the knob is, turning right always brightens, turning left always dims, and you can always reach both ends.
On the HA side, brightness uses a square curve, `(value/127)^2 × 100 %` (`automations_example.yaml`).

## 3D-printed labels

All STL / SCAD files are in the [`overlay/`](overlay/) folder.

| File | What it is |
|---|---|
| [`overlay/pad_plate_full_v6_t3.5.stl`](overlay/pad_plate_full_v6_t3.5.stl) | Label plate for the 16 pads (with my kanji. 131×147 mm, 3.5 mm thick). The characters are cut through, so the pad LEDs shine through them |
| [`overlay/knob_plate_inlay.stl`](overlay/knob_plate_inlay.stl) | Label plate for the knobs (with my kanji. 57×147 mm, 2.8 mm thick). Two-color print on a single-color printer |
| [`overlay/pad_plate_blank_t3.5.stl`](overlay/pad_plate_blank_t3.5.stl) | **Blank pad plate** (no characters), for your own labels |
| [`overlay/knob_plate_blank.stl`](overlay/knob_plate_blank.stl) | **Blank knob plate** (holes and tick marks only), for your own labels |
| `overlay/pad_plate_full_v6.scad` / `overlay/knob_plate.scad` | OpenSCAD source of the STLs above |
| [`overlay/custom_from_blank.scad`](overlay/custom_from_blank.scad) | OpenSCAD file that adds your own labels to the blank STLs (method A below) |
| `overlay/bridge.py` | Helper script that finds bridges so closed shapes (like "O" or "口") don't fall out |

Also on Tinkercad (you can remix them directly):
[Pads](https://www.tinkercad.com/things/0eFnhjktVFl-smc-pad-pad) /
[Knobs](https://www.tinkercad.com/things/gt6rj3dHdYj-smc-pad-knob) /
[Wall stand](https://www.tinkercad.com/things/c3DjnvHw79C-smc-pad-stand)

Dimensions are measured from my SMC-PAD.

### My labels (kanji → meaning)

The labels are one Japanese kanji each, so they fit on a pad and are readable at a glance (layout from the top row: 机 床 温 植 / 和 風 洋 風 / 廊 洗 厨 隠 / 錠 門 事 全).

| Label | Meaning | What it controls |
|---|---|---|
| 机 | desk | Desk LED light |
| 床 | floor | Floor lamp |
| 温 | warm | Greenhouse heater (smart plug) |
| 植 | plant | Plant grow light (smart plug) |
| 和 → 風 | Japanese-style room → wind | Japanese-style room light (dim) → its fan (strong) |
| 洋 → 風 | Western-style room → wind | Western-style room light (dim) → its fan |
| 廊 / 洗 / 厨 / 隠 | hallway / wash / kitchen / "hidden" (toilet) | Bulbs in the hallway / washroom / kitchen / toilet |
| 錠 | lock | Front door lock (SESAME) lock / unlock |
| 門 | gate | Porch light |
| 事 | office | Office bulb |
| 全 | all | Toggle all lights |

### Use your own labels

Letters, short words (e.g. `ALL`, `FAN`) and symbols work too. Keep characters around 20 mm tall on the pads.

**Method A: add labels to the blank STLs (easiest)**

[`overlay/custom_from_blank.scad`](overlay/custom_from_blank.scad) is a short file that loads a blank STL and cuts your characters out of it.

1. Put `custom_from_blank.scad` and the blank STL (`pad_plate_blank_t3.5.stl` / `knob_plate_blank.stl`) in the same folder and open it in OpenSCAD
2. Set `part` to `"pad"` (pad plate) or `"knob"` (knob plate)
3. Change the characters in `pad_labels` (4 per row, from the top row) or `knob_labels` (knobs 1–8 in order). Use `""` for no label
4. For characters with enclosed areas, add bridges in `bridges` (start with one diagonal `[[45, 0]]`; if that's not enough, a cross `[[45, 0], [-45, 0]]`)
5. F6 (render) → F7 (export STL)

On the pad plate the characters are holes through the plate; on the knob plate they are engraved 0.6 mm deep (for the two-color print).
If you export it with the default characters, you get the same plates as mine (without the arrows).

![Example of labels added to the blank plate](overlay/preview_custom_from_blank.png)

Using Tinkercad or other software: the pad centers are at −48.6 / −16.2 / +16.2 / +48.6 mm on both X and Y, with the plate center as the origin (pads are about 30.9 mm square; characters around 20 mm work well).

**Method B: edit the original SCAD (to change dimensions or the arrows)**

1. Install [OpenSCAD](https://github.com/openscad/openscad/releases) (tested with 2026.11-RC0) and the font Noto Sans CJK JP Bold (`NotoSansCJK-Bold.ttc` from [notofonts/noto-cjk](https://github.com/notofonts/noto-cjk); it also covers Latin letters)
2. Pad plate: edit `grid_labels` in `pad_plate_full_v6.scad` (4 per row, from the top row. `"◯"` means empty; set `arrow_on = false` if you don't want the arrows)
   ```
   grid_labels = [
     ["机", "床", "温", "植"],
     ["和", "風", "洋", "風"],
     ["廊", "洗", "厨", "隠"],
     ["錠", "門", "事", "全"],
   ];
   ```
3. Knob plate: edit the first character of each entry in `labels` in `knob_plate.scad` (order: bottom-left = 1, bottom-right = 2, … top-right = 8)
4. F6 (render) → F7 (export STL)
5. **Enclosed areas (like in "O", "A", "B", or "口", "田") fall out.** Add bridges in `bridge_table` (e.g. `["錠", [[-45,0]]]` adds one diagonal). Very detailed characters get squashed, so pick simple ones

### Printing tips

- Pad plate: the characters are holes, so print it in a color that blocks light and only the characters will glow (I designed it for TPU)
- Two-color knob plate (tested on a Creality K1C): print face down at 0.2 mm layers. Pause before the 0.8 mm layer and switch black → white, then pause before the 1.6 mm layer and switch white → black
- Make characters at least 10 mm tall. 4–6 mm characters got squashed

## Caution

- Be careful with anything you control remotely, such as locks or the power to a 3D printer. Use at your own risk.

## License

- Code and 3D data in this repository: MIT License (`LICENSE`)
- The font (Noto Sans CJK JP) is not included (SIL Open Font License)

Blog post (Japanese): https://bey.jp/?p=119506
