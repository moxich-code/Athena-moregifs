# Athena-moregifs
Custom patched RP2040 firmwares and matching web converters for the **KBDfans Athena75/Athena1800** keyboards that expand the built-in LCD GIF storage from the factory **6 slots** (`GIF0`–`GIF5`) up to **11, or 15 slots** by utilizing the full 16 MB onboard flash chip. 
Python script to make custom amount of GIF slots with specific sizes.

> **Disclaimer:** Flashing custom firmware is done at your own risk. **Only tested on Athena75 hotswap rgb version.**

---

## Live Web Converters
Open the converter matching the firmware flashed on your keyboard:
* **[Open 11-Slot GIF Converter (`GIF0`–`GIF10`)](https://moxich-code.github.io/Athena-moregifs/athena_11slots.html)** — *(1 MB / slot, up to 31 frames)*
* **[Open 15-Slot GIF Converter (`GIF0`–`GIF14`)](https://moxich-code.github.io/Athena-moregifs/athena_15slots.html)** — *768 KB / slot, up to 23 frames*

---

## Slot Overview & Size Limits

Athena keyboards use a single **RP2040** with **16 MB (`128 Mb`)** of XIP SPI flash (`0x10000000`–`0x11000000`). The first 4 MB holds the Vial-QMK + Quantum Painter firmware, leaving **12 MB** for GIF storage:

* **11-Slot Layout:** `0x10400000` to `0x10E00000` (`0x100000` / 1 MB stride)
* **15-Slot Layout:** `0x10400000` to `0x10F40000` (`0x0C0000` / 768 KB stride)

| Firmware Version | Total Slots | Caps Lock / Typing | Standard Cycle Slots | Flash Size / Slot | Max `.uf2` File Size | Max Frames |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Stock** | 6 | `GIF0`, `GIF1` | `GIF2` – `GIF5` | 1 MB – 2 MB | 2,048 KB – 4,096 KB | 31 / 62 |
| **11-Slot Mod** | 11 | `GIF0`, `GIF1` | `GIF2` – `GIF10` | **1,024 KB** | **2,048 KB** | **31** |
| **15-Slot Mod** | 15 | `GIF0`, `GIF1` | `GIF2` – `GIF14` | **768 KB** | **1,536 KB** | **23** |

* **`GIF0_CapsLock`:** Displays automatically when Caps Lock is active.
* **`GIF1_Typing`:** Displays and scales playback speed while typing.
* **`GIF2` and above:** Standard idle animations cycled via the badge key or `LShift + RShift + G`.

Athena keyboards store animations as uncompressed 128×128 RGB565 QMK Quantum Painter (`QGF`) frames (`32 KB` per frame).
Stock firmware allocates 1024kb for GIF0 (capslock) and 2048kb for each one of the other 5 gifs. On top of that there were another unused 2048kb of memory.
Considering that all GIFs are displayed on a 0.8 inch 128x128 LCD screen, allocating this much space for each one felt wasteful.

Mods just rearrange the memory table to 1024kb or 768kb per slot and modify the wrap around to 10 and 14.
You can add more GIF slots by optimising memory table relative to the size of each GIF in your collection by creating custom sized slots using **Custom Slot Layout Builder Script.**

If you create more than 16 slots the keyboard will wrap around on reboot on slots past 15 because it can't store more that 16 values in 4-bit EEPROM bitfield.
Slots 0–15 save and reload properly after unplugging your keyboard, whereas slots 16–20 wrap around on reboot (GIF 16 resets to GIF 0, GIF 17 to GIF 1, etc.).

---

## Custom Slot Layout Builder Script

### Requirements
* **Python 3.8+**
* One of the stock firmware `.uf2` files from the **[Releases Page](https://github.com)** (or from [KBDfans](https://kbdfans.com/apps/kbd-notify/faq-downloads#download-firmware)) placed in the same folder as the script:
  * **Athena 75 RGB:** `athena75_rgb_stock.uf2` or `kbdfans_athena75_rgb_vial.uf2`
  * **Athena 75 Non-RGB / Solder:** `athena75_solder_stock.uf2`, or `kbdfans_athena75_vial.uf2`
  * **Athena 1800 RGB:** `athena1800_rgb_stock.uf2`, or `kbdfans_athena1800_rgb_vial.uf2`
  * **Athena 1800 Non-RGB / Solder:** `athena1800_solder_stock.uf2`, or `kbdfans_athena1800_vial.uf2`
* **`athena_11slots.html`** (or `athena_15slots.html`) in the same folder to serve as the HTML template.

<details>
<summary>Click to view source code for the Custom Slot Layout Builder Script</summary>

```python
import os, re, struct, sys

MAX_FLASH_KB = 12288

PCB_VARIANTS = {
    "1": (
        ["athena75_rgb_stock.uf2", "kbdfans_athena75_rgb_vial.uf2"],
        "athena75_rgb",
        "Athena 75 RGB (VIAL_DQ5I)",
    ),
    "2": (
        ["athena_dq5i_stock.uf2", "athena75_solder_stock.uf2", "kbdfans_athena75_vial.uf2"],
        "athena75_solder",
        "Athena 75 Non-RGB / Solder (VIAL_DQ5I)",
    ),
    "3": (
        ["athena1800_dq9o_stock.uf2", "athena1800_rgb_stock.uf2", "kbdfans_athena1800_rgb_vial.uf2"],
        "athena1800_rgb",
        "Athena 1800 RGB (VIAL_DQ9O)",
    ),
    "4": (
        ["athena1800_dq69_stock.uf2", "athena1800_solder_stock.uf2", "kbdfans_athena1800_vial.uf2"],
        "athena1800_solder",
        "Athena 1800 Non-RGB (VIAL_DQ69)",
    ),
}

def find_stock_file(candidates):
    for fname in candidates:
        if os.path.exists(fname):
            return fname
    return None

def format_uf2_limit(flash_kb):
    uf2_kb = flash_kb * 2
    if uf2_kb >= 1024 and uf2_kb % 1024 == 0:
        return f"{uf2_kb // 1024}MB"
    if uf2_kb >= 1024:
        return f"{uf2_kb / 1024:.2f}".rstrip("0").rstrip(".") + "MB"
    return f"{uf2_kb}KB"

def patch_firmware(in_uf2, out_uf2, slot_addrs):
    with open(in_uf2, "rb") as f:
        uf2_data = f.read()

    blocks = len(uf2_data) // 512
    max_addr = 0
    chunks = {}
    for i in range(blocks):
        off = i * 512
        magic0, _, _, addr, size, _, _, _ = struct.unpack("<8I", uf2_data[off:off+32])
        if magic0 == 0x0A324655 and addr >= 0x10000000:
            rel = addr - 0x10000000
            chunks[rel] = uf2_data[off+32:off+32+size]
            max_addr = max(max_addr, rel + size)

    rom = bytearray(b"\xff" * max(max_addr, 0x40000))
    for rel, data in chunks.items():
        rom[rel:rel+len(data)] = data

    off_cycler = rom.find(bytes.fromhex("01 33 db b2 05 2b 00 d9 01 23"))
    assert off_cycler != -1, "Button cycler signature not found!"
    cmp_cycler_off = off_cycler + 4

    cmp_loader_off = next(
        (i for i in range(0, len(rom) - 6, 2)
         if rom[i] == 0x05 and rom[i+1] == 0x2B and rom[i+3] == 0xD9 and rom[i+4] == 0x29 and rom[i+5] == 0x70),
        -1
    )
    assert cmp_loader_off != -1, "GIF loader signature not found!"

    cmp_val_off = next(
        (i for i in range(cmp_loader_off - 0x150, cmp_loader_off, 2)
         if rom[i] == 0x0A and rom[i+1] == 0x2A and rom[i+3] in (0xD8, 0xD9)),
        -1
    )
    assert cmp_val_off != -1, "Slot validator signature not found!"

    orig_table = struct.pack("<6I", 0x10400000, 0x10500000, 0x10600000, 0x10800000, 0x10A00000, 0x10C00000)
    table_off = rom.find(orig_table)
    assert table_off != -1, "Original 6-slot pointer table not found!"
    ptr_off = rom.find(struct.pack("<I", 0x10000000 + table_off))
    assert ptr_off != -1, "Pointer to GIF table not found!"

    new_table_off = 0x3F000
    slot_count = len(slot_addrs)
    assert rom[new_table_off : new_table_off + 4 * slot_count] == b"\xff" * (4 * slot_count), "0x3F000 area is not empty!"

    max_idx = slot_count - 1
    rom[new_table_off : new_table_off + 4 * slot_count] = struct.pack(f"<{slot_count}I", *slot_addrs)
    rom[ptr_off : ptr_off + 4] = struct.pack("<I", 0x10000000 + new_table_off)
    rom[cmp_cycler_off : cmp_cycler_off + 2] = bytes([max_idx, 0x2B])
    rom[cmp_val_off : cmp_val_off + 2] = bytes([max_idx, 0x2A])
    rom[cmp_loader_off : cmp_loader_off + 2] = bytes([max_idx, 0x2B])

    num_blocks = len(rom) // 256
    out = bytearray()
    for i in range(num_blocks):
        hdr = struct.pack("<8I", 0x0A324655, 0x9E5D5157, 0x00002000, 0x10000000 + i * 256, 256, i, num_blocks, 0xE48BFF56)
        out += hdr + rom[i * 256 : (i + 1) * 256] + b"\x00" * 220 + struct.pack("<I", 0x0AB16F30)

    with open(out_uf2, "wb") as f:
        f.write(out)

def build_html(template_html, out_html, slot_addrs, sizes_kb):
    with open(template_html, "r", encoding="utf-8") as f:
        html = f.read()

    slot_count = len(slot_addrs)
    html = html.replace('id="saveUf2_0">GIF0_CapsLock</button>', f'id="saveUf2_0">GIF0_CapsLock ({format_uf2_limit(sizes_kb[0])})</button>')
    html = html.replace('id="saveUf2_1">GIF1_Typing</button>', f'id="saveUf2_1">GIF1_Typing ({format_uf2_limit(sizes_kb[1])})</button>')

    rows = []
    for s in range(2, slot_count, 5):
        btns = "".join(
            f'<button class="uf2-button" id="saveUf2_{i}">GIF{i} ({format_uf2_limit(sizes_kb[i])})</button>'
            for i in range(s, min(s + 5, slot_count))
        )
        rows.append(btns)
    new_btns = '<div class="uf2-row">' + '</div><div class="uf2-row">'.join(rows) + '</div>'

    html, c1 = re.subn(
        r'<div class="uf2-row">\s*<button[^>]*id="saveUf2_2".*?</div>(?:\s*<div class="uf2-row">\s*<button[^>]*id="saveUf2_7".*?</div>)?',
        new_btns,
        html,
        count=1,
        flags=re.DOTALL,
    )
    assert c1 == 1, "Could not update HTML button rows!"

    new_cfg = "const UF2_BUTTON_CONFIG=[" + ",".join(
        f"{{id:'saveUf2_{i}',address:0x{slot_addrs[i]:08X}}}"
        for i in range(slot_count)
    ) + "];"
    html, c2 = re.subn(r"const UF2_BUTTON_CONFIG=\[[^\]]+\];", new_cfg, html, count=1)
    assert c2 == 1, "Could not update UF2_BUTTON_CONFIG!"

    html = re.sub(r"\(\d+-Slot[^)]*\)", f"({slot_count}-Slot Custom Mod)", html)
    with open(out_html, "w", encoding="utf-8") as f:
        f.write(html)

def main():
    os.chdir(os.path.dirname(os.path.abspath(__file__)))
    print("==========================================================")
    print("  Athena 75 / 1800 Custom GIF Slot Layout Builder")
    print("==========================================================")
    print(f"Working folder: {os.getcwd()}")
    print(f"Total flash budget for GIFs: {MAX_FLASH_KB} KB (12 MB)")
    print("Note: Every slot size must be a multiple of 4 KB (e.g. 512, 768, 1024).")
    print("Note: Up to 16 slots (GIF0..GIF15) persist across reboots.\n")

    while True:
        try:
            slot_count = int(input("How many total GIF slots do you want (2..32)? ").strip())
            if 2 <= slot_count <= 32:
                break
        except ValueError:
            pass
        print("Please enter a number between 2 and 32.")

    if slot_count > 16:
        print("Warning: Slots >= 16 will work while powered on, but wrap modulo 16 after reboot.")

    print("\nChoose how to enter slot sizes (in KB of flash; max .uf2 file size = 2x flash):")
    print("  1) Enter one equal size for ALL slots")
    print("  2) Enter a custom size for EACH slot individually")
    mode = input("Select 1 or 2: ").strip() or "2"

    sizes_kb = []
    if mode == "1":
        default_kb = ((MAX_FLASH_KB // slot_count) // 4) * 4
        while True:
            try:
                raw = input(f"Flash size per slot in KB [{default_kb}]: ").strip()
                kb = int(raw) if raw else default_kb
                if kb >= 64 and kb % 4 == 0 and kb * slot_count <= MAX_FLASH_KB:
                    sizes_kb = [kb] * slot_count
                    break
            except ValueError:
                pass
            print(f"Must be a multiple of 4 KB and total <= {MAX_FLASH_KB} KB.")
    else:
        rem_kb = MAX_FLASH_KB
        for i in range(slot_count):
            role = "CapsLock" if i == 0 else ("Typing" if i == 1 else "Standard")
            rem_slots = slot_count - i
            suggest = ((rem_kb // rem_slots) // 4) * 4
            while True:
                try:
                    raw = input(f"  Slot {i} ({role}) flash KB [remaining: {rem_kb} KB, suggested: {suggest}]: ").strip()
                    kb = int(raw) if raw else suggest
                    if kb >= 64 and kb % 4 == 0 and kb <= rem_kb:
                        sizes_kb.append(kb)
                        rem_kb -= kb
                        break
                except ValueError:
                    pass
                print(f"  Invalid size. Must be >= 64 KB, divisible by 4, and <= {rem_kb} KB remaining.")

    slot_addrs = []
    cur = 0x10400000
    for kb in sizes_kb:
        slot_addrs.append(cur)
        cur += kb * 1024

    print("\n--- Summary of Your Custom Layout ---")
    for i, (addr, kb) in enumerate(zip(slot_addrs, sizes_kb)):
        frames = (kb * 1024 - 28) // 32784
        print(f"  GIF{i:<2} -> 0x{addr:08X} | {kb:>4} KB flash (max {kb*2:>4} KB .uf2 | up to {frames} frames)")
    print(f"Total flash used: {sum(sizes_kb)} KB / {MAX_FLASH_KB} KB\n")

    print("Which stock firmware .uf2 file(s) would you like to patch?")
    for k, (candidates, _, label) in PCB_VARIANTS.items():
        found = find_stock_file(candidates)
        status = f"FOUND: {found}" if found else f"not found ({', '.join(candidates)})"
        print(f"  {k}) {label} [{status}]")
    print("  A) Patch ALL stock .uf2 files found in this folder")
    choice = input("Select 1, 2, 3, 4, or A [A]: ").strip().upper() or "A"

    targets = list(PCB_VARIANTS.values()) if choice == "A" else [PCB_VARIANTS[choice]]
    for candidates, prefix, label in targets:
        in_uf2 = find_stock_file(candidates)
        if in_uf2:
            out_uf2 = f"{prefix}_{slot_count}slots_custom_fw.uf2"
            patch_firmware(in_uf2, out_uf2, slot_addrs)
            print(f"[OK] Built firmware: {out_uf2} (from {in_uf2})")

    tpl = find_stock_file(["athena_11slots.html", "athena_15slots.html", "athena_16slots.html"])
    if tpl:
        out_html = f"athena_{slot_count}slots_custom.html"
        build_html(tpl, out_html, slot_addrs, sizes_kb)
        print(f"[OK] Built converter: {out_html} (from {tpl})")
    else:
        print("[!] No template HTML (athena_11slots.html / athena_15slots.html) found in folder; skipped HTML generation.")

if __name__ == "__main__":
    main()
```

</details>


### How to Run the script
1. Open a terminal/PowerShell in the folder containing the script, stock `.uf2`, and `.html` template.
2. Run the script.
3. Enter your desired **number of slots (`2`–`16`)** and choose either **equal sizes** or **custom KB per slot** (every slot size must be a multiple of `4 KB`, and total flash cannot exceed `12,288 KB` / `12 MB`).
4. The script outputs:
   * `<pcb>_<N>slots_custom_fw.uf2` — Your custom patched firmware ready to flash in `BOOTSEL` mode.
   * `athena_<N>slots_custom.html` — Your custom web converter with each slot button labeled with its exact `.uf2` size limit.

---

## Installation & Usage of Custom Firmware

### 1. Flash the Custom Firmware
1. Unplug your Athena keyboard.
2. Hold down the **Esc** key and plug the USB cable back in to enter RP2040 `BOOTSEL` mode (`RPI-RP2` drive appears).
3. Drag and drop your chosen firmware file (e.g., **`athena75_rgb_11slots_fw.uf2`**) onto the `RPI-RP2` USB drive.
4. The keyboard will automatically reboot with the expanded slot table active.

### 2. Convert & Upload GIFs
1. Open the matching HTML converter (e.g., **`athena_11slots.html`**) in any modern browser.
2. Select a `.gif` file, crop and convert it to `.uf2` file.
3. Check the downloaded `.uf2` file size against the table above (2048kb for 11 slots/1536kb for 15 slots) so it does not overwrite the next slot.
4. Put the keyboard into `BOOTSEL` mode (hold **Esc** while plugging in) and drag the generated `.uf2` file onto the `RPI-RP2` drive.

### Restoring Stock Firmware
1. Enter `BOOTSEL` mode (hold **Esc** while plugging in).
2. Drag and drop the corresponding **`_stock_fw.uf2`** onto the `RPI-RP2` drive.

---

## Technical Details (Flash Memory Map)

Athena keyboards use a single **RP2040** with **16 MB (`128 Mb`)** of XIP SPI flash (`0x10000000`–`0x11000000`). The first 4 MB holds the Vial-QMK + Quantum Painter firmware, leaving **12 MB** for GIF storage:

* **11-Slot Layout:** `0x10400000` to `0x10E00000` (`0x100000` / 1 MB stride)
* **15-Slot Layout:** `0x10400000` to `0x10F40000` (`0x0C0000` / 768 KB stride)

---

## Credits
* Original web converter and Vial-QMK port by [OpenKBD](https://openkbd.github.io).
* Keyboard design by [KBDfans](https://kbdfans.com)
