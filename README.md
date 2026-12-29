# PitchBlack Recovery Project (PBRP) for `rodin`

Releases, flashing guide, and the **Rodin Repacker** app for **Xiaomi POCO X7 Pro / Redmi Turbo 4 (`rodin`, MT6899)**.

> Releases & documentation only — no device-tree source code here.

---

## Downloads

[**Releases → Latest**](https://github.com/nader295/PitchBlack-rodin/releases/latest)

| File | Use |
| :--- | :--- |
| `PBRP-rodin-Universal-AVB-DISABLED.img` | Direct flash (AVB disabled — most unlocked devices). |
| `PBRP-rodin-Universal-AVB-ENABLED.img` | Direct flash (only if AVB verification stays enabled). |
| `Rodin-Repacker-PBRP.apk` | Companion app to inject your ROM/kernel modules into the Universal base. |
| `RODIN-PBRP-SHA256SUMS.txt` | SHA-256 checksums. |

---

## Which Method?

| Situation | Use |
| :--- | :--- |
| ROM/kernel is in the supported list below | **Direct `.img` flash** |
| Different custom ROM or custom kernel (bootloop / no touch / decrypt issue) | **`Rodin-Repacker-PBRP.apk`** |

---

## Method 1: Direct `.img` Flash

```bash
fastboot flash vendor_boot PBRP-rodin-Universal-AVB-DISABLED.img
fastboot reboot recovery
```

> No slot suffix needed. Always keep a backup of your stock `vendor_boot.img`.

---

## Method 2: `Rodin-Repacker-PBRP.apk` (Visual Guide)

![Rodin Repacker 4-Step Visual Guide](docs/images/rodin-repacker-guide.png)

- **Step 1:** Choose **Pick `vendor_boot.img`** (*No Root*) or **Dump from Device** (*Root*) → verify green card → tap **Continue**.
- **Step 2:** The app automatically downloads the latest PBRP image with SHA-256 verification.
- **Step 3:** Leave **both toggles OFF** *(recommended)* → tap **Build Custom Image**.
  - Turn **`Force LZ4 ramdisk`** ON only if a custom kernel fails to boot `zstd` (auto-enabled if `CONFIG_RD_ZSTD` is missing).
  - Turn **`Keep ROM's DTB & cmdline`** ON only if your custom kernel refuses the Universal DTB.
- **Step 4:** Tap **Copy** and flash from Fastboot *(PC or Bugjaeger + OTG)*:
  ```bash
  fastboot flash vendor_boot PBRP-rodin-repacked.img
  fastboot reboot recovery
  ```

<details>
<summary><b>View individual screenshots</b></summary>

| 1. Pick Source | 1b. Verified | 2. Download | 3. Repack | 4. Done |
| :---: | :---: | :---: | :---: | :---: |
| ![Step 1](docs/images/step1-source.jpg) | ![Step 1b](docs/images/step1-verified.jpg) | ![Step 2](docs/images/step2-download.jpg) | ![Step 3](docs/images/step3-repack.jpg) | ![Step 4](docs/images/step4-done.jpg) |

</details>

---

## Supported ROMs & Kernels (Universal — 1,617 Modules)

| ROM / Source | Kernel |
| :--- | :--- |
| **HyperOS 3 / 4** (Global & CN — OS3/OS4 Unified) | `6.6.118-android15-8-gb0395fa07b32-4k` (GKI 6.6) |
| **AOSP 16** (Lunaris 3.14) | `6.6.118-android15-8-gb0395fa07b32-4k` |
| **AOSP 17** (PixelOS 17.0) | Android 17 GKI 6.6 |
| **rexprjkt OSS 16.2** | `6.6.89-android15-8-g03fb7c87b0b5-4k` |
| **rexprjkt OSS 17.0** | `6.6.143-android15-8-ge6c23f621ca6-4k` |
| **LineageOS 24.0** (Unofficial) | `6.6.143-android15-8-ge73c6b29af13-4k` |
| **Halcyon** (Android 17) | `6.6.143-kana-vane-hota-4k-g6fe9e94d9b0c` |
| **Infinity X** (Android 17) | `6.6.165-android15-8-g1a2f0b4d91f7-4k` |
| **RedPanda** (Linux **6.18**) | `6.18.68-RedPanda-g7c2409b19378-4k` |
| **Other custom ROMs / custom 6.6.x kernels** | Use **`Rodin-Repacker-PBRP.apk`** |

---

## Highlights (`pbrp-rodin-build-23-1`)

- **A/B & Virtual A/B ROM Flashing Fixes:** `create_pl_dev` (`preloader_raw_{a,b}`), `fs_mgr` COW loop fallback on unencrypted `/data`, deferred disabled-image cleanup, `/metadata/ota/snapshots` + `/data/gsi/ota` workspace prep, `/sideload` file-backed reader + double-close fix, non-destructive `Unmap_Super_Devices_For_Ota()` + `UE:` error lines, real `super` size (`11811160064`).
- **FBE & Weaver Decrypt:** AIDL Weaver V2 + `se_omapi_recovery`, non-blocking `ISystemSuspend`, fixed `libvold` / `KeyStorage` / `Decrypt`.
- **USB-OTG:** `/usb_otg` on `/dev/block/sdd1` / `/dev/block/sdd`.
- **Custom 6.6 Touch Loader:** Accepts GKI modules when custom kernels omit `-android15-8-` in `uname -r`.
- **Stability:** Fixed `logd`, `TW_NO_SCREEN_BLANK := true`, `zstd -19`.

---

## Verify Checksums & Logs

```bash
sha256sum -c RODIN-PBRP-SHA256SUMS.txt
```

When reporting issues, share your **ROM/kernel (`uname -r`)**, **method used** (`.img` vs app), and **recovery logs** (`recovery.log`, `dmesg.log`, `logcat.txt`).

---

*Maintained for `rodin` by **nadermagdy**.*
