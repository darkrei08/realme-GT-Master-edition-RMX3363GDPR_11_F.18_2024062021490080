# Engram memory export

Sanitized export of the two project observations relevant to this device. USB serial, Windows username and WSL host IP are replaced with placeholders.

## Observation 2616 - Diagnose RMX3363 state before AxionOS flashing

Type: discovery
Topic key: `realme/lunaa-axionos-flashing`
Project: `realme-gt-master-edition-rmx3363gdpr_11_f.18_2024062021490080`

What: Verified the user-provided AxionOS lunaa README and diagnosed the connected Realme state from user-supplied Windows output; later re-researched the exact AxionOS 2.9 lunaa flashing path and fastboot/ADB state. No device-changing command was executed.

Why: Determine whether the downloaded AxionOS 2.9 NOESIS package and GDPR firmware are ready for a safe install, and where the remaining blockers are.

Where: `theleafir1/AxionOS_lunaa` README, maintainer OTA metadata `axion/GMS/lunaa.json`, crDroid lunaa install guide, lunaa device tree `BoardConfigCommon.mk`, external recovery `recovery.zip`, Windows folder `C:\Users\<user>\Desktop\realme mT`; local repo contains only `.atl` metadata and `.engram/config.json`, not the Windows downloads.

Learned: Device is detected by ADB as model `RMX3363`, product `RMX3363EEA`, device `RE54ABL1`, Android 13, build `RMX3363_13.1.0.161(EX01)`, but `ro.boot.flash.locked=1`, so the bootloader is still locked; `ro.boot.verifiedbootstate=green`. The Developer Options OEM-unlock toggle is not proof of an unlocked bootloader. The provided `RMX3363GDPR_11_C.07_2022051721150000` archive is an old 2022 stock package and must not be flashed or used as a presumed base without verifying its exact payload and rollback compatibility. ADB lists two transports (USB serial `<usb-serial>` plus mDNS), so every ADB command must use `-s <usb-serial>`. `adb.exe getvar unlocked` returns `unknown command getvar` because `getvar` is a fastboot command, not ADB.

AxionOS 2.9 lunaa has no published fastboot package: maintainer flow is flash `recovery.zip` via `flash.sh`/`flash.bat`, wipe data, then `adb sideload axion-2.9-NOESIS-20261017-UNOFFICIAL-PICO-lunaa.zip`; sideload may appear stuck near 47%. For the lunaa device family the recovery resources live in `vendor_boot`; documented fastboot partitions are `boot`, `dtbo`, `vendor_boot` and `vbmeta`; `super` logical partitions are written by the sideloaded OTA. PICO means Google apps included, VANILLA without GApps. Maintainer documents `RMX3360/3361/3363` support but never the GDPR/EU SKU explicitly. Older lunaa Axion builds report UDFPS broken; no 2.9 issue list exists publicly.

Local deliverable: `docs/rmx3363-technical-sheet.md` records verified identity, USB state, unlock gates, artifact hashes, hardware/partition parameters and read-only information-gathering options. `recovery.zip` SHA256 matched `de24c4249c7fbe9a94589653d63c29a3056125a139cf56cc8b4e8a904b0b8109`; both scripts contain exactly four fastboot writes: boot, vendor_boot, dtbo, vbmeta. lunaa specs: Snapdragon 778G/SM7325, A/B slots, dynamic `super` (size conflicting: 10200547328 in current trees vs 7516192768 in an old TWRP tree), boot/vendor_boot 192 MiB, dtbo 24 MiB, vbmeta 64 KiB, no `init_boot` in published releases. Firmware base `13.1.0.161(EX01)` required by crDroid/unofficial LineageOS is already installed.

Official unlock research: no official Realme route exists for this EEA/GDPR SKU. Realme's only current program is the CN Deep Testing tool, restricted to devices purchased in mainland China through official channels with software still maintained, requiring HeyTap login, server approval, a 7-day code and quota. Realme EU/global KB has no bootloader-unlock guide; global staff posts say bootloader unlock is not supported. EU Regulation 2023/1670 does not require bootloader unlock. No service-center unlock policy is documented.

5 useful missing repos were starred: `Genymobile/scrcpy`, `libimobiledevice/libimobiledevice`, `doronz88/pymobiledevice3`, `yume-chan/ya-webadb`, `mobile-next/mobile-mcp`. Additional stars: `RikkaApps/Shizuku`, `timschneeb/ShizuStore`, `timschneeb/awesome-shizuku`, `DP-Hridayan/aShellYou`, `abanana84/abCheck`.

No SSH route from the sandbox to the Windows WSL host was available (`<wsl-host-ip>:2222` timeout, `127.0.0.1:2222` refused), so no further live device command was run.

Custom ROM instruction sources all require an unlocked bootloader: AxionOS, crDroid 11, unofficial LineageOS and Nameless. None documents installation without an unlock.

Not verified: whether the 2.9 zip bundles firmware, real bug list for 2.9, exact `super` size on this unit, and whether RMX3363GDPR/EU boots this port successfully.

## Observation 2621 - Enter fastboot from RMX3363 recovery

Type: discovery
Topic key: `realme/rmx3363-fastboot-entry`
Project: `realme-gt-master-edition-rmx3363gdpr_11_f.18_2024062021490080`

What: Confirmed the recovery menu with only `Format data`, `Reboot device` and `Power off` is a recovery environment, not Fastboot; entering Fastboot does not require an APK. Later Windows PnP evidence identified the correct key combination for this device.

Why: Diagnose the user's RMX3363 after it booted into a minimal recovery and explain the safest route to Fastboot.

Learned: An earlier generic realme Community guide said Volume Down + Power for Fastboot, but for RMX3363 that combination enters Recovery, and realme's own recovery doc documents Volume Down + Power as recovery. A GT Master Edition fastboot guide documents Volume Up + Power for Fastboot on this device; if it only boots normally, power off fully first (`adb shell reboot -p`), hold Volume Up, press Power, keep holding Volume Up after vibration/logo, and try connecting USB while holding Volume Up. Android documents `adb reboot bootloader`, but on this stock RMX3363 it appears to be redirected to Recovery: the command returned success while Windows PnP still showed `USB\VID_22D9&PID_2765` with `ADB Interface`, and `fastboot devices` stayed empty. Do not use `adb reboot fastboot`: that targets userspace fastbootd, not the bootloader interface. The user's latest PnP output showed only ADB mode; no `Android Bootloader Interface` and no Qualcomm 9008 device. `Format data` is destructive; `Reboot device` and `Power off` are not. A Deep Testing/In-Depth Test APK may be part of Realme unlock authorization but is not needed to enter Fastboot, and current support for this GDPR variant remains unverified. Do not use random unlock APKs or flash the Axion script until Fastboot enumerates a real serial.
