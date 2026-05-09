# Flashing CrDroid Android 16 on Poco M2 Pro (miatoll/gram)

**Device:** Poco M2 Pro (codename: gram / miatoll)  
**Chipset:** Snapdragon 720G  
**ROM:** crDroid v12.9 (Android 16)  
**Tested on:** MIUI 14.0.5.0.SJPINXM  

---

## Prerequisites

- Windows PC with USB cable (must be a data cable, not charge-only)
- Use a USB 2.0 port (black colored) — USB 3.0 (blue) causes detection issues on miatoll
- Bootloader already unlocked via Mi Unlock Tool
- ADB and fastboot working (`platform-tools`)

---

## Downloads

| File | Link |
|------|------|
| CrDroid ROM zip | https://sourceforge.net/projects/crdroid/files/miatoll/12.x/crDroidAndroid-16.0-20260418-miatoll-v12.9.zip/download |
| MIUI 14.0.5 Fastboot ROM (backup) | https://xiaomirom.com/en/download/poco-m2-pro-gram-stable-V14.0.5.0.SJPINXM/ |
| Android Platform Tools | https://developer.android.com/tools/releases/platform-tools |

> GApps are NOT required. CrDroid works fine without them. Install NikGapps later via recovery if needed: https://nikgapps.com/crdroid-official

---

## Step 1 — Reflash Stock Firmware (Important)

This step restores all firmware partitions cleanly before flashing the custom ROM. Skip at your own risk.

1. Download the MIUI 14.0.5 **Fastboot ROM** (3.8 GB) and extract it
2. Boot phone into fastboot:
   ```
   adb reboot bootloader
   ```
3. Confirm detection:
   ```
   fastboot devices
   ```
4. Navigate into the extracted firmware folder:
   ```
   cd "path\to\gram_in_global_images_V14.0.5.0.SJPINXM_20230619.0000.00_12.0_in"
   ```
5. Flash all partitions except data:
   ```
   .\flash_all_except_data_storage.bat
   ```
   > The `dtbo` partition may show a CRC error — this is harmless, ignore it.

6. After flashing, also flash the boot partition manually:
   ```
   fastboot flash boot images\boot.img
   ```

---

## Step 2 — Extract CrDroid ZIP

Extract `crDroidAndroid-16.0-20260418-miatoll-v12.9.zip` to a folder, e.g. `D:\Download\crdroid\`

You should see these files inside:
- `boot.img`
- `recovery.img`
- `dtbo.img`
- `vbmeta.img`
- `system.new.dat.br` (and other `.dat.br` files)

---

## Step 3 — Flash CrDroid Recovery

Boot into fastboot:
```
adb reboot bootloader
```

Flash CrDroid's built-in recovery:
```
fastboot flash recovery path\to\Download\crdroid\recovery.img
```

Reboot into recovery:
```
fastboot reboot recovery
```

---

## Step 4 — Factory Reset

On the phone screen you will see the recovery menu:
- Reboot system now
- Apply update
- Factory reset
- Advanced

Select **Factory Reset** and confirm. Wait for it to complete.

---

## Step 5 — Sideload CrDroid ROM

From the recovery main menu select **Apply Update** → **Apply from ADB**

On PC run:
```
adb sideload D:\Download\platform-tools-latest-windows\crDroidAndroid-16.0-20260418-miatoll-v12.9.zip
```

Wait for transfer to complete (shows `Total xfer: 0.98x` when done).

---

## Step 6 — Reboot

From the recovery menu select **Reboot system now**.

First boot takes 3–5 minutes. Do not interrupt it.

---

## Step 7 — Setup

- During setup, select **Update recovery alongside OS** to keep recovery in sync with OTA updates
- Skip Google account login if you have no GApps installed
- Skip any backup restore prompts

---

## Notes

- Do NOT use TWRP for this device/firmware combination — display driver does not initialize properly in TWRP on miatoll with MIUI 14 firmware
- Do NOT use `fastboot boot recovery.img` — flash it permanently with `fastboot flash recovery`
- The "system has been destroyed" screen is normal after erasing boot — it just means MIUI can't verify system integrity. It is not a brick.
- Volume Down button on Poco M2 Pro can be unreliable — always use `adb reboot bootloader` instead of button combos to enter fastboot

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `fastboot devices` shows nothing | Switch to USB 2.0 port, try different cable |
| "system has been destroyed" screen | Normal — boot into fastboot via `adb reboot bootloader` |
| Recovery stuck on splash / blank screen | Use `fastboot flash recovery` not `fastboot boot` |
| `adb sideload` fails with "closed" | Make sure you selected Apply from ADB in recovery menu first |
| dtbo CRC error during firmware flash | Harmless, ignore and continue |
