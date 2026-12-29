# PitchBlack Recovery Project (PBRP) for `rodin`

Releases, flashing guide, and the **Rodin Repacker** companion app for **Xiaomi POCO X7 Pro / Redmi Turbo 4 (`rodin`, MediaTek MT6899)**.

> **Note:** This repository hosts **documentation and official releases only** (no device-tree source code).

---

## Downloads

Get the latest files from [**Releases → Latest**](https://github.com/nader295/PitchBlack-rodin/releases/latest):

| File | Description |
| :--- | :--- |
| `PBRP-rodin-Universal-AVB-DISABLED.img` | Prebuilt Universal recovery image (**unsigned / AVB disabled**). Use this on almost all unlocked-bootloader setups. |
| `PBRP-rodin-Universal-AVB-ENABLED.img` | Prebuilt Universal recovery image (**AVB footer enabled**). Use only if your setup keeps AVB verification enabled. |
| `Rodin-Repacker-PBRP.apk` | Android companion app (8 languages, English default) to inject **your own ROM/kernel modules** into our Universal base. |
| `RODIN-PBRP-SHA256SUMS.txt` | SHA-256 checksums to verify every downloaded file. |

---

## Which Method Should I Use?

| Your situation | Recommended method |
| :--- | :--- |
| Your ROM/kernel is already in the **Supported List** below | **Method 1: Direct `.img` flash** (fastest) |
| You are on a **different custom ROM or custom kernel** (e.g., Yuki, EVONIX, or a newer 6.6.x build) and direct `.img` bootloops or loses touch/decryption | **Method 2: `Rodin-Repacker-PBRP.apk`** (recommended for universal compatibility) |

---

## Method 1: Flashing the Prebuilt `.img` Directly

1. Download **`PBRP-rodin-Universal-AVB-DISABLED.img`** from Releases.
2. Reboot your phone to **Bootloader (Fastboot)**.
3. Flash it (no slot suffix needed — Fastboot automatically flashes the active slot):
   ```bash
   fastboot flash vendor_boot PBRP-rodin-Universal-AVB-DISABLED.img
   fastboot reboot recovery
   ```

> **Always keep a copy of your current ROM's stock `vendor_boot.img`** before flashing, so you can easily revert if needed.

---

## Method 2: Using `Rodin-Repacker-PBRP.apk` (Step-by-Step)

The app takes our proven **Universal PBRP base image** and injects **only your ROM's kernel modules**, maximizing boot, touch, USB-OTG, and decryption compatibility on custom ROMs and custom kernels.

### Step 1 — Install & Open the App
Download and install **`Rodin-Repacker-PBRP.apk`** on your phone (English is the default; 8 languages are supported).

### Step 2 — Choose Your Source `vendor_boot`
- **No Root (recommended for everyone):** Tap **Select `vendor_boot.img`** and pick the stock `vendor_boot.img` extracted from your current ROM ZIP.
- **With Root:** Tap **Dump from device** to automatically read the currently running `vendor_boot` partition.

### Step 3 — Recovery Base
The app automatically downloads the matching **`PBRP-rodin-Universal-AVB-DISABLED.img`** from Releases in the background (with a progress bar), or lets you pick a local `.img` file.

### Step 4 — Repack Options (For Beginners)
- **`Force LZ4 ramdisk`:** Leave **OFF**. Turn it ON only if your custom kernel fails to boot `zstd` ramdisks (the app already turns it on automatically when `CONFIG_RD_ZSTD` is missing).
- **`Keep ROM's DTB & cmdline (Advanced)`:** Leave **OFF (recommended)**. When OFF, the app keeps our tested Universal header, DTB, dual-path fstab, and untouched recovery — injecting **only** your ROM's kernel modules. Turn it ON only if your custom kernel refuses to boot with the Universal DTB.

### Step 5 — Build & Flash
1. Tap **Build Custom Image**.
2. The ready-to-flash file is saved to:
   ```text
   Download/RodinRepacker/PBRP-rodin-repacked.img
   ```
3. Reboot to **Fastboot** and flash it via PC (or a second phone with Bugjaeger + OTG):
   ```bash
   fastboot flash vendor_boot PBRP-rodin-repacked.img
   fastboot reboot recovery
   ```

> **Note:** On `rodin`, the bootloader write-protects `vendor_boot` while Android is booted, so always flash from **Fastboot**.

---

## Supported ROMs & Kernels (Universal Base — 1,617 Modules)

- **HyperOS 3 / HyperOS 4** (Global & CN — Android 15 / `6.6.89` & OS4 baseline)
- **AOSP 16 / 17** & **OSS 16 / 17**
- **LineageOS 24**
- **Halcyon**
- **Infinity X** (`6.6.165`)
- **RedPanda** (`6.18.68`)
- **Other custom ROMs & custom 6.6.x kernels** via `Rodin-Repacker-PBRP.apk`

---

## Key Features & Latest Fixes (`pbrp-rodin-build-23-1`)

- **A/B & Virtual A/B ROM Flashing Fixes** (fixes `Error applying update: 7 / kInstallDeviceOpenError`):
  - Added **`create_pl_dev`** to expose `/dev/block/mapper/preloader_raw_{a,b}` (and `by-name` / `pl_{a,b}` symlinks) from MediaTek UFS boot LUNs.
  - **`fs_mgr` recovery COW loop fallback:** Maps file-backed Virtual A/B COW images via loop device when `/data` is mounted directly on physical `userdata` (unencrypted / after Format Data), preventing `dm-linear -EBUSY`.
  - **Deferred disabled-image cleanup** in recovery (`DisableAllImages` / `RemoveDisabledImages`).
  - **Virtual A/B workspace preparation** before every A/B OTA (`/metadata/ota/snapshots`, `/metadata/gsi/ota`, `/data/gsi/ota`).
  - **ADB Sideload fixes:** File-backed package reader (`CreateFilePackage`) for `/sideload` FUSE (no huge `mmap`) + `OpenArchiveFd(..., false)` double-close fix.
  - **Non-destructive super unmap** (`Unmap_Super_Devices_For_Ota()`) so recovery `/vendor` is never shadowed, plus direct **`UE:`** error lines printed on screen if `update_engine_sideload` fails.
  - Updated `BOARD_SUPER_PARTITION_SIZE` to the real `rodin` size (`11811160064` bytes / 11264 MiB).
- **FBE & Weaver Decryption:** AIDL Weaver V2 client + native `se_omapi_recovery` (eSE1 bridge), non-blocking `ISystemSuspend` lookup, fixed `libvold` `installProvisioningKey`, `KeyStorage` optional dereference, and `Decrypt` null guards.
- **USB-OTG Support:** Configured `/usb_otg` on `/dev/block/sdd1` / `/dev/block/sdd`.
- **Custom 6.6 Kernel Touch Loader:** Automatically allows GKI module loading when the running kernel omits `-android15-8-` in `uname -r` if compatible modules are already loaded.
- **Stability & Compression:** Fixed `logd` crash (working `logcat`), `TW_NO_SCREEN_BLANK := true`, `zstd -19` compression, and `verify_payload` validation.

---

## Verify Checksums (Optional)

```bash
sha256sum -c RODIN-PBRP-SHA256SUMS.txt
```

## Troubleshooting & Logs

If you run into an issue, please include:
1. Your **ROM name, Android version, and kernel version** (`uname -r`).
2. Whether you flashed the **prebuilt `.img`** or a **repacked image from the app**.
3. Recovery logs (`recovery.log`, `dmesg.log`, and `logcat.txt` if available).

---

*Built for `rodin` by `nader295` / `catui0041-alt`. PitchBlack Recovery Project is maintained by the PBRP Team.*
