# Athena75-moregifs
Custom firmware for KBDfans Athena75 keyboard **(hotswap RGB PCB)** that adds more GIF slots


Custom patched RP2040 firmwares and matching web converters for the **KBDfans Athena 75 (HOTSWAP RGB PCB)** that expand the built-in LCD GIF storage from the factory **6 slots** (`GIF0`–`GIF5`) up to **11, or 15 slots** by utilizing the full 16 MB onboard flash chip.
You can probably mod the firmware even more to be able to skip all the .uf2 conversion and just upload .gif files directly on it, but this mod is easy as pie and takes less than 5 minutes.
I've tried to get even more GIF slots into it, but 70% of the converted gifs that I use end up just a bit under 1536kb when converted to .uf2 and increasing the amount of gifs decreases the size and frame limit even more.

> **Disclaimer:** Flashing custom firmware is done at your own risk. Always keep `athena_stock_fw.uf2` handy so you can revert to factory firmware at any time. **Only tested on hotswap rgb version.**

---

## Live Web Converters
Open the converter matching the firmware flashed on your keyboard:
* **[Open 11-Slot GIF Converter (`GIF0`–`GIF10`)](https://moxich-code.github.io/Athena75-moregifs/athena_11slots.html)** — *Recommended (1 MB / slot, up to 31 frames)*
* **[Open 15-Slot GIF Converter (`GIF0`–`GIF14`)](https://moxich-code.github.io/Athena75-moregifs/athena_15slots.html)** — *768 KB / slot, up to 23 frames*

## Direct Firmware Downloads
* **[Download `athena_hotswap_rgb_11slots_fw.uf2`](https://github.com/moxich-code/Athena75-moregifs/releases/download/1.0.0/athena_hotswap_rgb_11slots_fw.uf2)** — 11 Slots (`GIF0`–`GIF10`)
* **[Download `athena_hotswap_rgb_15slots_fw.uf2`](https://github.com/moxich-code/Athena75-moregifs/releases/download/1.0.0/athena_hotswap_rgb_15slots_fw.uf2)** — 15 Slots (`GIF0`–`GIF14`)
* **[Download `athena_hotswap_rgb_stock_fw.uf2`](https://github.com/moxich-code/Athena75-moregifs/releases/download/1.0.0/athena_hotswap_rgb_stock_fw.uf2)** — Original 6-slot firmware dump from my board (`GIF0`–`GIF5`)

---

## Slot Overview & Size Limits

The Athena 75 stores animations as uncompressed 128×128 RGB565 QMK Quantum Painter (`QGF`) frames (`32 KB` per frame).

| Firmware Version | Total Slots | Caps Lock / Typing | Standard Cycle Slots | Flash Size / Slot | Max `.uf2` File Size | Max Frames |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Stock** | 6 | `GIF0`, `GIF1` | `GIF2` – `GIF5` | 1 MB – 2 MB | 2,048 KB – 4,096 KB | 30 / 62 |
| **11-Slot Mod** | 11 | `GIF0`, `GIF1` | `GIF2` – `GIF10` | **1,024 KB** | **2,048 KB** | **31** |
| **15-Slot Mod** | 15 | `GIF0`, `GIF1` | `GIF2` – `GIF14` | **768 KB** | **1,536 KB** | **23** |

* **`GIF0_CapsLock`:** Displays automatically when Caps Lock is active.
* **`GIF1_Typing`:** Displays and scales playback speed while typing.
* **`GIF2` and above:** Standard idle animations cycled via the badge key or `LShift + RShift + G`.

---

## Installation & Usage

### 1. Flash the Custom Firmware
1. Unplug your Athena 75.
2. Hold down the **Esc** key and plug the USB cable back in to enter RP2040 `BOOTSEL` mode (`RPI-RP2` drive appears).
3. Drag and drop your chosen firmware file (e.g., **`athena_hotswap_rgb_11slots_fw.uf2`**) onto the `RPI-RP2` USB drive.
4. The keyboard will automatically reboot with the expanded slot table active.

### 2. Convert & Upload GIFs
1. Open the matching HTML converter (e.g., **`athena_hotswap_rgb_11slots.html`**) in any modern browser.
2. Select a `.gif` file, crop and convert it to `.uf2` file.
3. Check the downloaded `.uf2` file size against the table above (2048kb for 11 slots/1536kb for 15 slots) so it does not overwrite the next slot.
4. Put the keyboard into `BOOTSEL` mode (hold **Esc** while plugging in) and drag the generated `.uf2` file onto the `RPI-RP2` drive.

### Restoring Stock Firmware
1. Enter `BOOTSEL` mode (hold **Esc** while plugging in).
2. Drag and drop **`athena_hotswap_rgb_stock_fw.uf2`** onto the `RPI-RP2` drive.

---

## Technical Details (Flash Memory Map)

The Athena 75 uses a single **RP2040** with **16 MB (`128 Mb`)** of XIP SPI flash (`0x10000000`–`0x11000000`). The first 4 MB holds the Vial-QMK + Quantum Painter firmware, leaving **12 MB** for GIF storage:

* **11-Slot Layout:** `0x10400000` to `0x10E00000` (`0x100000` / 1 MB stride)
* **15-Slot Layout:** `0x10400000` to `0x10F40000` (`0x0C0000` / 768 KB stride)

---

## Credits
* Original web converter and Vial-QMK port by [OpenKBD](https://github.io).
