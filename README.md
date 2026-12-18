<div align="center">

<h1>📱 RedMagic 11 Pro (NX809J) – 165Hz Display Overclock (DTBO)</h1>

<p>
  <img src="https://img.shields.io/badge/Android-16-green" alt="Android">
  <img src="https://img.shields.io/badge/SoC-Snapdragon%208%20Elite-red" alt="Snapdragon">
  <img src="https://img.shields.io/badge/Display-165Hz%20Verified-blue" alt="Display">
  <img src="https://img.shields.io/badge/By-Clenix%20%2F%20Kahraman-111827" alt="Author">
</p>

<p>This repository provides the modified DTBO (Device Tree Blob Overlay) image that unlocks a <b>real</b> 165Hz panel refresh rate on the RedMagic 11 Pro (NX809J), up from the stock 144Hz.</p>

<p><b>⚠️ DISCLAIMER:</b><br>
Modifying system partitions voids your warranty. A bad DTBO flash will cause a bootloop. You MUST have a full backup of your stock dtbo and a way to restore it (TWRP or fastboot) before proceeding. Proceed at your own risk.</p>

</div>

> [!IMPORTANT]
> **This is v2.** The earlier `dtbo_165safe.img` only changed the DSI timing (`mdp-transfer-time`). Android reported 165Hz, but measured frame presentation stayed at ~144Hz (6.92 ms), so the effect was largely cosmetic. This version also reprograms the panel's internal oscillator (OSC) and presents frames every **6.06 ms** (165Hz), measured on device. See [Verification](#-verification).

<hr>

## 📌 Overview
The RM692H5 panel (BF375, 1216×2688, 4-lane DSI, DSC command mode) only scans out faster if its **own oscillator registers** are changed. Raising the DSI timing alone makes the software believe in 165Hz while the panel keeps scanning at 144Hz. This patch does both, and adds a restore sequence so switching back from 165Hz to 144/120/90/60Hz leaves the panel in its default state.

## ⚙️ Technical Details

Only the panel node of **one** dtb inside the dtbo (entry #26, board-id `0x08`) is modified. The other 40 dtbs stay byte-for-byte identical, the entry count stays at 41.

| Part | Stock | This patch |
|---|---|---|
| Modes (`timing@N`) | 60 / 90 / 120 / 144 | 60 / 90 / 120 / 144 / **165** (`timing@4`) |
| `qcom,mdss-mdp-transfer-time-us` | 6235 µs (144Hz) | **5454 µs** (165Hz) |
| PHY timings (165Hz) | – | `00 29 09 09 1a 18 09 09 09 02 04 00 24 0e` |
| Panel OSC registers (DCS page `0xD4`) | untouched | 165Hz: `14 00, 1c 00, 23 03, 24 e2, 14 83` (+ `fe 40 / 6f 4a`) |
| 60–144Hz switch commands | – | OSC restore prefix `fe d4 / 14 00 / 1c 01 / 23 05 / 24 af` and `fe 40 / 6f 61` suffix |
| DCS `0x2f` (framerate) at 165Hz | – | `0x00`, same panel tables as 144Hz |

* The 165Hz mode is the stock 144Hz panel configuration with a faster oscillator and re-derived DSI/PHY timing (`mdp-transfer-time × fps ≈ 900000` holds for every mode).
* The OSC sequence is also added to the 165Hz `on-command`, so the panel is configured correctly if it is initialised directly in that mode.
* 185Hz and 240Hz timings exist in the community image this work is based on. They are **not included** here (untested, and the panel driver limits are unknown).

## ✨ Key Changes Summary
| Component | Timing-only build (`dtbo_165safe`) | This build |
|---|---|---|
| Android reports 165Hz | ✅ | ✅ |
| Panel actually scans at 165Hz | ❌ (stayed ~144Hz) | ✅ (6.06 ms present interval) |
| Switching 165 → 144/120/90/60 | – | OSC restored by the switch commands |
| Patch method | Hand-edited timing node | Reproducible script (`patch_dtbo.py`) + verify mode |

## ✅ Verification
Measured on device (stock firmware `REDMAGIC/NX809J-UN/NX809J:16/BQ2A.250705.001-BP2A.250605.031.A3/20260320.092922`, 165Hz selected):

| Check | Result |
|---|---|
| `dumpsys SurfaceFlinger` active mode | **165.00 Hz** |
| `supportedRefreshRates` | 60, 165, 144, 120, 90 |
| `gfxinfo` `DisplayPresentTime` interval (n = 1179) | median **6.06 ms**, p10 = p90 = 6.06 ms |
| Same measurement on the timing-only build | 6.92 ms (≈144Hz) |

* The only trustworthy check is the **present interval** (6.06 ms = 165Hz). Web test pages such as TestUFO and fps overlays report what the software requests, not what the panel scans.
* Boots normally, no bootloop.

<!-- add the 165→144→120→90→60→165 round-trip measurements here after testing -->

<hr>

<div align="center">

<h2>📸 Screenshots</h2>

<p>Chronological flashing / verification process (oldest → newest):</p>

<p align="center">
  <img src="Screenshot_20261018_150710.jpg" width="300" alt="Screenshot 1"><br>
  <img src="Screenshot_20261018_150717.jpg" width="300" alt="Screenshot 2"><br>
  <img src="Screenshot_20261018_150721.jpg" width="300" alt="Screenshot 3"><br>
  <img src="Screenshot_20261018_150729.jpg" width="300" alt="Screenshot 4"><br>
  <img src="Screenshot_20261018_150753.jpg" width="300" alt="Screenshot 5"><br>
  <img src="Screenshot_20261018_150755.jpg" width="300" alt="Screenshot 6"><br>
  <img src="Screenshot_20261018_150801.jpg" width="300" alt="Screenshot 7"><br>
  <img src="Screenshot_20261018_150803.jpg" width="300" alt="Screenshot 8">
</p>

<p><em>Captured on the earlier timing-only build; the flashing and verification flow is the same.</em></p>

<hr>

<h2>🎯 Optional: Target List & FPS Boost Settings (PUBG Mobile)</h2>

<p>Settings used during testing. Per-game behaviour varies (see Notes below) (Meanwhile, you no longer need to install the lposed module that spoofs the FPS counter.)(I'm talking about the one in this photo)⤵️.</p>

<p align="center">
  <img src="Screenshot_20261018_151959.jpg" width="300" alt="Target List Settings"><br>
  <em>Target List settings – ensure these options are selected.</em><br><br>

  <img src="Screenshot_PUBG MOBILE_20261018_152418.jpg" width="300" alt="FPS Boost Settings 1"><br>
  <img src="Screenshot_PUBG MOBILE_20261018_152432.jpg" width="300" alt="FPS Boost Settings 2"><br>
  <em>FPS Boost settings – apply these exact configurations for maximum frame rate (I strongly recommend that you install this.).</em>
</p>

</div>

<hr>

## ⚠️ Hardware & Notes
* Tested on **NX809J (RedMagic 11 Pro)** only, panel **BF375 / RM692H5**. Other models or panels: do not flash.
* The patch expects the stock 60/90/120/144Hz panel node and refuses to run otherwise (already patched, different firmware layout).
* This changes what the **panel** can do. Whether an app or game actually renders at 165 fps is decided by the app and by ZTE's game frame-rate control. Some games still cap themselves at 144 or request a lower rate. That is not addressed by this DTBO.
* Keep the **inactive slot on stock** dtbo. If the active slot ever fails, the device can fall back to it.
* After a firmware update the dtbo may be replaced by the stock one. Re-run the patcher on the new stock dtbo.

## 🛠️ Prerequisites
1. Root access (Magisk or KernelSU), for the Termux method. Or a PC with `adb` and `fastboot` and an unlocked bootloader.
2. A backup of your stock dtbo (command below).
3. TWRP or fastboot access to restore it if needed.

## 🚀 Installation

### Method 1: Termux / Root (recommended, detects the active slot)

**Step 1:** Back up your stock dtbo and note its hash (one command):

```
su -c 'S=$(getprop ro.boot.slot_suffix); dd if=/dev/block/by-name/dtbo$S of=/sdcard/dtbo_stock_backup.img bs=4M && sha256sum /sdcard/dtbo_stock_backup.img'
```

**Step 2:** Download `dtbo_165_osc.img` from the Releases tab and copy it to `/sdcard/`. Check it against `SHA256SUMS`.

**Step 3:** Flash it to the active slot (one command):

```
su -c 'S=$(getprop ro.boot.slot_suffix); dd if=/sdcard/dtbo_165_osc.img of=/dev/block/by-name/dtbo$S bs=4M conv=fsync && sync'
```

**Step 4:** Reboot, then select 165Hz in Settings → Display → Refresh rate.

### Method 2: PC / Fastboot

```
adb reboot bootloader
fastboot getvar current-slot
fastboot flash dtbo_a dtbo_165_osc.img
fastboot reboot
```

Replace `dtbo_a` with `dtbo_b` if `current-slot` says `b`.

### Build it yourself from your own stock dtbo
`patch_dtbo.py` (Python 3, no `dtc` needed) applies the exact same changes to **your** stock dump and verifies the result:

```
python3 patch_dtbo.py patch /sdcard/dtbo_stock_backup.img /sdcard/dtbo_165_osc.img && python3 patch_dtbo.py verify /sdcard/dtbo_165_osc.img
```

Use `--entry N` if your stock dtbo keeps the BF375 `magic` panel in a different entry (default 26).

## 🔄 How to Recover (Unbrick Guide)
If your device bootloops, hangs on the boot logo, or shows screen artifacts:

**Step 1:** Boot into TWRP (**Volume Up + Power**) → **Advanced > Terminal**.

**Step 2:** Restore your stock backup (one command):

```
S=$(getprop ro.boot.slot_suffix); dd if=/sdcard/dtbo_stock_backup.img of=/dev/block/by-name/dtbo$S bs=4M conv=fsync && sync
```

**Step 3:** If it still loops, restore the whole set from the official firmware via fastboot: `boot`, `vendor_boot`, `dtbo`, `init_boot`, `vbmeta`, `vbmeta_system`. Restoring only `boot` and `vendor_boot` did **not** fix a bad dtbo in our testing.

## 🛠️ Module Architecture & Context

    Target:        NX809J (RedMagic 11 Pro) · BF375 / RM692H5 · 1216x2688 · DSC command mode
    Patched dtb:   dtbo entry #26 (board-id 0x08), panel node only
    Modes:         60 / 90 / 120 / 144 / 165
    165Hz timing:  mdp-transfer 5454 us · OSC page 0xD4 reprogrammed
    Restore:       OSC defaults re-applied on every 60-144Hz mode switch
    Tooling:       patch_dtbo.py (patch + verify), pure Python 3
    Tested on:     REDMAGIC/NX809J-UN/NX809J:16/BQ2A.250705.001-BP2A.250605.031.A3/20260320.092922
    Author:        Clenix/Kahraman

## 🤝 Credits
* **Clenix / Kahraman** – analysis, timing and OSC sequence integration, patch tooling, on-device testing.
* The OSC register sequence comes from a community experimental image (`NX809J_BF375_60_90_120_144_165_185_240_OSC13_C290d796_experimental`). Original author unknown, credit welcome. Open an Issue if it is yours.
* Feel free to open an Issue if you test 185Hz or have round-trip results from other firmware versions.

## ⚠️ Disclaimer & No Liability
* **Use at your own risk.** Unofficial community project, not endorsed by ZTE/nubia/RedMagic.
* **Developer accepts NO responsibility** for bricked devices, data loss, panel damage, warranty voids or any other damage.
* Always keep a verified backup of your stock dtbo.

**By:** Clenix / Kahraman ([KahramanEdit](https://github.com/KahramanEdit))
*Built for the RedMagic 11 Pro (NX809J)*
