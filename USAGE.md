# SilverGuardWeb 사용 안내 (USAGE)

이 문서는 SilverGuardWeb 저장소를 처음 접하는 개발자와 AI 어시스턴트를
위한 사용 가이드입니다. 현재 저장소는 초기화만 된 상태이며, 본 문서는
(1) 저장소를 어떻게 다뤄야 하는지, (2) Claude Code CLI 를 이 저장소에서
어떻게 쓰는지, (3) `CLAUDE.md` 가 어떤 역할을 하는지 설명합니다.

---

## 1. 저장소 현재 상태

| 항목 | 값 |
|------|-----|
| 저장소 | `macquarter/silverguardweb` |
| 기본 브랜치 | `main` |
| 포함 파일 | `CLAUDE.md`, `USAGE.md` (이 문서) |
| 기술 스택 | 아직 결정되지 않음 (TBD) |

아직 프레임워크, 언어, 빌드 도구가 선택되지 않았기 때문에 `npm install`,
`dev server` 같은 일반적인 명령은 **존재하지 않습니다**. 실제 코드와
의존성은 이후 커밋에서 추가됩니다.

---

## 2. Claude Code CLI 사용법

[Claude Code](https://claude.ai/code) 는 터미널에서 Claude 에게
코드 작업을 맡길 수 있는 공식 CLI 입니다. 이 저장소에서 사용하는
기본 흐름은 다음과 같습니다.

### 2.1 설치 및 실행

```bash
# (설치는 한 번만)
npm install -g @anthropic-ai/claude-code

# 저장소 루트에서 실행
cd silverguardweb
claude
```

실행하면 대화형 세션이 열리고, 자연어로 작업을 지시할 수 있습니다.

### 2.2 자주 쓰는 슬래시 명령

| 명령 | 용도 |
|------|------|
| `/help` | 도움말과 사용 가능한 명령 목록 확인 |
| `/commit` | 현재 변경 사항을 커밋 메시지와 함께 기록 |
| `/review-pr` | 지정한 PR 을 검토 |
| `/fast` | 더 빠른 응답 모드로 전환 / 해제 |
| `/clear` | 현재 대화 컨텍스트 초기화 |

### 2.3 작업 패턴

1. **읽기 먼저** — 수정 전에 관련 파일을 확인하도록 지시합니다.
   > "src/app.ts 를 읽고 로그인 핸들러 구조를 설명해줘"
2. **작은 단위로 요청** — 한 번에 하나의 관심사만 다루면 리뷰가 쉽습니다.
3. **테스트로 검증** — 테스트/타입체크/린트를 돌려 확인합니다.
4. **커밋은 명시적으로** — Claude 는 `명시적 요청이 있을 때만` 커밋합니다.
   `/commit` 으로 명확히 지시하세요.

### 2.4 브랜치 규칙

- 모든 변경 사항은 **feature 브랜치** 에서 작업합니다. `main` 에 직접
  푸시하지 않습니다.
- Claude 가 자동 생성한 작업은 `claude/<주제>-<해시>` 형태의 브랜치를
  사용합니다. 예: `claude/add-usage-docs-1SIYl`.
- 푸시는 `git push -u origin <branch>` 를 사용합니다.

### 2.5 하지 말아야 할 것

- `.env`, API 키, 자격 증명 커밋 금지.
- `git push --force` 를 `main` 에 사용 금지.
- `git commit --no-verify` 등 훅 우회 금지 (사용자가 명시적으로 허락한
  경우 제외).
- 요청하지 않은 대규모 리팩터링 금지.

---

## 3. `CLAUDE.md` 활용법

`CLAUDE.md` 는 이 저장소에서 작동하는 AI 어시스턴트(Claude Code, Copilot
등)가 참고하는 **프로젝트별 지침 파일** 입니다. 사람이 읽는 README 와는
역할이 다릅니다.

### 3.1 어떤 역할을 하는가

- 저장소 루트에 있는 `CLAUDE.md` 는 Claude Code 세션이 시작될 때
  자동으로 컨텍스트에 포함됩니다.
- 기술 스택, 디렉토리 구조, 개발 명령, 코딩 컨벤션, AI 가이드라인을
  한 곳에 모아둡니다.
- 이 파일에 적힌 지시사항은 Claude 의 기본 동작보다 **우선 적용** 됩니다.

### 3.2 언제 수정해야 하는가

다음 변경이 생기면 반드시 `CLAUDE.md` 도 함께 업데이트합니다.

- 새로운 프레임워크/라이브러리 채택 (예: Next.js, Vite, Prisma 등)
- 패키지 매니저 결정 (`npm` / `pnpm` / `yarn` / `bun`)
- 린터, 포매터, 테스트 러너 추가
- 디렉토리 구조 변경
- 코딩 컨벤션 확정 (네이밍, 파일 배치, 커밋 메시지 규칙 등)
- 배포 파이프라인 및 환경 변수

### 3.3 작성 팁

- **짧고 명확하게**: 긴 산문보다는 목록, 표, 명령어 예시가 효과적입니다.
- **현재 상태만 적기**: 미래 계획은 이슈 트래커에 남기고, `CLAUDE.md`
  에는 지금 적용 중인 규칙만 둡니다.
- **금지 사항 명시**: "하지 말 것" 을 분명히 써두면 AI 가 실수할 확률이
  줄어듭니다.

---

## 4. 일반 개발자의 시작 방법

```bash
# 1) 클론
git clone https://github.com/macquarter/silverguardweb.git
cd silverguardweb

# 2) 브랜치 만들기 (main 에서 직접 작업하지 않음)
git checkout -b feature/<짧은-설명>

# 3) 변경 후 상태 확인
git status
git diff

# 4) 커밋 & 푸시
git add <변경한-파일>
git commit -m "feat: <요약>"
git push -u origin feature/<짧은-설명>
```

프로젝트의 실제 빌드/테스트 명령은 기술 스택이 결정되는 대로
`CLAUDE.md` 의 *Common Commands* 표와 본 문서의 섹션에 함께
추가됩니다.

---

## 5. 피드백

- 이 문서에 누락된 내용이 있거나 잘못된 부분을 발견하면 PR 또는 이슈로
  알려주세요.
- Claude Code 자체에 대한 피드백은
  <https://github.com/anthropics/claude-code/issues> 에 등록할 수 있습니다.
