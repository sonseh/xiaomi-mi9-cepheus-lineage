# 샤오미 Mi 9 (cepheus) LineageOS 24.0

샤오미 Mi 9(cepheus)용 **비공식 LineageOS 24.0(Android 17)** 빌드입니다. 빌드 파일은 이 저장소의 **Releases**에 있습니다.

**아직 폰에서 부팅해 보지 않은 시험 전 빌드입니다.** 그래서 사전 릴리스(pre-release)로 올렸습니다. 지금까지 확인한 것은 빌드가 끝까지 통과했다는 것뿐입니다. 폰에서 확인하면 이 문서와 릴리스 설명을 고치겠습니다.

공식 LineageOS에는 Mi 9용 24.0이 아직 없습니다. 공식 Mi 9 기기 트리는 23.2(Android 16)까지만 있습니다. 이 빌드는 다음을 바탕으로 Android 17에 맞게 고친 것입니다.

- 공식 LineageOS의 Mi 9 기기 트리(lineage-23.2)
- sm8150 공통 트리와 커널(lineage-24.0)
- TheMuppets의 제조사 파일(lineage-23.2)

## Google 앱은 들어 있지 않습니다

이 빌드에는 Play 스토어를 비롯한 Google 앱이 없습니다. 공식 LineageOS와 같은 방식입니다. Google 앱이 필요하면 ROM을 설치한 직후, **첫 부팅 전에** Android 17용 GApps 패키지를 따로 설치하세요. 방법은 아래 "Google 앱 설치(선택)"에 있습니다.

## 설치 전에 알아 둘 것

- **부트로더 잠금이 풀려 있어야 합니다.** 잠금 해제 방법은 이 저장소에서 다루지 않습니다.
- **처음 설치하면 내부 저장공간을 포함해 폰의 데이터가 모두 지워집니다.** 사진 등은 먼저 옮겨 두세요.
- **MIUI 12.5(Android 11) 펌웨어가 필요합니다.**
  - 이 빌드의 제조사 파일은 `V12.5.1.0.RFAMIXM`(글로벌, Android 11)에서 가져왔습니다.
  - ROM zip에는 모뎀이나 부트로더 같은 펌웨어가 들어 있지 않습니다. 더 오래된 MIUI를 쓰고 있다면 먼저 MIUI 12.5(Android 11)로 올리세요.
- PC에 최신 Android SDK Platform-Tools(`adb`, `fastboot`)가 있어야 합니다.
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
3. 곧바로 리커버리로 들어갑니다. 전원 버튼을 길게 눌러 폰을 끈 뒤, **볼륨 위 + 전원**을 로고가 나올 때까지 누릅니다.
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

GApps는 반드시 첫 부팅 전에 넣어야 합니다. GApps 없이 한 번 부팅했다면 Format data부터 다시 해야 합니다. 이 빌드와 MindTheGapps를 함께 쓰는 것도 아직 확인하지 않았습니다.

## 업데이트

리커버리에서 새 ROM zip을 `adb sideload`로 설치하면 데이터는 그대로 남습니다. 새 릴리스 설명에 따로 적혀 있지 않으면 fastboot로 다시 넣을 파일은 없습니다.

## 그 밖의 첨부 파일

- `boot.img`: 이 빌드의 커널과 램디스크입니다. ROM zip이 같은 것을 설치하므로 따로 넣을 필요는 없습니다.
- `super_empty.img`: 동적 파티션의 빈 배치 정보입니다. 보통 설치에는 필요 없습니다. ROM zip이 설치할 때 같은 배치를 씁니다.

## 확인한 것과 확인하지 못한 것

확인한 것(PC에서):

- 빌드가 끝까지 통과했습니다. 여기에는 SELinux 정책 검사(neverallow)와 제조사 라이브러리의 심볼 검사가 들어 있습니다.
- 시스템 쪽 제조사 라이브러리가 쓰는 함수가 Android 17 라이브러리에 모두 있는지 따로 한 번 더 검사했습니다.
- ROM zip은 기기가 cepheus인지 확인한 뒤 설치합니다. Google 앱이 들어 있지 않습니다.

확인하지 못한 것:

- **폰에서는 아무것도 확인하지 않았습니다.** 부팅, 화면, 터치, Wi-Fi, 블루투스, 전화와 모바일 데이터, 카메라, 지문, 소리, NFC 모두 확인 전입니다.
- 무선 화면 전송(Miracast): Android 17에서 바뀐 라이브러리에 맞게 연결만 고쳤습니다. 빌드 검사는 통과했지만 실제 동작은 확인하지 않았습니다.

## 공식 23.2 트리에서 바꾼 것

- Android 17(LineageOS 24.0) 빌드 시스템에 맞췄습니다. 같은 칩을 쓰는 공식 sm8250 공통 트리의 24.0 변경을 따랐습니다.
  - 옛 libion 구현 사용
  - configstore 비활성화 제거
  - fastbootd 기본값
  - libperfmgr 네임스페이스 갱신
  - fstab의 GSI AVB 키 제거
  - XiaomiParts(기기 설정 앱)를 coredomain으로 지정. 이 기기에는 없는 팝업 카메라 LED 접근 규칙은 지웠습니다.
- Miracast 제조사 라이브러리를 Android 17에 맞게 고쳤습니다.
  - Android 17에서 없어진 `libheif` 의존 제거
  - 오디오 공통 타입 V5 사용
  - Android 17에서 `libaudiobase`로 옮겨진 오디오 함수와 `libgui_shim`의 옛 화면 함수 연결
- 빌드 호스트용 수정 하나(빌드 도구의 메모리 설정 전달)가 있습니다. ROM 동작과는 관계없습니다.
- GApps를 함께 빌드할 수 있는 선택 항목(`WITH_GMS`)을 넣었습니다. 릴리스 빌드에서는 끕니다.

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
- 버전: `4.14.357-openela-perf-gfa00de56d504` (24.0-20261203 릴리스, 커밋 `fa00de56`)
- 설정: sm8150 공통 트리의 `TARGET_KERNEL_CONFIG`에 `vendor/xiaomi/cepheus.config`를 더한 것
- 전체 소스: 각 릴리스의 `kernel-xiaomi-sm8150-<커밋>-<태그>.tar.xz`

tar.xz가 어느 커밋인지는 다음 명령으로 확인할 수 있습니다.

```
xz -dc kernel-xiaomi-sm8150-<커밋>-<태그>.tar.xz | git get-tar-commit-id
```
