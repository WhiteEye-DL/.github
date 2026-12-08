# 🌿 WhiteEye-DL GitHub 컨벤션

AI · BE · FE 세 저장소 모두 같은 규칙을 씁니다.

## 1. 종류

브랜치 · PR 제목 · 커밋 맨 앞에 같은 종류를 붙여요.

| 종류 | 언제 | 자동 라벨 |
|---|---|---|
| `feat` | 새 기능 | enhancement |
| `fix` | 버그 수정 | bug |
| `exp` | 실험 (내용 앞에 EXP 번호) | experiment |
| `data` | 데이터 정제 · 분할 · 그래프 구성 | data |
| `docs` | 문서 | documentation |
| `refactor` | 동작은 그대로, 구조만 정리 | refactor |
| `design` | 화면 시안 · 스타일 (FE) | — |
| `chore` | 설정 · 의존성 등 잡일 | — |

## 2. PR 제목

```text
[<종류>/<이름>] <내용>
```

| 자리 | 쓰는 법 | 예 |
|---|---|---|
| 종류 | 위 표 중 하나 | `feat` |
| 이름 | 내 영문 이름, 소문자 (팀 안에서 겹치지 않게) | `seongjin` |
| 내용 | 무엇을 했는지 한글로 짧게 | `대기열 상위 K건 API` |

```text
[feat/seongjin] 대기열 상위 K건 API
[fix/seongjin] 위험 점수 비었을 때 500 오류
[exp/seongjin] EXP-12 GraphSAGE 이웃 샘플링 [10,5]
[docs/seongjin] GitHub 컨벤션 정리
```

- 본문은 PR 템플릿(무엇을·왜 / 어떻게 확인 / 한계 / 관련 이슈)을 채워요.
- 이슈가 있으면 `closes #번호`로 연결.
- 실험 PR은 브랜치 · PR 제목 · 슬랙에 **같은 EXP 번호**.

## 3. 브랜치

```text
<종류>/<내용>
```

```text
feat/queue-api
fix/score-null-error
exp/EXP-12-sage-k10
docs/github-convention
```

- 내용은 영어 소문자, 단어는 `-`로 연결. 한글 · 공백은 쓰지 않아요. (EXP 번호만 예외: `EXP-12`)
- 브랜치 앞부분(종류)대로 PR 라벨이 자동으로 붙어요.
- 브랜치 하나에 일 하나. 머지되면 브랜치는 지워요.

## 4. 흐름

```text
main ←  feat/… · fix/… · exp/…   (작업은 늘 main에서 따서 PR로 main에)
```

- 브랜치는 **`main` 하나**만 둬요. `main`에 직접 push 하지 않아요.
- `main` 머지는 PR로, **리뷰 승인 1명** 필요.
- 작업 시작 전 `git pull origin main`, PR 올리기 전에도 한 번 더.

## 5. 커밋 메시지

```text
<종류>: <무엇을 했는지 한글로 한 줄>
```

```text
feat: GET /queue 상위 K건 응답
fix: 위험 점수가 비어 있을 때 500 나던 문제
exp: EXP-12 GraphSAGE 이웃 샘플링 [10,5]
design: 오늘 검토 목록 두 줄 행
```

- 한 커밋에 한 가지. "수정", "update" 같은 말만 쓰지 않아요.
