# Xiaomi Mi 9 (cepheus) LineageOS 24.0

**English** | [한국어](#한국어-안내)

> [!IMPORTANT]
> **Official LineageOS builds for the Mi 9 are now available.** Since 12 December 2026, LineageOS publishes official LineageOS 24.0 builds for the Mi 9 (cepheus), maintained by armdebug. Please use the official builds:
>
> - Downloads: https://download.lineageos.org/devices/cepheus/builds
> - Install guide: https://wiki.lineageos.org/devices/cepheus/install/
>
> This unofficial build is not related to the official one. Moving from this build to the official one is a clean install that erases all data on the phone, as described in the official install guide. The Updates menu of this build does not offer official builds.

An **unofficial LineageOS 24.0 (Android 17)** build for the Xiaomi Mi 9 (cepheus). The build files are in this repository's **Releases**.

Installation, boot and the main features were checked on one Mi 9, installed from MIUI 12.5.1 Global. What was and was not checked is listed under "What was and was not checked" below. **Phone calls and mobile data work with the SIM in slot 1.** On SKT, VoLTE does not register (the carrier refuses it), so calls go over 3G.

Until 12 December 2026, LineageOS had no official builds for the Mi 9. The LineageOS GitHub does have Mi 9 device trees, and a lineage-24.0 (Android 17) branch appeared in December 2026. From 24.0-20261211 on, this build uses the following official trees as they are and adds only a few things on top (see "Additions on top of the official 24.0 trees" below).

- The Mi 9 device tree and the sm8150 common tree on the LineageOS GitHub (lineage-24.0)
- The kernel (lineage-24.0)
- The vendor files from TheMuppets (lineage-24.0)

Up to 24.0-20261206, the lineage-23.2 device trees were adapted to Android 17 by hand.

## Google apps are not included

This build has no Google apps, the Play Store included. This is the same as official LineageOS. If you need Google apps, install an Android 17 GApps package separately right after installing the ROM, **before the first boot**. See "Installing Google apps (optional)" below.

## Before you install

- **The bootloader must be unlocked.** This repository does not cover unlocking.
- **A first install erases all data on the phone, internal storage included.** Move your photos and other files off the phone first.
- **MIUI 12.5 (Android 11) firmware is required.**
  - The vendor files of this build come from `V12.5.1.0.RFAMIXM` (Global, Android 11).
  - The ROM zip contains no firmware such as the modem or the bootloader. If you are on an older MIUI, update to MIUI 12.5 (Android 11) first.
- You need recent Android SDK Platform-Tools (`adb`, `fastboot`) on the PC.
- **On Windows you may need a separate fastboot driver.** In fastboot mode the Mi 9 shows up as USB ID `18D1:D00D`, which is not in the Google USB driver's list. In Device Manager, select the device, then Update driver → Browse my computer for drivers → Let me pick → Have Disk, point it at `android_winusb.inf` from the Google USB driver and choose **Android Bootloader Interface**. When `fastboot devices` lists the phone, it works.
- This is an unofficial build signed with AOSP test-keys. You use it at your own risk.

## First install

Download these files from Releases:

- `dtbo.img`, `vbmeta.img`, `recovery.img`: flashed once with fastboot
- `lineage-24.0-<date>-UNOFFICIAL-cepheus.zip`: the ROM

First check that the files match the SHA-256 values in the release notes.

Steps:

1. Power off the phone, hold **Volume down + Power** to enter fastboot mode, and connect the phone to the PC by USB.
2. Run these on the PC, in order:
   ```
   fastboot flash dtbo dtbo.img
   fastboot flash vbmeta vbmeta.img
   fastboot flash recovery recovery.img
   ```
3. Boot to recovery right away. Run this on the PC:
   ```
   fastboot oem reboot-recovery
   ```
   - This device's bootloader answers OKAY to `fastboot reboot recovery` but does not actually reboot.
   - To use the buttons instead, hold Power to switch the phone off, then hold **Volume up + Power** until the logo shows.
   - Booting MIUI first can bring back the stock recovery.
4. In recovery, run **Factory reset → Format data/factory reset**.
5. Go back to the main screen, choose **Apply update → Apply from ADB**, and run this on the PC:
   ```
   adb sideload lineage-24.0-<date>-UNOFFICIAL-cepheus.zip
   ```
6. If you want Google apps, do "Installing Google apps (optional)" below at this point.
7. Tap **Reboot system now**. The first boot takes a few minutes.

## Installing Google apps (optional)

After you sideload the ROM and before you reboot, install them as follows.

1. In recovery, tap **Advanced → Reboot to recovery** to open recovery again.
2. Choose **Apply update → Apply from ADB**.
3. Sideload the MindTheGapps arm64 package for Android 17 from the PC. Get the package from https://github.com/MindTheGapps/17.0.0-arm64/releases.
   ```
   adb sideload MindTheGapps-17.0.0-arm64-<date>.zip
   ```
   If a "Signature verification failed" window appears, tap **Yes** to continue. It appears because the package is signed with a different key than this ROM.
4. Tap **Reboot system now**.

GApps must go in before the first boot. If you booted once without GApps, you have to start again from Format data. This was tested with MindTheGapps `17.0.0-arm64-20261127_104311`, installed in this order. Google apps stay when you install a new build with the "Updating" methods below.

## Updating

Either way, your data and Google apps (MindTheGapps) stay. Unless the new release notes say otherwise, nothing needs to be flashed with fastboot again.

### From the Updates menu in Settings (OTA)

From 24.0-20261206 on you can update right on the phone. The phone's Updates menu (LineageOS Updater) reads [`ota/cepheus.json`](ota/cepheus.json) in this repository to find new builds.

1. Refresh in **Settings → System → Updates**.
2. When the new build shows up, tap **Download**. It is about 1.4 GB.
3. When the download finishes, tap **Install**, then **OK** in the **Apply update** window. The phone reboots to recovery, installs the update and boots again.

Updating from 24.0-20261206 to 24.0-20261211 this way kept the data and Google apps (MindTheGapps).

- **On 24.0-20261204 and older, the Updates menu does not find this repository's builds.** These builds look at the official LineageOS servers. Install 24.0-20261206 or later by hand once, as described below.
- You do not need to turn on **Update recovery** in the update settings. What it does when it is on was not tested.
- From 24.0-20261212 on, the **Recent changes** button on the update screen opens this repository's Releases. On older builds it opens the official LineageOS site.

### Directly from recovery (adb sideload)

1. Reboot the phone to recovery. If USB debugging is on in Developer options, you can also run `adb reboot sideload` on the PC. Recovery then opens ready for sideload.
2. If you entered recovery with the buttons or the menu, choose **Apply update → Apply from ADB**.
3. Run `adb sideload lineage-24.0-<date>-UNOFFICIAL-cepheus.zip` on the PC.
4. Tap **Reboot system now**.

Updating from 24.0-20261203 to 24.0-20261204, from 24.0-20261204 to 24.0-20261206, and from 24.0-20261211 to 24.0-20261212 this way kept the data and Google apps (MindTheGapps).

## Color temperature (LiveDisplay)

From 24.0-20261212 on, **Settings → Display → LiveDisplay** has color temperature settings instead of Night Light.

- **Display mode**: **Automatic** (day temperature during the day, night temperature after sunset, changing gradually around sunset and sunrise), **Off**, **Day** or **Night**
- **Color temperature**: set the day and the night value, from 1000 K to 10000 K. The defaults are 6500 K for the day and 4800 K for the night. 6500 K leaves the colors unchanged, and lower values make the screen warmer.
- **Color calibration** (red, green and blue) and **Reading mode** are on the same screen.

Night Light is not available. LineageOS hides the LiveDisplay color temperature settings while Night Light exists, so this build turns Night Light off.

## Other attached files

- `boot.img`: the kernel and ramdisk of this build. The ROM zip installs the same thing, so you do not need to flash it separately.
- `super_empty.img`: the empty layout of the dynamic partitions. A normal install does not need it. The ROM zip uses the same layout when it installs.

## What was and was not checked

Checked (on the PC):

- The full build passed. This includes the SELinux policy checks (neverallow) and the symbol checks of the vendor libraries.
- A separate check confirmed once more that every function the system-side vendor libraries use exists in the Android 17 libraries.
- The ROM zip checks that the device is cepheus before it installs. It contains no Google apps.

Checked (on the phone, 2026-12-04 to 12-12, one Mi 9):

- 24.0-20261203 was installed from MIUI 12.5.1 Global (`V12.5.1.0.RFAMIXM`) following "First install" above. Flashing the three files with fastboot, the ROM sideload and the MindTheGapps sideload all succeeded.
- The first boot reaches the setup screen.
- Checked by hand on the phone: camera, sound, vibration.
- Checked from the PC by reading logs and state: Wi-Fi connection, Bluetooth on, in-display fingerprint enrollment and unlock, NFC on, 4 camera sensors detected (11 camera IDs), about 40 sensors, GPU (Adreno 640) working, Google apps installed. There were no app or system crashes while the phone was on for more than 2 hours.
- Recovery sideload update from 24.0-20261203 to 24.0-20261204: the data and Google apps stayed, and the SELinux denials of the wireless charging chip (`idt`) were gone.
- Recovery sideload update from 24.0-20261204 to 24.0-20261206: the data and Google apps stayed, and the address of the list the Updates menu reads (`lineage.updater.uri`) was set.
- Updates menu (OTA) update from 24.0-20261206 to 24.0-20261211: the phone's Updates menu found the new build, downloaded and installed it, and booted again. The data and Google apps stayed, and the new kernel (`b7d3da8d`) and security patch 2026-12-01 were applied. After the update, the PC confirmed that Wi-Fi, Bluetooth and NFC were on and that the cameras, sensors, fingerprint service and GPU were detected. There were no crashes and no kernel CFI errors.
- Recovery sideload update from 24.0-20261211 to 24.0-20261212, started from the PC: the data and Google apps stayed. Tested from the PC while nobody was at the phone: the LiveDisplay color temperature changed the screen's color correction (Night Light is gone), the Recent changes button points at Releases, Wi-Fi (scan, connection, internet), mobile data with the SIM in slot 1 (LTE, passed Android's internet check), Bluetooth off and on, NFC, vibration, screenshot and screen recording. There were no crashes and no kernel CFI errors. After the phone was unlocked, the back camera with the lens buttons (.7, 1×, 2), the front camera and the video mode preview opened without errors.
- Phone call on 24.0-20261212 with the SIM in slot 1: a test call made on the phone worked.

Not checked:

- GPS location and wireless charging were not checked.
- **VoLTE does not register on SKT, so calls go over 3G.** Checked with a modem log on 24.0-20261212: the phone opens the IMS data connection, reads its identities from the SIM (ISIM) and sends the VoLTE registration, but SKT's IMS server refuses it at once with `403 Forbidden` (`CX-DIAMETER RESULT ERROR`, cause 3201). That error comes from the carrier's subscriber database, so it points to the line's VoLTE setup at SKT rather than to the ROM. The same SIM had VoLTE on MIUI before, so why SKT refuses it now is not known yet. After a refusal the modem does not try again until the phone restarts. On SKT, you can ask the carrier about this error. Reports from other carriers are welcome.
- Calls and mobile data work with the SIM in **slot 1** (24.0-20261212). With an SKT SIM in **slot 2**, the SIM was read normally, but the network refused registration because it did not accept the IMEI (`ILLEGAL_ME`). Slot 2 uses the second IMEI, and there are reports that Korean carriers handle the second IMEI of dual-SIM phones separately. In Korea, put the SIM in slot 1.
- Wireless display (Miracast): from 24.0-20261211 on, the vendor files of the official trees are used. It was not tested on the phone.

## Additions on top of the official 24.0 trees

From 24.0-20261211 on, this build uses the official lineage-24.0 trees and adds only the following:

- An SELinux label for the power supply of the wireless charging chip (`idt`) (since 24.0-20261204). It lets the battery health service read this device.
- The GSI AVB key lines removed from the fstab.
- `lineage.updater.uri` set so that the Updates menu reads this repository's update list (`ota/cepheus.json`) (since 24.0-20261206).
- Night Light turned off so that the LiveDisplay color temperature settings show (since 24.0-20261212).
- The **Recent changes** button of the Updates menu points at this repository's Releases (since 24.0-20261212).
- An optional switch (`WITH_GMS`) to build GApps in. It is off for release builds.
- One change for the build host (passing a memory setting to a build tool). It does not affect how the ROM works.

Up to 24.0-20261206, the lineage-23.2 device trees were adapted to Android 17 by hand: the old libion implementation, configstore, fastbootd defaults, the libperfmgr namespace, SELinux rules for XiaomiParts, linking the Miracast vendor libraries and so on. Most of these changes are now in the official 24.0 trees, so they were dropped from 24.0-20261211 on.

## Source

Each release's `sources-*.zip` contains the source.

- `patches/`: per repository, the patches on top of the base commit (`git format-patch`)
  - `patches/README.txt` lists the number of patches and the base commit of each repository.
  - The patches of the vendor file repositories leave out the binary contents. The changed binaries can be made again with the fixups (blob fixups) in the device tree's `extract-files.py`.
  - The SHA-1 of the resulting files is pinned in `proprietary-files.txt`.
- `pinned-manifest.xml`: a manifest that pins the base commit of every repository
- `local-manifest-cepheus.xml`: the local manifest (device trees, kernel, vendor files)

How to build:

1. Get the LineageOS 24.0 source (`repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs`).
2. Put the local manifest in `.repo/local_manifests/` and run `repo sync`. For the same commits, use `pinned-manifest.xml`.
3. Apply the patches in each repository with `git am`.
4. Build with `source build/envsetup.sh`, `lunch lineage_cepheus-cp2a-userdebug` and `m bacon`, in this order.

### Kernel (GPL-2.0)

- Source: the official LineageOS kernel https://github.com/LineageOS/android_kernel_xiaomi_sm8150 (lineage-24.0), used unmodified
- Version: `4.14.357-openela-perf-gb7d3da8de605` (releases 24.0-20261211 and 24.0-20261212, commit `b7d3da8d`, CFI on)
  - Releases 24.0-20261203 to 24.0-20261206 use `4.14.357-openela-perf-gfa00de56d504` (commit `fa00de56`).
- Config: `TARGET_KERNEL_CONFIG` of the sm8150 common tree plus `vendor/xiaomi/cepheus.config`
- Full source: `kernel-xiaomi-sm8150-<commit>-<tag>.tar.xz` in each release

To check which commit a tar.xz holds, run:

```
xz -dc kernel-xiaomi-sm8150-<commit>-<tag>.tar.xz | git get-tar-commit-id
```

---

# 한국어 안내

[English](#xiaomi-mi-9-cepheus-lineageos-240) | **한국어**

> [!IMPORTANT]
> **이제 LineageOS 공식 Mi 9 빌드가 나옵니다.** 2026년 12월 12일부터 LineageOS가 Mi 9(cepheus)용 공식 LineageOS 24.0 빌드를 내고 있습니다(관리자 armdebug). 공식 빌드를 쓰시길 권합니다.
>
> - 다운로드: https://download.lineageos.org/devices/cepheus/builds
> - 설치 방법: https://wiki.lineageos.org/devices/cepheus/install/
>
> 이 비공식 빌드는 공식 빌드와 관계가 없습니다. 이 빌드에서 공식 빌드로 바꾸려면 공식 설치 방법대로 새로 설치해야 하고, 이때 폰의 데이터가 모두 지워집니다. 이 빌드의 업데이트 메뉴로는 공식 빌드를 받을 수 없습니다.

샤오미 Mi 9(cepheus)용 **비공식 LineageOS 24.0(Android 17)** 빌드입니다. 빌드 파일은 이 저장소의 **Releases**에 있습니다.

Mi 9 한 대(MIUI 12.5.1 글로벌에서 설치)에서 설치, 부팅, 주요 기능을 확인했습니다. 확인한 것과 확인하지 못한 것은 아래 "확인한 것과 확인하지 못한 것"에 적었습니다. **SIM을 1번 자리에 넣으면 전화와 모바일 데이터가 됩니다.** SKT에서는 VoLTE 등록이 거절되어 전화는 3G로 걸립니다.

2026년 12월 12일 전까지는 LineageOS에 Mi 9 공식 빌드가 없었습니다. LineageOS GitHub에는 Mi 9 기기 트리가 있고, 2026년 12월에 lineage-24.0(Android 17) 브랜치가 생겼습니다. 24.0-20261211부터 이 빌드는 다음 공식 트리를 그대로 쓰고, 그 위에 몇 가지만 더합니다(아래 "공식 24.0 트리 위에 더한 것").

- LineageOS GitHub의 Mi 9 기기 트리와 sm8150 공통 트리(lineage-24.0)
- 커널(lineage-24.0)
- TheMuppets의 제조사 파일(lineage-24.0)

24.0-20261206까지는 lineage-23.2 기기 트리를 Android 17에 맞게 직접 고쳐 썼습니다.

## Google 앱은 들어 있지 않습니다

이 빌드에는 Play 스토어를 비롯한 Google 앱이 없습니다. 공식 LineageOS와 같은 방식입니다. Google 앱이 필요하면 ROM을 설치한 직후, **첫 부팅 전에** Android 17용 GApps 패키지를 따로 설치하세요. 방법은 아래 "Google 앱 설치(선택)"에 있습니다.

## 설치 전에 알아 둘 것

- **부트로더 잠금이 풀려 있어야 합니다.** 잠금 해제 방법은 이 저장소에서 다루지 않습니다.
- **처음 설치하면 내부 저장공간을 포함해 폰의 데이터가 모두 지워집니다.** 사진 등은 먼저 옮겨 두세요.
- **MIUI 12.5(Android 11) 펌웨어가 필요합니다.**
  - 이 빌드의 제조사 파일은 `V12.5.1.0.RFAMIXM`(글로벌, Android 11)에서 가져왔습니다.
  - ROM zip에는 모뎀이나 부트로더 같은 펌웨어가 들어 있지 않습니다. 더 오래된 MIUI를 쓰고 있다면 먼저 MIUI 12.5(Android 11)로 올리세요.
- PC에 최신 Android SDK Platform-Tools(`adb`, `fastboot`)가 있어야 합니다.
- **Windows에서는 fastboot 드라이버가 따로 필요할 수 있습니다.** fastboot 모드의 Mi 9은 USB ID `18D1:D00D`로 보이는데, Google USB 드라이버의 목록에는 이 ID가 없습니다. 장치 관리자에서 해당 장치를 고른 뒤 드라이버 업데이트 → 컴퓨터에서 찾아보기 → 직접 선택 → 디스크 있음에서 Google USB 드라이버의 `android_winusb.inf`를 지정하고, **Android Bootloader Interface**를 고르세요. `fastboot devices`에 폰이 보이면 됩니다.
- 비공식 빌드이며 AOSP test-keys로 서명되어 있습니다. 사용에 따른 책임은 사용자에게 있습니다.

## 처음 설치

Releases에서 다음 파일을 받습니다.

- `dtbo.img`, `vbmeta.img`, `recovery.img`: 처음 한 번 fastboot로 넣는 파일
- `lineage-24.0-<날짜>-UNOFFICIAL-cepheus.zip`: ROM

받은 파일은 릴리스 설명의 SHA-256 값과 맞는지 먼저 확인하세요.

순서:

1. 폰을 끄고 **볼륨 아래 + 전원**을 눌러 fastboot 모드로 들어간 뒤 PC에 USB로 연결합니다.
2. PC에서 다음을 차례로 실행합니다.
   ```
   fastboot flash dtbo dtbo.img
   fastboot flash vbmeta vbmeta.img
   fastboot flash recovery recovery.img
   ```
3. 곧바로 리커버리로 들어갑니다. PC에서 다음을 실행합니다.
   ```
   fastboot oem reboot-recovery
   ```
   - 이 기기의 부트로더는 `fastboot reboot recovery`에 OKAY를 돌려주지만 실제로는 재부팅하지 않습니다.
   - 버튼으로 들어가려면 전원 버튼을 길게 눌러 폰을 끈 뒤, **볼륨 위 + 전원**을 로고가 나올 때까지 누릅니다.
   - MIUI로 먼저 부팅하면 리커버리가 순정으로 돌아갈 수 있습니다.
4. 리커버리에서 **Factory reset → Format data/factory reset**을 실행합니다.
5. 처음 화면으로 돌아가 **Apply update → Apply from ADB**를 고른 뒤, PC에서 다음을 실행합니다.
   ```
   adb sideload lineage-24.0-<날짜>-UNOFFICIAL-cepheus.zip
   ```
6. Google 앱을 쓰려면 이때 아래 "Google 앱 설치(선택)"를 먼저 합니다.
7. **Reboot system now**를 누릅니다. 첫 부팅은 몇 분 걸립니다.

## Google 앱 설치(선택)

ROM을 sideload한 뒤, 재부팅하기 전에 다음 순서로 설치합니다.

1. 리커버리에서 **Advanced → Reboot to recovery**를 눌러 리커버리를 다시 엽니다.
2. **Apply update → Apply from ADB**를 고릅니다.
3. MindTheGapps의 Android 17용 arm64 패키지를 PC에서 sideload합니다. 패키지는 https://github.com/MindTheGapps/17.0.0-arm64/releases 에서 받습니다.
   ```
   adb sideload MindTheGapps-17.0.0-arm64-<날짜>.zip
   ```
   "Signature verification failed" 창이 뜨면 **Yes**를 눌러 계속합니다. 이 ROM과 서명 키가 달라서 뜨는 창입니다.
4. **Reboot system now**를 누릅니다.

GApps는 반드시 첫 부팅 전에 넣어야 합니다. GApps 없이 한 번 부팅했다면 Format data부터 다시 해야 합니다. MindTheGapps `17.0.0-arm64-20261127_104311`을 이 순서로 함께 설치해 확인했습니다. 아래 "업데이트" 방법으로 새 빌드를 올려도 Google 앱은 그대로 남습니다.

## 업데이트

어느 방법이든 데이터와 Google 앱(MindTheGapps)은 그대로 남습니다. 새 릴리스 설명에 따로 적혀 있지 않으면 fastboot로 다시 넣을 파일은 없습니다.

### 설정의 업데이트 메뉴로(OTA)

24.0-20261206부터는 폰에서 바로 업데이트할 수 있습니다. 폰의 업데이트 메뉴(LineageOS Updater)가 이 저장소의 [`ota/cepheus.json`](ota/cepheus.json)을 읽어 새 빌드를 찾습니다.

1. **설정 → 시스템 → 업데이트**에서 새로고침합니다.
2. 새 빌드가 보이면 **다운로드**를 누릅니다. 약 1.4 GB입니다.
3. 다운로드가 끝나면 **설치**를 누르고, **업데이트 적용** 창에서 **확인**을 누릅니다. 폰이 리커버리로 재부팅해 설치한 뒤 다시 부팅합니다.

24.0-20261206에서 24.0-20261211로 이 방법으로 올려, 데이터와 Google 앱(MindTheGapps)이 그대로 남는 것을 확인했습니다.

- **24.0-20261204 이하에서는 업데이트 메뉴가 이 저장소의 빌드를 찾지 못합니다.** 이 빌드들은 LineageOS 공식 서버를 봅니다. 24.0-20261206 이상은 처음 한 번 아래 방법으로 직접 설치하세요.
- 업데이트 설정의 **복구 모드 업데이트(Update recovery)**는 켜지 않아도 됩니다. 켰을 때의 동작은 확인하지 않았습니다.
- 24.0-20261212부터 업데이트 화면의 **Recent changes**(변경 내역) 버튼이 이 저장소의 Releases를 엽니다. 그 전 빌드에서는 LineageOS 공식 사이트를 엽니다.

### 리커버리에서 직접(adb sideload)

1. 폰을 리커버리로 재부팅합니다. 개발자 옵션에서 USB 디버깅을 켰다면 PC에서 `adb reboot sideload`를 실행해도 됩니다. 이때는 리커버리가 바로 sideload 대기 상태로 열립니다.
2. 버튼이나 메뉴로 들어갔다면 **Apply update → Apply from ADB**를 고릅니다.
3. PC에서 `adb sideload lineage-24.0-<날짜>-UNOFFICIAL-cepheus.zip`을 실행합니다.
4. **Reboot system now**를 누릅니다.

24.0-20261203에서 24.0-20261204로, 24.0-20261204에서 24.0-20261206으로, 24.0-20261211에서 24.0-20261212로 이 방법으로 올려, 데이터와 Google 앱(MindTheGapps)이 그대로 남는 것을 확인했습니다.

## 색 온도(LiveDisplay)

24.0-20261212부터 **설정 → 디스플레이 → LiveDisplay**에 야간 조명 대신 색 온도 설정이 있습니다.

- **화면 모드**: **자동**(낮에는 주간 색 온도, 해가 진 뒤에는 야간 색 온도, 해 질 녘과 해 뜰 녘에는 천천히 바뀜), **끔**, **주간**, **야간**
- **색 온도**: 주간과 야간 값을 1000K에서 10000K 사이로 정합니다. 기본값은 주간 6500K, 야간 4800K입니다. 6500K는 색을 바꾸지 않고, 값을 낮출수록 화면이 따뜻해집니다.
- 같은 화면에 **색상 보정**(빨강·초록·파랑)과 **독서 모드**도 있습니다.

야간 조명은 쓸 수 없습니다. LineageOS는 야간 조명이 있으면 LiveDisplay 색 온도 설정을 숨기므로, 이 빌드는 야간 조명을 껐습니다.

## 그 밖의 첨부 파일

- `boot.img`: 이 빌드의 커널과 램디스크입니다. ROM zip이 같은 것을 설치하므로 따로 넣을 필요는 없습니다.
- `super_empty.img`: 동적 파티션의 빈 배치 정보입니다. 보통 설치에는 필요 없습니다. ROM zip이 설치할 때 같은 배치를 씁니다.

## 확인한 것과 확인하지 못한 것

확인한 것(PC에서):

- 빌드가 끝까지 통과했습니다. 여기에는 SELinux 정책 검사(neverallow)와 제조사 라이브러리의 심볼 검사가 들어 있습니다.
- 시스템 쪽 제조사 라이브러리가 쓰는 함수가 Android 17 라이브러리에 모두 있는지 따로 한 번 더 검사했습니다.
- ROM zip은 기기가 cepheus인지 확인한 뒤 설치합니다. Google 앱이 들어 있지 않습니다.

확인한 것(폰에서, 2026-12-04~12, Mi 9 한 대):

- MIUI 12.5.1 글로벌(`V12.5.1.0.RFAMIXM`)에서 위 "처음 설치" 순서대로 24.0-20261203을 설치했습니다. fastboot로 넣은 세 파일, ROM sideload, MindTheGapps sideload가 모두 성공했습니다.
- 첫 부팅이 설정 화면까지 됩니다.
- 폰에서 직접 써 보고 확인한 것: 카메라, 소리, 진동.
- PC에서 로그와 상태를 읽어 확인한 것: Wi-Fi 연결, 블루투스 켜짐, 화면 지문 등록과 잠금 해제, NFC 켜짐, 카메라 센서 4개 인식(카메라 ID 11개), 센서 40여 개, GPU(Adreno 640) 동작, Google 앱 설치. 2시간 넘게 켜 둔 동안 앱·시스템 크래시는 없었습니다.
- 24.0-20261203에서 24.0-20261204로 리커버리 sideload 업데이트: 데이터와 Google 앱이 그대로 남고, 무선 충전 칩(`idt`)의 SELinux 거부 기록이 사라진 것을 확인했습니다.
- 24.0-20261204에서 24.0-20261206으로 리커버리 sideload 업데이트: 데이터와 Google 앱이 그대로 남고, 업데이트 메뉴가 읽을 목록 주소(`lineage.updater.uri`)가 들어간 것을 확인했습니다.
- 24.0-20261206에서 24.0-20261211로 업데이트 메뉴(OTA) 업데이트: 폰의 업데이트 메뉴가 새 빌드를 찾아 내려받고 설치한 뒤 다시 부팅했습니다. 데이터와 Google 앱이 그대로 남고, 새 커널(`b7d3da8d`)과 보안 패치 2026-12-01이 적용된 것을 확인했습니다. 업데이트 뒤 Wi-Fi, 블루투스, NFC가 켜져 있고 카메라, 센서, 지문 서비스, GPU가 인식되는 것을 PC에서 확인했습니다. 크래시와 커널 CFI 오류는 없었습니다.
- 24.0-20261211에서 24.0-20261212로 PC에서 시작한 리커버리 sideload 업데이트: 데이터와 Google 앱이 그대로 남았습니다. 폰 앞에 아무도 없는 상태에서 PC로 시험한 것: LiveDisplay 색 온도에 따라 화면 색 보정이 바뀜(야간 조명은 사라짐), 변경 내역 버튼이 Releases를 가리킴, Wi-Fi(검색, 연결, 인터넷), SIM 1번 자리의 모바일 데이터(LTE, Android의 인터넷 확인 통과), 블루투스 끄고 켜기, NFC, 진동, 화면 캡처와 화면 녹화. 크래시와 커널 CFI 오류는 없었습니다. 폰 잠금을 푼 뒤 후면 카메라와 렌즈 버튼(.7, 1×, 2), 전면 카메라, 동영상 모드 미리보기가 오류 없이 열렸습니다.
- 24.0-20261212에서 SIM을 1번 자리에 넣고 폰에서 직접 건 시험 전화가 됐습니다.

확인하지 못한 것:

- GPS 위치와 무선 충전은 확인하지 못했습니다.
- **SKT에서는 VoLTE 등록이 되지 않아 전화가 3G로 걸립니다.** 24.0-20261212에서 모뎀 로그로 확인했습니다. 폰은 IMS 데이터 연결을 열고 SIM(ISIM)에서 신원 정보를 읽어 VoLTE 등록을 보내지만, SKT IMS 서버가 곧바로 `403 Forbidden`(`CX-DIAMETER RESULT ERROR`, cause 3201)으로 거절합니다. 이 오류는 통신사 가입자 DB에서 나오므로, ROM보다는 SKT 쪽 회선의 VoLTE 설정 문제로 보입니다. 같은 SIM이 예전에 MIUI에서는 VoLTE가 됐기 때문에, 지금 SKT가 왜 거절하는지는 아직 모릅니다. 거절을 받은 뒤 모뎀은 폰을 다시 켤 때까지 재시도하지 않습니다. SKT를 쓰신다면 이 오류로 통신사에 문의해 볼 수 있습니다. 다른 통신사에서의 결과도 알려 주세요.
- 전화와 모바일 데이터는 SIM을 **1번 자리**에 넣었을 때 됩니다(24.0-20261212). SKT 망 SIM을 **2번 자리**에 넣었을 때는 SIM은 정상으로 읽혔지만 망이 IMEI를 받지 않는다는 사유(`ILLEGAL_ME`)로 등록을 거부했습니다. 2번 자리는 두 번째 IMEI를 쓰는데, 국내 통신사가 듀얼심 폰의 두 번째 IMEI를 따로 관리한다는 사례가 있습니다. 국내에서는 SIM을 1번 자리에 넣으세요.
- 무선 화면 전송(Miracast): 24.0-20261211부터 공식 트리의 제조사 파일을 씁니다. 실제 동작은 확인하지 않았습니다.

## 공식 24.0 트리 위에 더한 것

24.0-20261211부터는 공식 lineage-24.0 트리를 쓰고, 그 위에 다음만 더했습니다.

- 무선 충전 칩(`idt`) 전원 장치에 SELinux 라벨을 붙였습니다(24.0-20261204부터). 배터리 상태 서비스가 이 장치를 읽을 수 있게 됩니다.
- fstab에서 GSI AVB 키 줄을 지웠습니다.
- 업데이트 메뉴가 이 저장소의 업데이트 목록(`ota/cepheus.json`)을 읽도록 `lineage.updater.uri`를 지정했습니다(24.0-20261206부터).
- LiveDisplay 색 온도 설정이 보이도록 야간 조명을 껐습니다(24.0-20261212부터).
- 업데이트 메뉴의 **Recent changes**(변경 내역) 버튼이 이 저장소의 Releases를 가리키게 했습니다(24.0-20261212부터).
- GApps를 함께 빌드할 수 있는 선택 항목(`WITH_GMS`)을 넣었습니다. 릴리스 빌드에서는 끕니다.
- 빌드 호스트용 수정 하나(빌드 도구의 메모리 설정 전달)가 있습니다. ROM 동작과는 관계없습니다.

24.0-20261206까지는 lineage-23.2 기기 트리를 Android 17에 맞게 직접 고쳐 썼습니다. 옛 libion 구현, configstore, fastbootd 기본값, libperfmgr 네임스페이스, XiaomiParts의 SELinux 규칙, Miracast 제조사 라이브러리 연결 등입니다. 이런 수정의 대부분이 공식 24.0 트리에 들어가서, 24.0-20261211부터는 뺐습니다.

## 소스

각 릴리스의 `sources-*.zip`에 소스가 들어 있습니다.

- `patches/`: 저장소별로, 기준 커밋 위에 올라간 패치(`git format-patch`)
  - `patches/README.txt`에 저장소별 패치 수와 기준 커밋이 있습니다.
  - 제조사 파일 저장소의 패치는 바이너리 내용을 뺐습니다. 바뀐 바이너리는 기기 트리의 `extract-files.py`에 적힌 수정(blob fixup)으로 다시 만들 수 있습니다.
  - 결과 파일의 SHA-1은 `proprietary-files.txt`에 고정되어 있습니다.
- `pinned-manifest.xml`: 모든 저장소의 기준 커밋을 고정한 매니페스트
- `local-manifest-cepheus.xml`: 로컬 매니페스트(기기 트리, 커널, 제조사 파일)

빌드 방법:

1. LineageOS 24.0 소스를 받습니다(`repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs`).
2. 로컬 매니페스트를 `.repo/local_manifests/`에 넣고 `repo sync`를 실행합니다. 같은 커밋을 원하면 `pinned-manifest.xml`을 씁니다.
3. 각 저장소에서 `git am`으로 패치를 적용합니다.
4. `source build/envsetup.sh`, `lunch lineage_cepheus-cp2a-userdebug`, `m bacon` 순서로 빌드합니다.

### 커널 (GPL-2.0)

- 소스: 공식 LineageOS 커널 https://github.com/LineageOS/android_kernel_xiaomi_sm8150 (lineage-24.0), 수정 없이 사용
- 버전: `4.14.357-openela-perf-gb7d3da8de605` (24.0-20261211, 24.0-20261212 릴리스, 커밋 `b7d3da8d`, CFI 켜짐)
  - 24.0-20261203~24.0-20261206 릴리스는 `4.14.357-openela-perf-gfa00de56d504`(커밋 `fa00de56`)입니다.
- 설정: sm8150 공통 트리의 `TARGET_KERNEL_CONFIG`에 `vendor/xiaomi/cepheus.config`를 더한 것
- 전체 소스: 각 릴리스의 `kernel-xiaomi-sm8150-<커밋>-<태그>.tar.xz`

tar.xz가 어느 커밋인지는 다음 명령으로 확인할 수 있습니다.

```
xz -dc kernel-xiaomi-sm8150-<커밋>-<태그>.tar.xz | git get-tar-commit-id
```
