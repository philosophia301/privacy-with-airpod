# 문서 작성 규칙

이 문서는 이 repo의 문서, 주석, 사용자 설명을 쓰는 사람과 agent가 공통 규칙에 더해 따르는 repo 고유 보충임.
공통 규칙은 Hub `rules/`의 `common.md`, `writing.md`, `code.md`가 소유하고, 이 문서와 맞서면 공통 규칙을 따름.

## 문서 자리

문서가 담을 내용은 아래 자리를 따름.

| 담을 내용 | 자리 | 고치는 방식 |
| --- | --- | --- |
| 지금 구성과 절차 | `docs/development.md`, `docs/release.md`, `docs/design.md` | 사실이 바뀌면 고쳐 씀 |
| 제품 행동과 승인 기록 | `docs/spec.md`, `docs/spec-rendering.md` | 승인된 결정은 여기에만 씀 |
| 질문 하나의 판정과 근거 | `docs/findings/<질문>.md` | 같은 질문이면 그 파일을 고쳐 씀 |
| 질문별 진입 색인 | `docs/README.md` | 문서가 바뀔 때 같이 고침 |
| 지운 경위 | 커밋 메시지와 git history | 문서에는 `<커밋>:<경로>`의 절 제목으로 가리킴 |

소유권은 [AGENTS 배치 지도](../../AGENTS.md#배치-지도)를 따름.
지운 전체 기록은 `87af417:docs/development.md`의 "<원래 절 제목>" 절처럼 git 위치로 가리킴.

## 상태 표기

‘대기’ 대신 ‘사용 기기 확인 전’, ‘실기기 검증 전’처럼 다음 행동이 보이는 상태를 씀.
