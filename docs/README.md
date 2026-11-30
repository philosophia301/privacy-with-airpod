# 문서 색인

이 문서는 `docs/`에서 알고 싶은 것에 맞는 문서를 고르려는 사람과 agent가 먼저 읽는 색인임.
표에서 질문에 맞는 문서를 열어 결론과 근거를 확인하고, 사실이 바뀌면 그 문서를 고쳐 씀.

## 안내와 spec

| 알고 싶은 것 | 문서 | 한 줄 결론 |
| --- | --- | --- |
| 빌드, 서명, 조작과 복구, 테스트 구성, 실측 도구 | [개발 안내](development.md) | 지금 실행과 검사 절차를 담고, 날짜순 실험 기록은 담지 않음 |
| 직접 배포, 앱 내 업데이트, 아이콘과 캐릭터 재생성 | [배포 안내](release.md) | 지금 배포 절차와 App Store 경로의 차단 요인을 담음 |
| 헤엄치는 가림, 메뉴 막대, 설정 창, 배치, 설정 기억 | [기능 구성 안내](design.md) | 지금 구현된 기능 구성과 미검증 범위를 담음 |
| 승인된 행동과 사용자 결정 | [제품 spec](spec.md) | 사용자 흐름과 승인 기록의 정본이며, 승인되지 않은 항목은 제안으로 표시함 |
| 가림 화면의 방식과 설정 전용 3D 결정 | [가림 화면 결정](spec-rendering.md) | 가림 화면의 착수 기록과 방식 결정의 정본임 |

## 결론 문서

| 독자 질문 | 문서 | 한 줄 결론 |
| --- | --- | --- |
| 어떤 블러 출력 경로로 화면을 가리는가 | [블러 출력 경로](findings/blur-output-path.md) | 독립 합성 공간에 화면마다 창을 붙이고 색조 없는 가변 블러를 거는 경로임 |
| Space와 전체 화면 전환 때 선명한 화면이 드러나는가 | [전환 중 노출](findings/space-transition-exposure.md) | 합성과 키보드 조건에서 노출이 0으로 관측됐고, 트랙패드 중간 정지는 미확인임 |
| 보호 화면이 작업을 버벅이게 하는가 | [보호 화면 성능](findings/protection-performance.md) | 실제 작업 중 버벅임은 아직 판정하지 않았음 |
| AirPods 머리 움직임으로 자리 이탈을 판정할 수 있는가 | [자리 이탈 판정](findings/seat-leave-detection.md) | 머리 움직임만으로 자리 이탈을 안정적으로 판정하지 못함 |
| AirPods 입력이 끊기거나 늦으면 가림을 어떻게 다루는가 | [입력 중단](findings/input-interruption.md) | 0.75초를 넘게 늦으면 가림을 전체 블러로 올리고, 2.5초 끊김이면 보호를 끔 |
| Mac에서 AirPods 머리 움직임으로 화면을 가리는 일이 기술적으로 가능한가 | [기술 타당성](findings/feasibility.md) | 공개 API 경로는 확인했으나 이 앱의 감지와 블러 동작은 미검증임 |
| 화면 배치와 3D 설정 실험에서 무엇을 확인했는가 | [화면 배치와 3D](findings/screen-layout-and-3d.md) | 자동 검사와 내장 화면 한 대의 관측 항목만 확인됐고, 외장 화면 실물 보호는 미확인임 |
| 헤엄치는 가림의 그림과 바다를 어떻게 정했는가 | [헤엄치는 가림 그림](findings/swim-cover.md) | 손그림 바다와 Kling 4.0 치키 영상으로 만든 그림을 쓰고, 착용감은 미검증임 |

## 작업별 규칙

| 작업 | 읽을 곳 |
| --- | --- |
| 제품 행동·권한·저장·구조·scope 결정 | [spec-decisions](rules/spec-decisions.md) |
| 착수·finding·검증·리뷰·커밋 | [workflow](rules/workflow.md) |
| 테스트 추가·수정·완료 근거 판정 | [testing-levels](rules/testing-levels.md) |
| 문서·주석·이름·사용자 설명 | [writing](rules/writing.md) |

## 원본 그림

`docs/assets/`는 사용자가 제공한 원본 그림을 담으며, `app-icon/`은 앱 아이콘 원본이고 `blur-reference/`는 블러 reference 이미지 원본임.
