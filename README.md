# 샤오미 Mi 9 (cepheus) LineageOS 24.0

샤오미 Mi 9(cepheus)용 **비공식 LineageOS 24.0(Android 17)** 빌드입니다. 빌드 파일은 이 저장소의 **Releases**에 있습니다.

Mi 9 한 대(MIUI 12.5.1 글로벌에서 설치)에서 설치, 부팅, 주요 기능을 확인했습니다. 확인한 것과 확인하지 못한 것은 아래 "확인한 것과 확인하지 못한 것"에 적었습니다. **전화와 모바일 데이터는 아직 확인하지 못했습니다.**

LineageOS는 Mi 9 공식 빌드를 낸 적이 없습니다. 공식 빌드 목록과 위키에 Mi 9이 없습니다. 다만 LineageOS GitHub에는 Mi 9 기기 트리가 있고, 2026년 12월에 lineage-24.0(Android 17) 브랜치가 생겼습니다. 24.0-20261211부터 이 빌드는 다음 공식 트리를 그대로 쓰고, 그 위에 몇 가지만 더합니다(아래 "공식 24.0 트리 위에 더한 것").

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

- **24.0-20261204 이하에서는 업데이트 메뉴가 아무것도 찾지 못합니다.** 이 빌드들은 LineageOS 공식 서버를 보는데, 그곳에는 Mi 9 빌드가 없습니다. 24.0-20261206 이상은 처음 한 번 아래 방법으로 직접 설치하세요.
- 업데이트 설정의 **복구 모드 업데이트(Update recovery)**는 켜지 않아도 됩니다. 켰을 때의 동작은 확인하지 않았습니다.
- 업데이트 화면의 **Recent changes**(변경 내역) 버튼은 LineageOS 공식 사이트를 열어, Mi 9이 없다는 페이지가 뜹니다. 변경 내역은 이 저장소의 Releases를 보세요. 다음 빌드에서 이 버튼이 Releases를 열도록 고칠 예정입니다.

### 리커버리에서 직접(adb sideload)

1. 폰을 리커버리로 재부팅합니다. 개발자 옵션에서 USB 디버깅을 켰다면 PC에서 `adb reboot sideload`를 실행해도 됩니다. 이때는 리커버리가 바로 sideload 대기 상태로 열립니다.
2. 버튼이나 메뉴로 들어갔다면 **Apply update → Apply from ADB**를 고릅니다.
3. PC에서 `adb sideload lineage-24.0-<날짜>-UNOFFICIAL-cepheus.zip`을 실행합니다.
4. **Reboot system now**를 누릅니다.

24.0-20261203에서 24.0-20261204로, 24.0-20261204에서 24.0-20261206으로 이 방법으로 올려, 데이터와 Google 앱(MindTheGapps)이 그대로 남는 것을 확인했습니다.

## 그 밖의 첨부 파일

- `boot.img`: 이 빌드의 커널과 램디스크입니다. ROM zip이 같은 것을 설치하므로 따로 넣을 필요는 없습니다.
- `super_empty.img`: 동적 파티션의 빈 배치 정보입니다. 보통 설치에는 필요 없습니다. ROM zip이 설치할 때 같은 배치를 씁니다.

## 확인한 것과 확인하지 못한 것

확인한 것(PC에서):

- 빌드가 끝까지 통과했습니다. 여기에는 SELinux 정책 검사(neverallow)와 제조사 라이브러리의 심볼 검사가 들어 있습니다.
- 시스템 쪽 제조사 라이브러리가 쓰는 함수가 Android 17 라이브러리에 모두 있는지 따로 한 번 더 검사했습니다.
- ROM zip은 기기가 cepheus인지 확인한 뒤 설치합니다. Google 앱이 들어 있지 않습니다.

확인한 것(폰에서, 2026-12-04~11, Mi 9 한 대):

- MIUI 12.5.1 글로벌(`V12.5.1.0.RFAMIXM`)에서 위 "처음 설치" 순서대로 24.0-20261203을 설치했습니다. fastboot로 넣은 세 파일, ROM sideload, MindTheGapps sideload가 모두 성공했습니다.
- 첫 부팅이 설정 화면까지 됩니다.
- 폰에서 직접 써 보고 확인한 것: 카메라, 소리, 진동.
- PC에서 로그와 상태를 읽어 확인한 것: Wi-Fi 연결, 블루투스 켜짐, 화면 지문 등록과 잠금 해제, NFC 켜짐, 카메라 센서 4개 인식(카메라 ID 11개), 센서 40여 개, GPU(Adreno 640) 동작, Google 앱 설치. 2시간 넘게 켜 둔 동안 앱·시스템 크래시는 없었습니다.
- 24.0-20261203에서 24.0-20261204로 리커버리 sideload 업데이트: 데이터와 Google 앱이 그대로 남고, 무선 충전 칩(`idt`)의 SELinux 거부 기록이 사라진 것을 확인했습니다.
- 24.0-20261204에서 24.0-20261206으로 리커버리 sideload 업데이트: 데이터와 Google 앱이 그대로 남고, 업데이트 메뉴가 읽을 목록 주소(`lineage.updater.uri`)가 들어간 것을 확인했습니다.
- 24.0-20261206에서 24.0-20261211로 업데이트 메뉴(OTA) 업데이트: 폰의 업데이트 메뉴가 새 빌드를 찾아 내려받고 설치한 뒤 다시 부팅했습니다. 데이터와 Google 앱이 그대로 남고, 새 커널(`b7d3da8d`)과 보안 패치 2026-12-01이 적용된 것을 확인했습니다. 업데이트 뒤 Wi-Fi, 블루투스, NFC가 켜져 있고 카메라, 센서, 지문 서비스, GPU가 인식되는 것을 PC에서 확인했습니다. 크래시와 커널 CFI 오류는 없었습니다.

확인하지 못한 것:

- GPS 위치와 무선 충전은 확인하지 못했습니다.
- 전화와 모바일 데이터: SKT 망 SIM을 **2번 자리**에 넣었을 때, SIM은 정상으로 읽혔지만 망이 IMEI를 받지 않는다는 사유(`ILLEGAL_ME`)로 등록을 거부했습니다. 같은 SIM은 MIUI에서 **1번 자리**에 넣어 썼을 때 됐습니다. 2번 자리는 두 번째 IMEI를 쓰는데, 국내 통신사가 듀얼심 폰의 두 번째 IMEI를 따로 관리한다는 사례가 있습니다. 국내에서는 SIM을 1번 자리에 넣으세요. 이 빌드에서 1번 자리로 하는 시험은 아직 하지 못했습니다.
- 무선 화면 전송(Miracast): 24.0-20261211부터 공식 트리의 제조사 파일을 씁니다. 실제 동작은 확인하지 않았습니다.

## 공식 24.0 트리 위에 더한 것

24.0-20261211부터는 공식 lineage-24.0 트리를 쓰고, 그 위에 다음만 더했습니다.

- 무선 충전 칩(`idt`) 전원 장치에 SELinux 라벨을 붙였습니다(24.0-20261204부터). 배터리 상태 서비스가 이 장치를 읽을 수 있게 됩니다.
- fstab에서 GSI AVB 키 줄을 지웠습니다.
- 업데이트 메뉴가 이 저장소의 업데이트 목록(`ota/cepheus.json`)을 읽도록 `lineage.updater.uri`를 지정했습니다(24.0-20261206부터).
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
- 버전: `4.14.357-openela-perf-gb7d3da8de605` (24.0-20261211 릴리스, 커밋 `b7d3da8d`, CFI 켜짐)
  - 24.0-20261203~24.0-20261206 릴리스는 `4.14.357-openela-perf-gfa00de56d504`(커밋 `fa00de56`)입니다.
- 설정: sm8150 공통 트리의 `TARGET_KERNEL_CONFIG`에 `vendor/xiaomi/cepheus.config`를 더한 것
- 전체 소스: 각 릴리스의 `kernel-xiaomi-sm8150-<커밋>-<태그>.tar.xz`

tar.xz가 어느 커밋인지는 다음 명령으로 확인할 수 있습니다.

```
xz -dc kernel-xiaomi-sm8150-<커밋>-<태그>.tar.xz | git get-tar-commit-id
```
