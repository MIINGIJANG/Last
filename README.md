# LAST

[![Download APK](https://img.shields.io/badge/Download-APK-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/MIINGIJANG/Last/releases/latest)
[![Tests](https://img.shields.io/github/actions/workflow/status/MIINGIJANG/Last/test.yml?style=flat-square&label=tests)](https://github.com/MIINGIJANG/Last/actions/workflows/test.yml)

LAST는 주변기기 분실을 막아주는 Android 앱이에요. 이어폰, 키보드, 충전기 같은 기기를 등록해 두면 연결 상태를 백그라운드에서 지켜보고, 연결이 끊긴 순간의 위치·시간·WiFi 정보를 자동으로 기록해요. 대시보드, 연결 기록, 마지막 위치 지도에서 기기를 어디에 두고 왔는지 바로 확인할 수 있어요.

**자세한 내용은 [프로젝트 개요 문서](docs/overview.md)를 참고하세요.**

<img src="docs/assets/demo-iphone.webp" width="320">

## 시작하기

> [!NOTE]
> GPS와 Bluetooth를 쓰기 때문에 에뮬레이터보다 실기기에서 실행하는 걸 권장해요. 빌드하려면 Android Studio Ladybug 이상과 JDK 17 이상이 필요해요.

1. APK를 빌드하세요:

**Debug 빌드 (권장):**

```bash
./gradlew assembleDebug
```

**Release 빌드:**

```bash
cp keystore.properties.example keystore.properties
./gradlew assembleRelease
```

2. `app/build/outputs/apk/` 의 APK를 기기에 설치하고, 권한을 허용한 뒤 **장치 관리** 탭에서 기기를 등록하세요.

Release 서명 키를 만드는 방법은 [빌드 및 실행](docs/overview.md#8-빌드-및-실행)을 참고하세요.

## 문서

요구사항과 설계는 [Conceptualization](Conceptualization_%5B22212058_장민기%5D.md), [Analysis](Analysis_%5B22212058_장민기%5D.md), [Design](Design_%5B22212058_장민기%5D.md) 문서에 정리돼 있어요. 개정 이력과 아키텍처, DB 스키마는 [프로젝트 개요](docs/overview.md)에서 볼 수 있어요.

## 버그 제보

문제를 발견하면 [GitHub 이슈](https://github.com/MIINGIJANG/Last/issues)로 알려주세요. 어떤 화면에서 무엇을 했는지와 사용한 기기를 함께 적어주시면 빨리 고칠 수 있어요.

## 데이터 수집, 사용, 보관

LAST는 앱에 필요한 최소한의 정보만 다뤄요.

### 데이터를 쓰는 방식

등록한 기기의 연결·해제 시점과 그때의 위치, WiFi 정보를 기록해 마지막 위치와 연결 기록을 보여주는 데만 써요.

### 개인정보 보호

기록은 기기 안의 데이터베이스에만 저장되고 클라우드 백업에서 제외돼요. 이벤트는 180일, 로그는 90일이 지나면 자동으로 지워져요. 지도를 보여주거나 좌표를 주소로 바꿀 때만 지도·주소 서비스에 접속해요.

## 소개

등록한 주변기기의 연결이 끊긴 위치와 시간을 자동으로 기록하는 분실 방지 앱. Kotlin, Jetpack Compose, Room으로 만들었어요.

- 문서: [프로젝트 개요](docs/overview.md)
- 개발: 장민기 (mingijang@yu.ac.kr)
