# RMX3363 Technical Sheet and Bootloader Unlock Assessment

This sheet records the verified identity, USB state, available artifacts, and the current bootloader-unlock decision for the Realme GT Master Edition unit connected to the Windows PC. The outcome is direct: **no official, supported unlock path exists for this EU/GDPR unit**, Fastboot has not been obtained, and the LineageOS wiki does not provide a solution for this variant.

Last verified: 2026-11-22. No unlock, wipe, or flash has been executed.

## Quick path

1. Confirm identity read-only from Windows with ADB, always targeting `-s <usb-serial>`.
2. Read the dialer code `*#6776#` on the phone and record what the screen shows.
3. Try Fastboot entry from a full power-off with the device-specific key sequence; verify with `fastboot devices` and Windows PnP.
4. Apply the unlock gates below. If the EU/GDPR gates fail, stop: there is no official token path.
5. Preserve this sheet and the local artifacts before any future decision.

## Verified device identity

| Field | Value |
|---|---|
| Model | `RMX3363` |
| Product | `RMX3363EEA` |
| Device | `RE54ABL1` |
| Build | `RMX3363_13.1.0.161(EX01)` |
| Android | 13 |
| Firmware label | `GDPR_11_F.18_2024062021490080` |
| Bootloader | Locked (`ro.boot.flash.locked=1`) |
| Verified Boot | `green` |
| Active slot | `_a` |
| ADB USB serial | `<usb-serial>` |
| `ro.oem_unlock_supported` | Empty / not exposed |

Read-only commands used:

```powershell
C:\adb\adb.exe -s <usb-serial> devices -l
C:\adb\adb.exe -s <usb-serial> get-state
C:\adb\adb.exe -s <usb-serial> shell getprop ro.product.model
C:\adb\adb.exe -s <usb-serial> shell getprop ro.build.display.id
C:\adb\adb.exe -s <usb-serial> shell getprop ro.boot.flash.locked
C:\adb\adb.exe -s <usb-serial> shell getprop ro.boot.verifiedbootstate
C:\adb\adb.exe -s <usb-serial> shell getprop ro.boot.slot_suffix
C:\adb\adb.exe -s <usb-serial> shell getprop ro.oem_unlock_supported
```

## Hardware and partition parameters

| Parameter | Value / evidence | Confidence |
|---|---|---|
| Codename | `lunaa`; device `RE54ABL1`; OTA assert allows `RMX3360,RMX3363,lunaa,RE54ABL1` | High |
| SoC | Qualcomm Snapdragon 778G 5G, SM7325, 6 nm, Adreno 642L (Realme official specs) | High |
| Kernel platform | `yupik` in vendor config; ROM device tree inherits OnePlus `sm8350-common` / `lahaina` values | High for `yupik`, Medium for tree values |
| Launch OS | realme UI 2.0 on Android 11 | High |
| Slotting | A/B (`AB_OTA_UPDATER := true`), active slot `_a` observed | High |
| Dynamic partitions | `super` with groups `odm product system system_ext vendor vendor_dlkm` | High |
| `super` size | `10200547328` bytes (9.5 GiB) in current ROM trees; an older TWRP-11 tree says `7516192768` | Unresolved |
| `boot` | 201326592 bytes (192 MiB) in published images | High |
| `vendor_boot` | 201326592 bytes; recovery resources are moved into `vendor_boot` | High |
| `dtbo` | 25165824 bytes (24 MiB) | High |
| `vbmeta` | 65536 bytes; ROM trees also define `vbmeta_system` and `vbmeta_vendor` | High |
| `init_boot` | No `init_boot.img` in published releases or `AB_OTA_PARTITIONS`; device launched with Android 11, so generic ramdisk stays in `boot` | High by AOSP rule |
| `metadata` | Present; used by virtual A/B | Medium |

AOSP rule used for `init_boot`: devices launching with Android 13 need a separate `init_boot`; devices upgrading from older Android versions do not.

Base firmware requirement: crDroid and unofficial LineageOS for `lunaa` pin blobs/firmware to `13.1.0.161(EX01)`, which is exactly the installed build. The firmware-base gate is therefore satisfied; the bootloader gate is not.

Read-only commands that would close the remaining partition unknowns:

```powershell
C:\adb\adb.exe -s <usb-serial> shell getprop ro.board.platform
C:\adb\adb.exe -s <usb-serial> shell getprop ro.boot.hardware
C:\adb\adb.exe -s <usb-serial> shell getprop ro.virtual_ab.enabled
C:\adb\adb.exe -s <usb-serial> shell cat /proc/partitions
C:\adb\adb.exe -s <usb-serial> shell ls -l /dev/block/by-name
```

## USB and Fastboot state

| Check | Observed result |
|---|---|
| ADB in Android | Works; serial `<usb-serial>` |
| `adb reboot bootloader` | Returned success, but no Fastboot device appeared |
| Windows PnP after that command | `USB\VID_22D9&PID_2765&MI_01` / `ADB Interface` |
| `Android Bootloader Interface` | Not present |
| Qualcomm `QDLoader 9008` | Not present |
| `fastboot devices` | Empty |
| `fastboot getvar ...` | `< waiting for any device >` |

Key-combination findings:

- `Volume Down + Power` enters the minimal recovery screen with `Format data`, `Reboot device`, `Power off`. This is recovery, not Fastboot.
- `Volume Up + Power` was reported not to work on this unit.
- A device-specific GT Master Edition guide documents `Volume Up + Power` for Fastboot, but it did not produce a Fastboot USB device here.
- Realme's official CN unlock guide documents `Volume Down + Power` from a powered-off state as the BootLoader entry method. This directly contradicts the observed behavior on this unit, where that combination enters the minimal recovery. The cause is not documented.
- Do not use `adb reboot fastboot`: that targets userspace `fastbootd`, not the bootloader interface.

## Bootloader unlock gates

| Gate | Requirement | This unit | Result |
|---|---|---|---|
| Region | Mainland China purchase | EU/GDPR | Fail |
| Channel | Official China channel | EU variant | Fail |
| Maintenance | Software still maintained | Last build 2024-07-15 | Fail |
| Server token | Realme Deep Testing key in `reserve1` | Not available for this EU SKU | Fail |

Technical points:

- AOSP requires `get_unlock_ability=1` before `fastboot flashing unlock`, but that flag is only a permission toggle, not the Realme key.
- On Realme/OPPO, the Deep Testing app obtains a server-issued key and writes it to `reserve1`/`oplusreserve1`; the bootloader checks that key.
- Replacing the APK, enabling OEM unlocking, or running `fastboot flashing unlock` alone does not create a valid token.
- Community reports say the Deep Testing verification servers for GT Master Edition/global devices are shut down. This is community evidence, not an official Realme announcement.
- Only written confirmation from Realme EU support for this model, build, and IMEI would change the conclusion.

## Official unlock status (verified 2026-11-22)

No official Realme method exists for this EEA/GDPR SKU.

- Realme's only current public program is the CN Deep Testing tool. Official posts require purchase in mainland China through official channels, software still under maintenance, HeyTap login, server approval, a 7-day code, and quota (GT series: 300 then 200/month).
- Sources: https://www.realmebbs.com/post-details/1866690828958040064 (2024-12-11) and https://www.realmebbs.com/post-details/1868926687249940480 (2024-12-17; APK updated 2025-06-05).
- Realme EU/global KB has no bootloader-unlock guide; global staff posts say bootloader unlock is not supported.
- EU Regulation 2023/1670 does not impose a bootloader-unlock obligation.
- No documented Realme service-center policy unlocks bootloaders.

The only way to change this conclusion is written confirmation from Realme EU support for this exact model, build, and IMEI.

## LineageOS finding

No official LineageOS device page exists for `lunaa` / RMX3363. The relevant wiki templates are:

- `recovery_install_fastboot_realme.md`: generic Realme template, marks bootloader as not unlockable.
- `recovery_install_fastboot_realme_china.md`: explicitly limited to **Chinese Realme devices purchased with Chinese Region Stock ROM pre-installed**.

The China template requires:

1. Shipped Chinese Realme UI version (downgrade before unlocking if needed).
2. HeyTap account.
3. Developer Options and OEM unlock enabled.
4. `DeepTesting-encrypt-realme-09051708.apk` installed via `adb -d install`.
5. Application approved by the server, then `Start Deep Testing`, which reboots to Fastboot.
6. `fastboot flashing unlock` with on-device confirmation; all data erased.

This procedure does **not** apply to `RMX3363GDPR`. Unofficial LineageOS builds for `lunaa` exist, for example from `pjgowtham/android_device_realme_lunaa`, but they are not an official LineageOS unlock method.

## Local and Windows artifacts

The repository itself is a scaffold: only `.atl/`, `.engram/config.json`, and a `.gga` symlink. The larger artifacts live on Windows under `C:\Users\<user>\Desktop\realme mT\`:

| Artifact | Notes |
|---|---|
| `recovery/boot.img`, `vendor_boot.img`, `dtbo.img`, `vbmeta.img` | Recovery/boot images; `flash.bat` flashes all four |
| `recovery/flash.bat`, `flash.sh` | Both contain exactly four lines: `fastboot flash boot boot.img`, `fastboot flash vendor_boot vendor_boot.img`, `fastboot flash dtbo dtbo.img`, `fastboot flash vbmeta vbmeta.img` |
| `axion-2.9-NOESIS-20261017-UNOFFICIAL-PICO-lunaa.zip` | Unofficial AxionOS 2.9 for `lunaa`, PICO = GApps included |
| `RMX3363GDPR_11_C.07_2022051721150000.7z` / `.ofp` | 2022 stock package; older than installed F.18 |
| `MsmDownloadTool-V2.0.71-rcsm.exe` | Service tool; not covered by the C.07 MD5 manifest |

Recorded hashes:

| File | SHA256 |
|---|---|
| `axion-2.9-NOESIS-20261017-UNOFFICIAL-PICO-lunaa.zip` | `ad12fc5ab40bc47d60fab2ffd879553e808ddca4960eb7d28f6e9d178bb2f5bf` |
| `recovery.zip` | `de24c4249c7fbe9a94589653d63c29a3056125a139cf56cc8b4e8a904b0b8109` |

`recovery.zip` was re-downloaded from the maintainer's SourceForge mirror on 2026-11-22. Its SHA256 matches the recorded value, and the extracted `boot.img` (201326592 B), `vendor_boot.img` (201326592 B), `dtbo.img` (25165824 B), and `vbmeta.img` (65536 B) match the published image sizes.

AxionOS 2.9 maintainer flow, only after a real unlock: flash recovery via `flash.bat`/`flash.sh`, wipe data, then `adb sideload axion-2.9-NOESIS-20261017-UNOFFICIAL-PICO-lunaa.zip`. The maintainer does not publish a fastboot-only package. Public lunaa documentation lists `boot`, `dtbo`, and `vendor_boot`; recovery resources live in `vendor_boot`. `init_boot` is not part of the published steps; `vbmeta` is flashed by the local script but is not listed in the public instructions.

## Information gathering with the dialer code

`*#6776#` in the Realme dialer opens a software/device-information page. Reported fields vary by model and UI version and can include Android version, Realme UI/OTA version, kernel version, baseband, build number/time, region, and patch details. It is normally read-only and does not unlock anything.

Record on the sheet whatever the screen shows before changing any setting. The code may be absent or show fewer fields on this build.

For deeper engineering menus, some Realme documentation identifies `*#899#`, but it may include service/calibration options. Do not change calibration, modem, or factory settings.

## Open-source apps for device information

ADB `getprop` already provides the decisive fields without installing anything. If additional read-only inventory is needed, prefer a known app from a reputable repository (for example F-Droid) and verify its source and signature. Avoid random “unlock”, “MTK”, “EDL”, or “engineer” APKs.

The term “Skizuku store” was not verified in this session. If a different store is meant, identify it explicitly before using it. Installing an APK changes device state and is not needed for the current decision.

## Risks and non-goals

- Unlocking and re-locking normally erase all data.
- Bootloader unlock on Android 13 removes `MEETS_DEVICE_INTEGRITY`; banking apps and Google Wallet may stop working.
- Widevine L1 may drop to L3; this is community evidence, not confirmed for this exact SKU.
- A C.07 (2022) downgrade is not a valid rollback for F.18 (2024) and can hit anti-rollback protection.
- EDL/9008 with MSM Download Tool requires the exact firmware, firehose, and likely service authorization; it is not an official user unlock path.

Out of scope: paid token services, exploits, EDL bypass, and any command that writes partitions while Fastboot is not enumerating the device.

## Checklist

- [x] Identity confirmed from ADB.
- [x] Bootloader lock state confirmed as `1`.
- [x] Verified Boot confirmed as `green`.
- [x] USB mode after `adb reboot bootloader` confirmed as ADB, not Fastboot.
- [x] Official LineageOS applicability checked: China-only, not applicable.
- [x] Official Realme unlock applicability checked: region, channel, maintenance, and server token all fail.
- [ ] `*#6776#` screen transcribed from the phone.
- [ ] Realme EU written confirmation requested, if the user wants to challenge the conclusion.
- [ ] Decision recorded: stop, service center, or knowingly accept an unsupported route.

## References

- Realme CN Deep Testing guide: https://www.realmebbs.com/post-details/1868926687249940480
- Realme CN Deep Testing FAQ: https://www.realmebbs.com/post-details/1866690828958040064
- AOSP bootloader locking/unlocking: https://source.android.com/docs/core/architecture/bootloader/locking_unlocking
- AOSP fastbootd: https://source.android.com/docs/core/architecture/bootloader/fastbootd
- LineageOS Realme generic template: https://github.com/LineageOS/lineage_wiki/blob/main/_includes/templates/recovery_install_fastboot_realme.md
- LineageOS Realme China template: https://github.com/LineageOS/lineage_wiki/blob/main/_includes/templates/recovery_install_fastboot_realme_china.md
- AxionOS lunaa maintainer: https://github.com/theleafir1/AxionOS_lunaa
- crDroid lunaa install guide: https://crdroid.net/lunaa/11/install
- Play Integrity verdicts: https://developer.android.com/google/play/integrity/verdicts
- Google Wallet unsupported modifications: https://support.google.com/wallet/answer/12200245
- Realme EU warranty terms: https://www.realme.com/eu/legal/warranty-terms

## Safe tooling and custom ROM instruction sources

Shizuku is not a store. It is an app that exposes ADB or root privileges to other apps through Binder. No official `Shizuku Store` exists; the community catalog is ShizuStore, which downloads APKs from upstream sources.

- Shizuku: https://github.com/RikkaApps/Shizuku
- ShizuStore: https://github.com/timschneeb/ShizuStore
- Curated Shizuku apps: https://github.com/timschneeb/awesome-shizuku
- Official setup guide: https://shizuku.rikka.app/guide/setup/
- On realme UI, disable Developer Options `Permission monitoring` or ADB permissions given to Shizuku may be restricted.

Read-only inspection is already possible with SDK Platform-Tools (`getprop`, `dumpsys`, `/proc`, `/sys`, `bugreport`). Useful optional apps: aShell You (https://github.com/DP-Hridayan/aShellYou) and abCheck (https://github.com/abanana84/abCheck). These are only as safe as the commands entered.

Newly starred device-control repos:

| Repo | Platform | Safe read-only use |
|---|---|---|
| https://github.com/Genymobile/scrcpy | Android | `scrcpy --no-control`, `scrcpy -s <usb-serial>`, `--list-apps`, `--list-cameras` |
| https://github.com/libimobiledevice/libimobiledevice | iOS | `idevice_id -l`, `ideviceinfo`, `idevicesyslog`, `idevicecrashreport`, `idevicediagnostics diagnostics All` |
| https://github.com/doronz88/pymobiledevice3 | iOS | `usbmux list`, `lockdown info`, `syslog live`, `processes ps`, `apps list`, `mounter list` |
| https://github.com/yume-chan/ya-webadb | Android | TypeScript ADB library: `adb.getProp()`, `adb.framebuffer()` |
| https://github.com/mobile-next/mobile-mcp | Android and iOS | `mobile_list_available_devices`, `mobile_take_screenshot`, `mobile_list_elements_on_screen`, `mobile_get_device_logs`, `mobile_list_crashes` |

Avoid destructive subcommands: `scrcpy` drag-and-drop APK install, `idevicebackup2 restore`, `ideviceenterrecovery`, `pymobiledevice3 restore`, `mobile_install_app`, `mobile_clear_app_data`, `mobile_press_button`, and any EDL/firehose/cross-flash tool.

Custom ROM instruction sources, all requiring an unlocked bootloader:

- AxionOS maintainer instructions: https://github.com/theleafir1/AxionOS_lunaa. Announcement for 2.9: https://t.me/RealmeGTMasterUpdates/617. The README says the script boots to recovery, but the actual `flash.bat`/`flash.sh` only flash boot, vendor_boot, dtbo and vbmeta; run `fastboot reboot recovery` manually if ever applicable.
- crDroid 11 official page: https://www.crdroid.net/lunaa/11/install. It explicitly requires an unlocked bootloader and firmware `13.1.0.161(EX01)`. The page also says this version is no longer supported.
- unofficial LineageOS builds: https://github.com/pjgowtham/android_device_realme_lunaa/releases. No current step-by-step install guide; no official LineageOS wiki page for `lunaa`.
- Nameless wiki: https://nameless-wiki.vercel.app/getting-started/flash-instructions/realme/lunaa. Requires unlocked bootloader; its linked recovery is old and may not match current ROM packaging.

None of these projects documents installation without an unlocked bootloader.

## Next step

Run the read-only partition commands above and transcribe the `*#6776#` screen. Then choose one explicit path: stop, ask Realme EU support for written confirmation, use an authorized service center, or accept that any remaining route is unofficial and not guaranteed.

A community EDL/9008 cross-flash method exists in public guides, but it writes firmware from other models and modified `ocdt`/`abl` images to obtain OEM unlock. It is not an official method, is unverified for this EEA/GDPR SKU, and can hard-brick the device. It is documented here only as a risk, not as a recommended action.
