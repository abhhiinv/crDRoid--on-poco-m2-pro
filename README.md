# Complete Guide: Bootloader Unlock + CrDroid Android 16 on Poco M2 Pro (miatoll/gram)

**Device:** Poco M2 Pro (codename: gram / miatoll)
**Chipset:** Snapdragon 720G
**ROM:** crDroid v12.9 (Android 16)
**Tested on:** MIUI 14.0.5.0.SJPINXM

---

## Prerequisites

- Windows PC with USB cable (must be a data cable, not charge-only)
- Use a USB 2.0 port (black colored) — USB 3.0 (blue) causes detection issues on miatoll
- ADB and fastboot working (platform-tools)
- Mi account created and logged in on the phone

---

## Part 1 — Install Fastboot USB Driver

The standard Qualcomm driver installer does not bind itself to the fastboot interface automatically. Use the Google USB driver with the Have Disk method instead.

1. Download the Google USB driver zip: https://dl.google.com/android/repository/usb_driver_r13-windows.zip
2. Extract it — you will get a folder called usb_driver containing android_winusb.inf
3. Boot the phone into fastboot mode: hold Volume Down + Power until you see the Mi Bunny logo
4. Connect phone to PC via USB
5. Open Device Manager (right click Start > Device Manager)
6. Find the unknown device with a yellow warning icon (listed as "Android")
7. Right click it > Update Driver > Browse my computer for drivers
8. Click "Let me pick from a list of available drivers on my computer"
9. Click "Have Disk"
10. Browse to the extracted usb_driver folder and select android_winusb.inf
11. Click OK — a list of drivers will appear
12. Select "Android Bootloader Interface" and click Next
13. Windows will install the driver and show "Windows has successfully updated your drivers"
14. Open a command prompt in your platform-tools folder and run: fastboot devices
15. Your phone serial number should appear — driver is working

---

## Part 2 — Unlock Bootloader

### Step 1 — Enable Developer Options and OEM Unlock

1. Go to Settings > About Phone > tap MIUI Version 7 times until Developer Options is enabled
2. Go to Settings > Additional Settings > Developer Options
3. Enable USB Debugging
4. Enable OEM Unlocking

### Step 2 — Bind Mi Account to Device

This step requires a SIM card with mobile data active (not WiFi).

1. Insert a SIM card into the phone and turn on mobile data
2. Go to Settings > Additional Settings > Developer Options > Mi Unlock Status
3. Tap "Add account and device"
4. It should say "Added successfully" — the account is now bound
5. You can remove the SIM after this step

### Step 3 — Wait 168 Hours (7 Days)

Xiaomi enforces a mandatory 7-day waiting period after binding. During this time:
- Do not log out of Mi account on the phone
- Do not re-bind the device (this resets the timer)
- Do not turn off Find My Device
- Do not factory reset the phone

### Step 4 — Unlock via Mi Unlock Tool

After 168 hours:

1. Download Mi Unlock Tool from: https://en.miui.com/unlock/download_en.html
2. Boot phone into fastboot: hold Volume Down + Power
3. Connect to PC via USB
4. Open Mi Unlock Tool and sign in with the same Mi account used during binding
5. Click Unlock
6. The phone will wipe itself and reboot — this is normal
7. Mi Unlock Tool will show "Unlocked successfully"

---

## Part 3 — Flash CrDroid Android 16

### Downloads

| File | Link |
|------|------|
| CrDroid ROM zip | https://sourceforge.net/projects/crdroid/files/miatoll/12.x/crDroidAndroid-16.0-20260418-miatoll-v12.9.zip/download |
| MIUI 14.0.5 Fastboot ROM (backup) | https://xiaomirom.com/en/download/poco-m2-pro-gram-stable-V14.0.5.0.SJPINXM/ |
| Android Platform Tools | https://developer.android.com/tools/releases/platform-tools |

GApps are NOT required. CrDroid includes them. Install NikGapps later via recovery if needed: https://nikgapps.com/crdroid-official

### Step 1 — Reflash Stock Firmware (Important)

This step restores all firmware partitions cleanly before flashing the custom ROM. Skip at your own risk.

1. Download the MIUI 14.0.5 Fastboot ROM (3.8 GB) and extract it
2. Boot phone into fastboot:
   adb reboot bootloader
3. Confirm detection:
   fastboot devices
4. Navigate into the extracted firmware folder:
   cd "path\to\gram_in_global_images_V14.0.5.0.SJPINXM_20230619.0000.00_12.0_in"
5. Flash all partitions except data:
   .\flash_all_except_data_storage.bat
   Note: the dtbo partition may show a CRC error — this is harmless, ignore it.
6. Also flash the boot partition manually:
   fastboot flash boot images\boot.img

### Step 2 — Extract CrDroid ZIP

Extract crDroidAndroid-16.0-20260418-miatoll-v12.9.zip to a folder, e.g. D:\Download\crdroid\

You should see these files inside:
- boot.img
- recovery.img
- dtbo.img
- vbmeta.img
- system.new.dat.br (and other .dat.br files)

### Step 3 — Flash CrDroid Recovery

Do NOT use TWRP — the display driver does not initialize properly in TWRP on miatoll with MIUI 14 firmware. Use CrDroid's built-in recovery instead.

Boot into fastboot:
   adb reboot bootloader

Flash CrDroid's built-in recovery:
   fastboot flash recovery D:\Download\crdroid\recovery.img

Reboot into recovery:
   fastboot reboot recovery

### Step 4 — Factory Reset

On the phone screen you will see the recovery menu:
- Reboot system now
- Apply update
- Factory reset
- Advanced

Select Factory Reset and confirm. Wait for it to complete.

### Step 5 — Sideload CrDroid ROM

From the recovery main menu select Apply Update > Apply from ADB

On PC run:
   adb sideload D:\Download\platform-tools-latest-windows\crDroidAndroid-16.0-20260418-miatoll-v12.9.zip

Wait for transfer to complete (shows Total xfer: 0.98x when done).

### Step 6 — Reboot

From the recovery menu select Reboot system now.

First boot takes 3-5 minutes. Do not interrupt it.

### Step 7 — Setup

- During setup, select "Update recovery alongside OS" to keep recovery in sync with OTA updates
- Skip Google account login if you have no GApps installed
- Skip any backup restore prompts

---

## Notes

- Do NOT use fastboot boot recovery.img — flash it permanently with fastboot flash recovery
- The "system has been destroyed" screen is normal after erasing boot — it just means MIUI cannot verify system integrity. It is not a brick.
- Volume Down button on Poco M2 Pro can be unreliable — always use adb reboot bootloader instead of button combos to enter fastboot

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| fastboot devices shows nothing | Switch to USB 2.0 port, try different cable, reinstall Android Bootloader Interface driver via Have Disk method |
| Mi Unlock Tool shows "167 hours later" | The 7-day wait is still in progress, check again after the full 168 hours |
| Mi Unlock Tool shows "Token Verify Failed" | Account binding was not completed, redo Part 2 Step 2 with a SIM inserted |
| "system has been destroyed" screen | Normal — boot into fastboot via adb reboot bootloader |
| Recovery stuck on splash / blank screen | Use fastboot flash recovery not fastboot boot |
| adb sideload fails with "closed" | Make sure you selected Apply from ADB in recovery menu first |
| dtbo CRC error during firmware flash | Harmless, ignore and continue |
