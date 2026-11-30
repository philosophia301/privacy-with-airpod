# 기능 구성 안내

이 문서는 헤엄치는 가림, 메뉴 막대 아이콘, 설정 창, 배치 수정 화면, 팔 길이 기본값, 설정 기억의 파일 위치와 값 규칙을 고치려는 개발자와 agent가 쓰는 안내임.
각 기능의 사용자 결정은 [spec](spec.md)이 소유하며, 이 문서는 결정을 옮기지 않고 지금 구성과 미검증 범위만 적음.
실험 결과와 판정은 [docs 색인](README.md)의 결론 문서에 있음.

## 헤엄치는 가림

결정은 [spec](spec.md#헤엄치는-가림)이 소유함.
그림 교체 절차는 [헤엄 그림 바꾸기](development.md#헤엄-그림-바꾸기)를 따름.
그림 출처와 실험 경위는 [헤엄치는 가림 결론](findings/swim-cover.md)에 있음.

| 경로 | 역할 |
| --- | --- |
| `Resources/Swim/swim.tiff` | 물 페이지와 치키 자세가 든 그림 한 장. 교체는 개발 안내를 따름 |
| `Sources/PrivacyAirPods/SwimStage.swift` | 블러 설정에서 바다 앞단과 물가 위치를 계산하고, 화면 여럿에 같은 바다를 그림 |
| `Sources/PrivacyAirPods/SwimOverlay.swift` | 가림 창 안에 물과 치키 프레임을 그림 |
| `Tests/PrivacyAppTests/SwimOverlayTests.swift` | 헤엄 프레임 계산을 확인하는 테스트 |

- 물가는 포말 칸 가운데를 블러 강도 10% 자리에 둠.
  포말 앞 물보라 끝이 블러가 막 시작되는 곳에 닿게 하려는 것임.
- 화면 전체가 가려지면 깊은 물 그림 뒤를 반복 물로 이어 채움.
- 반복 물은 깊은 물 그림의 바다 쪽 끝부분(깊이 0.55~1)을 끝 열 평균 밝기로 고르게 낮춤.
- 끝 15%는 한 주기 앞 열과 섞어 이음매를 없앰.
  거울 반복은 쓰지 않음.
  빛 무늬가 좌우 대칭으로 드러나기 때문임.
- 물 무늬는 공용 `SwimWaterClock`이 초당 14쪽씩 넘기고 끝에서 되돌아옴.
  물이 보이는 화면이 하나도 없으면 시계를 멈춤.
- 치키 자세는 고개 위치로 48쪽 중 하나를 고름.
- 치키는 2.4초 주기로 칸의 3%만큼 위아래로 떠 있음.
- 여러 모니터는 모든 화면이 배치 전체의 시선 기준 각도로 같은 바다를 계산함.
- 물 깊이는 화면마다 그 화면 폭으로 재어 더함.
  그래서 경계 양쪽에서 같은 바다가 이어짐.
- 치키 크기와 높이는 화면 가운데끼리 이어 바꿈.
  높이는 `DisplayPose`에서 구한 화면 위아래 끝의 올려본 각도를 씀.
- 칸이 걸친 화면마다 같은 치키를 나눠 그림.
- 왼쪽에서 가림이 퍼질 때 치키는 오른쪽을 보고, 반대쪽에서는 왼쪽을 봄.
- 물 페이지 한 장(읽기와 반복 물 만들기)은 약 9.5ms(2026-11-20 개발 빌드 측정)라, 다음 장을 메인 스레드 밖에서 미리 읽음.
- 아직 못 읽은 페이지는 앞 그림을 그대로 두고, 다 읽으면 다시 그림.
- 치키 자세 한 장은 약 2.4ms로 메인 스레드에서 읽음.

### 미검증 범위

- 실제 AirPods 착용감과 실물 모니터에서 본 외형은 미검증임.
- 여러 모니터 검증은 화면을 평면에 펼친 합성 시뮬레이션뿐이라, 실제 눈에서 본 경계 연속성과 다를 수 있음.
- 반복 물 주기가 눈에 띄는지, 장시간 CPU 사용은 미확인임.

## 메뉴 막대 아이콘

결정은 [spec](spec.md#메뉴-막대-아이콘)이 소유함.
앱 아이콘과 같은 원본 캐릭터를 쓰며, 흐림 단계별 그림 25장을 미리 만든 뒤 앱이 시각에 맞춰 골라 보여줌.
흐림 수치는 이 문서에 복사하지 않으며, 스크립트와 코드 상수가 소유함.

| 경로 | 역할 |
| --- | --- |
| `scripts/make-menu-bar-icon.py` | 메뉴 막대 프레임 25장 생성. 캐릭터 마스크와 원본 경로는 `make-app-icon.py`를 불러 재사용함 |
| `Resources/MenuBarIcon/` | `blur-00.png`부터 `blur-24.png`까지 25장, 44×36px RGBA. 스크립트 산출물이며 앱은 이 파일만 읽음 |
| `Sources/PrivacyAirPods/MenuBarIcon.swift` | 리듬 규칙, 프레임 로드와 색 유지, 주기 갱신, 메뉴 라벨, 판본 문구. 프레임이 없으면 SF Symbol 눈으로 대체 |
| `Sources/PrivacyAirPods/PrivacyAirPodsApp.swift` | `MenuBarExtra`의 label과 메뉴 맨 위의 판본 문구를 둠 |
| `scripts/build-app.sh` | `Resources/MenuBarIcon`을 번들 `Contents/Resources/MenuBarIcon`에 복사한 뒤 서명함 |

### 리듬과 갱신 방식

보호가 시작된 시각을 기준으로 한 주기를 반복함.

```
보호 켬 → 흐려짐(전환, 10fps) → 흐림 유지(정지) → 걷힘(전환, 10fps) → 선명(정지) → 흐려짐 …
보호 끔 → 즉시 선명, 예약 취소
```

- 정지 구간은 다음 구간 경계까지 예약 한 번만 두고 프레임을 바꾸지 않음.
- 전환 구간에서만 10fps Timer가 프레임 번호를 바꿈.
- 꺼짐과 손쉬운 사용 동작 줄이기에서는 예약이 없음.
- 보호 상태나 동작 줄이기 설정이 바뀌면 이전 예약을 모두 취소하고 현재 시각에 맞춰 다시 계산함.
- 시계는 `MenuBarIconClock`으로 주입받아, 테스트가 수동 시계로 경계 시각을 확인함.
- 전환 갱신을 10fps로 둔 까닭은 `MenuBarExtra` label 갱신 비용임.
  측정 원문은 `87af417:docs/development.md`의 "메뉴 막대 아이콘 — 2026-11-12" 절에 있음.
- 10fps는 AppKit 직접 갱신과 비슷한 비용이면서, 메뉴를 AppKit으로 다시 만들지 않아도 됨.

### 미검증 범위

- 보호 중 10초 리듬은 사용자가 실제 AirPods 보호에서 본 것으로 확인함(2026-11-12).
- 동작 줄이기 정지는 실제 AirPods 보호에서 확인하지 않음.
- 전환 구간 CPU 수치는 시험 앱 기준임.
  이 앱의 보호 중 렌더링 부하와 겹친 실제 수치는 미측정임.
- 원본이 282×222px이라 22×18pt 표시의 세부는 원본 해상도에 묶임.
- 메뉴 막대 status item은 이 macOS에서 앱 소유 CGWindow로 잡히지 않아, 실물 확인은 메뉴 막대 영역 화면 캡처로만 함.

## 설정 창

결정은 [spec](spec.md#설정-창)이 소유함.
설정 창은 시안 2-2 스탬프 타일 구성을 따름.
준비 상태 규칙, 색, 글꼴, 포즈 같은 표시 값은 `Settings/` 아래 작은 타입으로 나눠 맡음.

| 경로 | 역할 |
| --- | --- |
| `Sources/PrivacyAirPods/Settings/` | 설정 창 전체. `SettingsView`는 상태 카드와 탭, `ReadyTab`은 준비 타일, `HideTab`은 미리보기와 슬라이더 |
| `Sources/PrivacyAirPods/Settings/` | `Readiness`는 준비 상태 파생 규칙, `CheekyTheme`은 색과 글꼴과 배지, `FinSlider`는 지느러미 슬라이더, `CharacterArt`는 상태별 포즈 |
| `Resources/Character/` | 포즈 5장(`lost`, `think`, `relax`, `cheer`, `guard`). 다시 만드는 절차는 [설정 창 캐릭터 다시 만들기](release.md#설정-창-캐릭터-다시-만들기) |
| `Resources/Fonts/` | Bagel Fat One TTF와 SIL OFL 1.1 문서 |
| `scripts/build-app.sh` | 포즈 5장과 글꼴을 번들 `Contents/Resources/Character/`와 `Contents/Resources/Fonts/`로 복사함. 하나라도 없으면 실패함 |
| `Tests/PrivacyAppTests/ReadinessFlowTests.swift` | 준비 항목 상태를 실제 설정 흐름으로 검사하는 e2e |

### 글꼴 등록과 대체

- Bagel Fat One은 `Resources/Fonts/BagelFatOne-Regular.ttf`에서 번들 `Contents/Resources/Fonts/`로 복사됨.
- `CheekyTheme`이 번들의 TTF를 CoreText로 등록한 뒤 PostScript 이름 `BagelFatOne-Regular`로 찾음.
- 등록이나 조회에 실패하면 `.system(design: .rounded)` bold로 대체함.
- 한글 글자는 항상 시스템 글꼴을 쓰며, 굵기는 medium, semibold, bold만 씀.

### 정면 기준이 사라질 때

- 입력 중단이나 화면 구성 변경으로 정면 기준(`deskReference`)이 사라지면, `AppModel`이 가리기 탭을 직접 돌려보기로 돌려놓음.
- 메뉴 상태 문구는 '화면 구성이 바뀜 · 정면과 배치를 다시 맞춰 주세요'를 씀.

### 미검증 범위

- 창은 라이트 모양으로 고정함.
  시스템 다크 모드에서도 고정되는지는 미확인임.
- 보호 중 상태 카드(노랑 바탕과 체커 띠)와 VoiceOver 읽기 순서는 미확인임.

## 배치 수정 화면

결정은 [spec](spec.md#배치-수정-화면)이 소유함.
배치 수정 시트는 Design 캔버스의 배치 안 2를 따름.
이전 3D 배치 장면은 이 시트로 대체됨.
실험 경위는 [화면 배치와 3D 결론](findings/screen-layout-and-3d.md)에 있음.

| 경로 | 역할 |
| --- | --- |
| `Sources/PrivacyAirPods/Settings/LayoutSheet.swift` | 600 폭 배치 시트. 헤더, 지도 카드, 팔 길이 칩, 선택 패널, 고개 확인 줄, 취소와 적용 |
| `Sources/PrivacyAirPods/Settings/LayoutMap.swift` | 위에서 본 지도(`TopLayoutMap`)와 옆에서 본 높이 그림(`SideHeightView`), 끌기와 키보드 입력을 편집 상태에 전달 |
| `Sources/PrivacyAirPods/Settings/LayoutEditor.swift` | 배치 편집 상태, 좌표 변환, 끌기와 키보드 규칙, 흐림 강도 조회. SwiftUI 뷰를 가지지 않음 |
| `Tests/PrivacyAppTests/LayoutEditingFlowTests.swift` | 지도 조작이 `AppModel`의 적용을 거쳐 실제 보호 경계를 바꾸는 e2e |

### 좌표 규칙

- 위에서 본 지도는 1cm가 1.85pt(`LayoutEditor.mapScale`)임.
- 머리 관측점은 지도 가로 가운데, 아래쪽에서 28pt 위에 놓임(`mapOrigin` 278, 328).
- 지도에서 위쪽이 앞(z)이고 오른쪽이 x임.
- 옆에서 본 높이는 1cm가 0.8pt(`LayoutEditor.sideScale`)임.
- 눈 위치는 그림 왼쪽에서 16pt, 그림 위쪽에서 55pt 아래에 놓임(`sideOrigin`).
  가로는 거리, 세로는 눈 기준 높이임.
- 화면 위치와 모양은 `DisplayPose`의 cm 값에서 바로 계산함.
- 화면 오른쪽 끝은 (x + w/2 cos yaw, z - w/2 sin yaw)임.

### 흐림 표시

- 모니터 앞면 띠의 흐림은 `RenderSettings.spatial(...).strength(at:)`를 그대로 씀.
- `LayoutEditor.faceStrengths`가 이 호출만 감쌈.
- 시안의 그림과 흐림 규칙을 따로 계산하지 않음.
  실제 보호와 어긋날 수 있기 때문임.

### 관찰 경계

- sample마다 바뀌는 고개 각도(`LiveReadout`)는 `TopLayoutMap`, `SideHeightView`, `GazeCheckRow`만 관찰함.
- 시트 본체 `body`는 readout 값을 읽지 않음.
- 이 경계는 `ProtectionFlowTests`의 `steadyHeadInputRedrawsOnlyLiveReadoutNotWholeSettingsWindow` 계약과 같은 목적임.

### 지도 표기

- 화면 이름은 번호 badge 위에 둠.
  1.85pt/cm 축척에서 badge와 화면 사이가 좁아, 이름이 화면 몸체와 겹치기 때문임.
- 거리 고리 숫자(50, 100, 150)는 고리 왼쪽 끝 아래, 머리 높이 줄 밑에 둠.
  가운데 위에 두면 고개 방향 선과 화면에 겹침.
- 화면 메뉴의 label은 글자만 줌.
  펼침 표시는 AppKit 메뉴 단추가 그리는 시스템 것을 씀.

### 미검증 범위

- 지도의 고개 표시는 실제 AirPods 입력으로 확인하지 않음.
- 끌기, 손잡이, 방향키 조작은 사용자가 실제 창에서 확인함(2026-11-12).
- VoiceOver 조작은 미검증임.
- 옆 그림과 위에서 본 지도의 실제 크기 감각은 실물 모니터 기준으로 확인하지 않음.

## 팔 길이 기본값

설정 창의 팔 길이 기본값은 [Size Korea 인체항목 검색](https://sizekorea.kr/human-meas-search/human-data-search/meas-item)의 8차, 20~69세 조회값을 씀.
팔길이는 어깨점에서 노뼈위점을 지나 손목안쪽점까지의 체표 길이임.
손가락 끝까지의 길이나 눈에서 모니터까지의 수평거리가 아니므로, 개인 거리 자동 측정으로 쓰지 않음.
여성 기본값과 성별 변경 시 팔 길이 초기화는 `HumanGuide`가 소유함.
손 모형은 도식이며 손길이 평균을 적용하지 않음.

- 조회 조건은 `measItemCds=S-STa-S-[SD01~EB01~WR02]-DM`, `measDegree=8`, `agePeriod=20-69`, `searchMode=NORMAL`, `gender=F` 또는 `M`임.
- 수치는 2026-09-14 조회 기준이며, 단위는 mm임.
  앱 표시는 cm로 바꾼 값임.

| 성별 | API 평균(mm) | 표본 수 | 표준편차(mm) | 앱 표시(cm) |
| --- | ---: | ---: | ---: | ---: |
| 여성 | 530.12 | 5298 | 27.40 | 53.0 |
| 남성 | 581.98 | 4339 | 28.23 | 58.2 |

- 집계 API 표본 수와 조사 보고서 참여자 수가 같은지는 확인하지 않음.
- 이 값을 전체 성인 인구의 가중 평균으로 단정하지 않음.

## 설정 기억

결정은 [spec](spec.md#설정-기억)이 소유함.
이 절은 저장 형식, 되살리는 조건, 로그인할 때 열기 구성을 적음.

| 경로 | 역할 |
| --- | --- |
| `Sources/PrivacyAirPods/SettingsMemory.swift` | UserDefaults 읽기와 쓰기, 저장 형식(`StoredSettings`, `StoredPose`, `StoredGuide`), 조합 키, 저장 배치와 현재 화면의 대응 |
| `Sources/PrivacyAirPods/AppModel.swift` | 시작할 때 설정을 되살리고, 값이 바뀌면 저장함. 배치 적용에 성공하면 그 조합의 배치를 저장함 |
| `Sources/PrivacyAirPods/DisplayLayout.swift` | 연결 화면마다 `CGDisplayCreateUUIDFromDisplayID`로 UUID를 붙이고, frame으로 세로 화면 여부를 판정함 |
| `Sources/PrivacyAirPods/LoginItem.swift` | '로그인할 때 열기' 상태와 `SMAppService.mainApp` 연결 |
| `Tests/PrivacyAppTests/SettingsMemoryFlowTests.swift` | 재실행, 모니터 연결과 분리, display ID 변경, 회전, 손상 값에서 설정과 배치가 되살아나는지 보는 e2e |
| `Tests/PrivacyAppTests/LoginItemFlowTests.swift` | 로그인 항목 대역으로 스위치 상태와 오류 안내를 확인함 |

### 저장 형식

- `settings.v1`은 `StoredSettings` JSON임.
  시작 각도, 농도, 연결 폭, 반응 시간, 팔 길이, 모형(`female`, `male`)을 담음.
- 모형은 화면 문구(`HumanGuide.rawValue`)가 아닌 별도 키로 저장함.
  문구를 고쳐도 기억이 깨지지 않게 하려는 것임.
- 옛 선택 키(`retainBlurOnInputLoss`, `hideWhenAway`)는 읽지 않고 무시하며, 나머지 값은 되살림.
- `layouts.v1`은 조합 키마다 `StoredPose` 배열을 담은 JSON 객체 하나임.
- 조합 키는 연결된 화면 UUID를 정렬해 쉼표로 이은 값임.
  항목을 따로 해석하므로 한 조합이 깨져도 다른 조합은 남음.
- 직접 돌려보기 각도, 보호 상태, 정면 기준, 화면 내용, 센서 값은 저장하지 않음.
- 저장소 키 이름의 `v1`은 형식을 바꿀 때 올림.
  읽을 수 없는 형식은 nil로 보고 기본값을 씀.

### 되살리는 조건

- 설정은 읽은 값을 슬라이더 범위(시작 각도 0~45, 농도 15~80, 연결 폭 0~50, 반응 시간 0.03~0.5, 팔 길이 40~85)로 자름.
- NaN은 하한으로 보냄.
  되살리는 동안에는 항목마다 다시 쓰지 않음.
- 배치는 화면 UUID가 모두 있고 서로 다르며, 저장한 화면 수와 UUID 집합이 현재와 같고, 화면마다 저장 당시 세로 여부가 같을 때만 되살림.
- 화면 id는 재부팅이나 재연결에서 바뀌므로 UUID로 대응시킴.
- 배치 값은 앱이 적용할 수 없는 값(유한하지 않음, 폭과 높이와 거리가 0 이하, 위치와 크기 10m 초과, 회전 90도 초과)만 손상으로 거름.
- 배치 시트 편집기의 범위로 자르지 않음.
  그러면 손대지 않은 기본 배치가 되살아나지 않기 때문임.
- 화면 구성이 바뀌면 보호를 끄고 정면 기준을 지움.
  같은 조합이면 '정면을 다시 맞춰 주세요', 처음 보는 조합이면 '정면과 배치를 다시 맞춰 주세요'를 씀.

### 로그인할 때 열기

- 앱은 스스로 등록하지 않음.
  스위치를 켤 때만 `register`, 끌 때만 `unregister`를 부름.
- 설정 창이 보일 때와 앱이 활성화될 때 상태를 다시 읽어, 시스템 설정에서 바꾼 값을 반영함.
- 한 번도 등록하지 않은 앱의 `SMAppService.mainApp.status`는 `.notFound`임.
  이는 [Apple 포럼 보고](https://developer.apple.com/forums/thread/719862)와 같음.
- `.notFound`는 `.notRegistered`와 같이 꺼짐으로 보고, 등록이 실패하면 오류 문구를 보임.
- 승인이 필요하면(`.requiresApproval`) 안내와 '시스템 설정 열기' 단추를 보임.

### 미검증 범위

- `/Applications` 설치본의 로그인 항목 등록과 실제 로그인 시 자동 실행은 배포 판본에서 사람 확인이 남음.
- 같은 모델 모니터 두 대가 같은 UUID를 보고하면 그 조합은 기억하지 않음.
  실제 사례는 확인하지 않음.
