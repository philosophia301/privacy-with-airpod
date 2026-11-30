# 배포 안내

이 문서는 DMG를 직접 배포하고 업데이트 appcast를 공개하려는 사람과 agent가 준비, 실행, 아이콘과 캐릭터 다시 만들기 절차를 찾는 안내임.
배포 경로와 필수 업데이트 기준은 사용자 결정이며 [spec](spec.md)이 소유함.
이 문서는 결정을 옮기지 않고 지금 구성과 절차만 적음.

## 직접 배포 준비

직접 배포는 App Store 밖에서 받은 앱이 Gatekeeper를 통과하도록 Developer ID 서명과 Apple 공증을 거치는 경로임.
공증은 Apple이 제출물을 자동 검사한 뒤 통과 기록(ticket)을 발급하는 절차임.

한 번만 하는 준비는 다음과 같음.

- Developer ID Application 인증서를 만듦.
  Keychain Access의 Certificate Assistant로 CSR을 저장하고, developer.apple.com Certificates에서 Developer ID → Developer ID Application(G2 Sub-CA)으로 발급받은 `.cer`을 키체인에 추가함.
- 인증서 발급은 Account Holder만 할 수 있음.
  Xcode 경로는 권한 오류로 막힐 수 있어 웹 포털 발급을 기본 절차로 둠.
- 완료 확인은 `security find-identity -v -p codesigning`에 `Developer ID Application: … (K8QJH6APX6)`가 보이는 것임.
- 공증 키체인 프로필을 만듦.
  account.apple.com에서 앱 암호를 만든 뒤 `xcrun notarytool store-credentials privacy-airpods-notary --apple-id <Apple ID> --team-id K8QJH6APX6`를 실행하고 암호는 프롬프트에 입력함.
- 완료 확인은 `xcrun notarytool history --keychain-profile privacy-airpods-notary`가 종료 0인 것임.
- `!` 입력 셸에서는 숨김 암호 입력이 실패할 수 있어 별도 터미널에서 `store-credentials`를 실행함.
- 팀 ID가 다르면 `TEAM_ID`, 프로필 이름이 다르면 `NOTARY_PROFILE` 환경 변수로 바꿈.
- 같은 팀에 Developer ID 인증서가 여럿이면 `DEVELOPER_ID_IDENTITY`에 SHA-1을 지정함.
- 앱 암호는 키체인에만 저장하며 저장소와 스크립트에 넣지 않음.
- 현재 Developer ID 인증서의 만료일은 2027-12-11임(2026-11-11 확인).

### 배포 서명

- 배포 서명 identity는 사용자 팀의 `Developer ID Application: … (K8QJH6APX6)`임.
- 배포 후보는 `./scripts/package-dmg.sh`가 서명함.
  수동으로 서명할 때는 다음 형태를 씀.

```sh
codesign --force --sign 'Developer ID Application: … (K8QJH6APX6)' --options runtime --timestamp '<앱 경로>'
codesign --verify --strict --verbose=2 '<앱 경로>'
```

- 현재 빌드는 Apple Silicon arm64 전용임.
  Intel Mac은 대상이 아님.

## 직접 배포 실행

```text
build-app.sh(release, hardened runtime) → --smoke-test → DMG 조립·서명 → notarytool 제출 → stapler 첨부 → spctl 확인
```

```sh
./scripts/package-dmg.sh                # 서명·DMG·공증·첨부·Gatekeeper 확인
./scripts/package-dmg.sh --no-notarize  # 공증 없이 서명과 DMG 조립만 확인
```

- 결과는 `.build/distribution/<시각>/Privacy-AirPods-<버전>.dmg`에 생김.
- 공증 전에 서명된 실행 파일을 `--smoke-test`로 실행해, 주 화면에 실제 가림 창을 열고 마스크를 갱신하고 닫는지 확인함.
- `--smoke-test`가 실패하면 `smoke-test.log`를 남기고 중단함.
  이 시험 중 주 화면이 잠깐 흐려짐.
- 공증 상태가 Accepted가 아니면 같은 폴더에 `notary-result.json`과 `notary-log.json`을 남기고 실패함.
- 배포할 때마다 Info.plist의 `CFBundleShortVersionString`(사용자에게 보이는 버전)과 `CFBundleVersion`(빌드 번호)을 올림.
- DMG에만 ticket을 첨부하며 앱 단독 첨부는 하지 않음.

### 구성 이유

- `build-app.sh`는 `--build-system native`로 조립함.
  기본 swiftbuild는 실행 파일의 SDK 기록 최소 OS를 15.0으로 남기므로 쓰지 않음.
- 기록이 현재 SDK와 다르면 `build-app.sh`가 실패함.
  native는 deprecated 경고를 출력하며, 제거되어 swiftbuild로 돌아가면 이 검사가 실패로 알림.
- 배포 후보는 개발 번들과 같은 `build-app.sh` 조립 경로를 쓰고, release 구성에서만 hardened runtime과 보안 타임스탬프를 붙임.
  추가 entitlement는 없음.
- DMG는 macOS 27에서 deprecated된 `hdiutil create` 대신 `diskutil image create from`으로 만듦.
  이 명령이 없는 이전 macOS에서는 스크립트가 실패함.
- 앱 ID는 `io.enjoy301.PrivacyAirPods`임.
  앱 ID가 바뀌면 동작 권한을 다시 허용해야 함.

### 미검증 범위

- hardened runtime 앱에서 AirPods 입력을 포함한 실제 보호 동작은 미검증임.
  smoke test로 가림 시작, 마스크 갱신, 종료만 확인함.
- 실제 다운로드 경로의 Gatekeeper 결과와 다른 Mac의 첫 실행은 미확인임.
  quarantine을 붙인 사본으로만 시험함.
- 공증된 새 판본의 실제 보호 동작은 판본마다 따로 확인해야 함.

## App Store 경로의 차단 요인

App Store 제출은 사용자 결정으로 하지 않음.
결정 내용은 [spec](spec.md)이 소유함.
이 절은 다시 검토할 때 쓰는 차단 요인 목록임.

- 실제 보호가 비공개 backdrop과 CGS Space 함수에 의존함.
- 이 의존 때문에 현재 판본은 App Review 2.5.1 조건상 제출 대상이 아님.
  근거는 [블러 출력 경로 결론](findings/blur-output-path.md)에 있음.
- 제출하려면 먼저 실제 보호 출력을 공개 API 경로로 바꿀지 사용자 결정이 필요함.
- 그 뒤에도 App Sandbox 적용과 실기기 재검증이 남음.
- Mac App Store용 인증서와 provisioning profile이 필요함.
- 앱 이름의 Apple 상표(AirPods) 사용을 검토해야 함.
- Xcode 프로젝트 기반 archive와 업로드로 전환해야 함.

## 앱 내 업데이트

업데이트는 Sparkle 2.10.1을 판본 고정으로 씀.
Sparkle은 macOS 앱 업데이트 오픈소스 라이브러리이며, appcast(판본 목록 RSS)를 읽어 새 판본을 찾고 EdDSA 서명이 맞는 파일만 설치함.
결정 내용은 [spec](spec.md#앱-내-업데이트와-필수-업데이트)이 소유함.

```text
실행 시 + 하루 1회 → appcast.xml(main, raw URL) → 새 항목?
  ├─ criticalUpdate 기준보다 낮은 빌드 → UpdateState.requiredVersion → 설정 창과 배치 시트 차단
  ├─ 일반 업데이트 → Sparkle 표준 안내
  └─ 실패, 오프라인 → 판정 유지(막지 않음)
업데이트 버튼 → Sparkle 표준 창 → DMG 내려받기 → EdDSA와 코드 서명 확인 → 교체, 재실행
```

| 경로 | 역할 |
| --- | --- |
| `Sources/PrivacyAirPods/UpdateState.swift` | 필수 판정 상태와 설정 창 차단 modifier. Sparkle을 import하지 않아 Blur Lab에도 컴파일됨 |
| `Sources/PrivacyAirPods/SparkleUpdater.swift` | `SPUUpdater` 생성, 실행 시 확인, delegate로 판정 전달. Lab 빌드에서 제외 |
| `Resources/Info.plist` | `SUFeedURL`(main의 raw appcast), `SUPublicEDKey`, `SUEnableAutomaticChecks`. `CFBundleDevelopmentRegion`을 `ko`로 둠 |
| `scripts/build-app.sh` | `Sparkle.framework`를 `Contents/Frameworks`에 넣고 XPC 서비스를 지운 뒤 같은 인증서로 서명. `codesign --verify --strict --deep`로 확인 |
| `scripts/publish-update.py` | DMG 안 앱의 판본과 서명 확인, 공증 ticket 확인, EdDSA 서명, GitHub Release 생성, appcast 항목 추가 |
| `appcast.xml` | 배포 판본 목록. 스크립트가 맨 위에 항목을 추가하고 사람이 커밋과 push를 함 |

- `CFBundleDevelopmentRegion`을 `ko`로 두어 Sparkle 창도 한국어로 표시함.
  없으면 앱에 지역화 폴더가 없어 영어로 나옴.
- 샌드박스 앱이 아니므로 Sparkle의 Installer, Downloader XPC 서비스는 쓰지 않음.
- hardened runtime의 library validation 때문에 framework 안쪽 실행 파일도 앱과 같은 팀 인증서로 다시 서명함.

### 서명 키

- EdDSA 비밀 키는 `generate_keys --account privacy-airpods`로 만들어 이 Mac의 로그인 키체인에 있음.
- 공개 키는 Info.plist의 `SUPublicEDKey`임.
- Sparkle은 일반 앱 업데이트(DMG, zip)에서 EdDSA 서명과 Apple 코드 서명 중 하나만 맞으면 설치함.
  단 `SUVerifyUpdateBeforeExtraction`을 켜지 않은 경우임.
- 새 키로 바꿀 때는 새 공개 키를 Info.plist에 넣고, 같은 팀 Developer ID로 서명한 판본을 새 키로 서명해 냄.
  기존 앱은 코드 서명으로 받아들이고 이후는 새 키로 이어짐.
- 키와 같은 팀의 Developer ID 서명을 함께 잃으면 기존 앱은 업데이트를 받을 수 없음.
- 로그인 키체인 항목은 iCloud 키체인으로 동기화되지 않으며, 이 Mac에는 Time Machine 대상이 없음.
- 다른 곳에 두려면 `.build/artifacts/sparkle/Sparkle/bin/generate_keys --account privacy-airpods -x <파일>`로 내보내 암호 앱 같은 암호화 저장소에 넣고, 내보낸 파일은 지움.
- `sign_update`가 키에 처음 접근할 때 키체인 암호 창이 뜸.
  "항상 허용"을 고르면 다음 배포부터 묻지 않음.

## 배포 절차

1. Info.plist의 `CFBundleShortVersionString`과 `CFBundleVersion`을 올림.
   Sparkle은 `CFBundleVersion`(빌드 번호)으로 새 판본을 판정함.
2. `./scripts/package-dmg.sh`로 공증 DMG를 만듦.
3. `scripts/publish-update.py <DMG>`를 실행함.
4. 필수 업데이트로 만들 때는 `--required-below <빌드>`를 붙임.
   예를 들어 빌드 4를 내며 `--required-below 4`면 빌드 3 이하가 막힘.
   기준을 정하는 결정은 [spec](spec.md#앱-내-업데이트와-필수-업데이트)이 소유함.
5. 기존 항목의 필수 기준이 더 높으면 그 기준을 이어 붙임.
   Sparkle은 가장 새 항목의 표시만 보므로, 이어 붙이지 않으면 오래된 앱이 풀림.
6. 바뀐 `appcast.xml`을 커밋하고 main에 push함.
   raw URL 캐시 때문에 앱이 보기까지 몇 분 걸릴 수 있음.

`publish-update.py`는 같은 빌드 재게시, 이번 빌드보다 높은 필수 기준, 판본과 다른 DMG 이름이면 appcast를 바꾸지 않고 종료 1함.

### 로컬 시험

- `--local-base-url http://127.0.0.1:<포트>/ --appcast <폴더>/appcast.xml`로 GitHub 없이 appcast만 만듦.
- 그 폴더를 `python3 -m http.server`로 띄움.
  파일 URL appcast는 Sparkle이 거부하므로 HTTP 서버를 씀.
- 시험 앱은 번들 ID와 `SUFeedURL`을 바꿔 다시 서명한 사본을 씀.
- 시험 뒤에는 시험 번들의 사용자 기본값과 캐시를 지움.

### 미검증 범위

- 배치 시트가 열린 상태에서 필수 판정이 들어오면 시트를 닫는 동작은 화면으로 확인하지 않음.
  실행 중 판정은 하루 주기 확인이나 메뉴의 업데이트 확인에서만 생김.
- 메뉴 막대의 보호 켜기와 끄기가 차단 중에도 동작하는 것은 메뉴가 차단 modifier를 쓰지 않는 코드 구조로만 확인함.
- 차단 상태에서 실제 AirPods 보호를 실행해 확인하지 않음.
- 실제 Release 경로의 필수 차단은 로컬 서버로만 확인함.
- 0.1.1 이하는 업데이트 기능이 없어 0.1.2를 직접 설치해야 함.
- EdDSA 비밀 키를 잃었을 때의 키 교체 경로는 Sparkle 소스로만 확인하고 실제로 시험하지 않음.
- 자동 업데이트를 끈 Mac의 업데이트 제안 창은 확인하지 않음.

## 앱 아이콘 다시 만들기

아이콘은 사용자가 준 아기상어 그림에서 캐릭터만 오려 단색 배경에 놓고, 앱의 가변 블러처럼 오른쪽으로 갈수록 흐리게 만든 것임.
캐릭터는 다시 그리지 않음.
결정 내용은 [spec](spec.md#앱-아이콘)이 소유함.

| 경로 | 역할 |
| --- | --- |
| `docs/assets/app-icon/baby-shark-source.png` | 사용자가 준 원본(282×222). 아이콘의 유일한 입력 |
| `scripts/make-app-icon.py` | 캐릭터 오리기, 배경과 가변 블러, macOS 아이콘 템플릿, `iconutil`로 `.icns` 만들기. 결정값은 파일 머리에 있음 |
| `Resources/AppIcon.icns` | 16~512pt의 1x, 2x 10장. 스크립트 산출물이며 빌드는 이 파일만 씀 |
| `Resources/Info.plist` | `CFBundleIconFile`을 `AppIcon`으로 둠 |
| `scripts/build-app.sh` | `.icns`를 `Contents/Resources`에 복사한 뒤 서명함 |

- 원본의 캐릭터 외곽선은 뒤의 물결, 체크무늬와 같은 갈색이라 색만으로 나눌 수 없음.
- 그래서 노란 면과 배의 흰 면에서 외곽선 두께(원본 기준 7px)까지만 넓힘.
- 이 임계값은 이 원본에 맞춘 값이므로 그림을 바꾸면 결과를 보고 다시 맞춰야 함.
- 생성형 업스케일러는 쓰지 않음.
  홍채와 볼 띠에 원본에 없는 질감이 더해져, Lanczos 확대와 약한 선명화만 씀.

다시 만들기는 다음과 같음.

- `scripts/make-app-icon.py`를 실행하면 `Resources/AppIcon.icns`를 덮어씀.
- `--png <경로>`를 붙이면 1024px 원본도 저장함.
- Pillow와 numpy가 필요함.
- 같은 원본으로 두 번 만든 `.icns`가 같았던 기록이 있음.
  다른 환경에서의 결정성은 미확인임.

### 미검증 범위

- 원본이 282×222라 512px 이상으로 크게 보면 외곽선이 조금 부드러움.
  고해상도 원본을 받으면 같은 스크립트로 다시 만들 수 있으나 오리기 결과를 다시 봐야 함.
- Dock 표시는 Dock 자동 숨김 때문에 화면으로 확인하지 않음.

## 메뉴 막대 아이콘 다시 만들기

- `python3 scripts/make-menu-bar-icon.py`를 실행하면 `Resources/MenuBarIcon/`의 25장을 덮어씀.
- Pillow와 numpy가 필요함.
  같은 입력이면 같은 파일이 나옴.
- 흐림 결정값은 스크립트 머리에 있음.
  이 문서에는 흐림 수치를 복사하지 않음.
- 원본 그림이나 캐릭터 마스크를 바꾸면 [앱 아이콘 다시 만들기](#앱-아이콘-다시-만들기)의 `make-app-icon.py`를 먼저 맞춘 뒤 이 스크립트를 다시 실행함.
- 구성과 리듬은 [메뉴 막대 아이콘 절](design.md#메뉴-막대-아이콘)을 따름.

## 설정 창 캐릭터 다시 만들기

가이드 PDF가 있을 때만 다음 명령으로 포즈 5장을 다시 만듦.

```sh
python3 -I scripts/cut-character-poses.py <가이드 PDF>
```

- `-I`는 현재 폴더의 같은 이름 모듈을 읽지 않게 하는 옵션임.
- 스크립트는 가이드 6쪽을 300dpi로 그린 뒤 회색 바탕만 투명하게 바꿈.
- 뒤집기와 색 변경은 하지 않음.
- 산출물은 `Resources/Character/`의 포즈 5장(`lost`, `think`, `relax`, `cheer`, `guard`)임.
- 가이드 PDF는 저장소에 없음.
