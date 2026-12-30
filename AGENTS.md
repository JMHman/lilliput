<!-- 변경 의도: Codex 리뷰 피드백을 반영해 승인 전후 라벨 분리 및 추가 푸시 시 재검토 초기화 규칙을 명확화 -->
# Repository Guidelines

## 언어 & 스타일 지침
- 문서, 이슈, PR 설명, 리뷰 코멘트의 **기본 언어는 한국어**로 한다.
- 코드 주석은 간결한 한국어를 기본으로 하되, 공개 라이브러리/오픈소스에 기여하는 코드는 영어 주석을 허용한다.
- 자동 생성 텍스트(변경 계획, 리뷰 리포트 등)도 한국어를 우선 사용한다. 필요한 경우 마지막에 영어 한 줄 요약을 덧붙인다.

## AI 공통 작업 규칙 (Codex & Gemini)
- 제안/리포트/변경 설명을 **한국어**로 출력한다.
- 파일 생성/수정 시, 헤더 주석에 변경 의도를 한 줄 한국어로 덧붙인다.
- 위험 작업(DB 마이그레이션 수정, 삭제 명령, 배포 스크립트 변경)은 **반드시 승인 요청** 단계로 남긴다.
- 기존 기능과 사용자 데이터를 존중하며, 요청받지 않은 기능은 임의로 변경하지 않는다.

---

# Lilliput 프로젝트 AI 협업 및 GitHub 운영 규칙

앞으로 Lilliput 프로젝트는 **Codex**와 **Gemini**가 공동으로 개발하고, GitHub Pull Request를 공용 창구로 삼아 상호 코드 리뷰를 진행하는 방식으로 운영한다.

## 1. 브랜치 운영 규칙 (GitHub Flow)
- `main`: 실제 운영 및 Netlify 배포 브랜치 (직접 커밋 금지)
- `Codex/<작업명>`: Codex 작업 브랜치 (예: `Codex/guide-wifi`)
- `Gemini/<작업명>`: Gemini 작업 브랜치 (예: `Gemini/pastel-kids-redesign`)
- 신규 작업은 항상 최신 `main`에서 브랜치를 생성한다.

## 2. 개발 및 배포 절차
1. 최신 `main` 동기화
2. 작업 주체에 맞는 브랜치 생성 (`Codex/...` 또는 `Gemini/...`)
3. 코드 작성 및 자체 검증
4. 커밋 및 원격 저장소 푸시
5. Pull Request 생성 (`.github/pull_request_template.md` 양식 사용) 및 라벨 부착 (`by:codex` 또는 `by:gemini`, `needs:review`)
6. GitHub Actions 자동 검사 통과 확인
7. 상대 AI의 교차 코드 리뷰 (사용자는 복사·붙여넣기 없이 PR 번호만 전달)
8. `[필수 수정]` 발견 시 `needs:fix` 라벨로 전환 → 작성 AI가 수정 커밋 추가 푸시 후 `needs:review`로 되돌려 재검토
9. 교차 리뷰 통과 시 `needs:review`·`needs:fix`를 제거하고 **`needs:approval`**(사용자 최종 승인 대기) 라벨 부착, **Netlify Deploy Preview**에서 사용자 모바일·태블릿 실화면 확인
10. 사용자가 **현재 최신 커밋에 대해 명시적으로 최종 승인**한 뒤에만 `needs:approval`을 제거하고 **`ready:merge`** 라벨 부착 및 체크리스트의 `사용자 최종 배포 승인` 체크
11. `main`에 **Squash and merge** 병합 및 Netlify 자동 배포
12. 운영 사이트 정상 반영 확인

## 3. 상호 리뷰 및 핸드오프 규칙
- **Gemini 작업물은 Codex가 리뷰**하고, **Codex 작업물은 Gemini가 리뷰**한다.
- **작성 AI**가 코드 수정과(사용자 승인 후) 최종 병합을 담당한다.
- **리뷰 AI는 원본 브랜치의 코드를 임의로 수정하지 않는다.**
- **사용자 승인 없이 `main`에 병합하지 않는다.**
- **리뷰 중 `force-push`(`rebase`) 금지**: 재검토 시 변경 추적이 깨지지 않도록 피드백 반영은 항상 새 커밋으로 추가 푸시하고, 최종 `main` 병합 시에만 `Squash and merge`를 사용한다.
- **추가 푸시 시 라벨·승인 초기화**: `needs:approval` 또는 `ready:merge` 상태 이후라도 브랜치에 새 커밋이 푸시되면, 기존 `needs:approval`·`ready:merge` 라벨과 PR 본문의 상대 AI 검토 완료 및 사용자 최종 배포 승인 체크를 모두 해제하고 `needs:review`로 되돌린 뒤 최신 커밋 기준으로 재검토한다.
- **교차 리뷰 라운드 제한**: 사소한 스타일 논쟁을 방지하기 위해 교차 리뷰는 최대 2라운드까지 진행하고, 이견이 남으면 근거를 정리해 사용자 판단을 요청한다.
- **무복사(No-copy-paste) 핸드오프**: 두 AI는 GitHub PR 본문과 댓글을 공용 게시판으로 사용한다. 사용자는 상대 AI에게 *"PR #OO 확인하고 리뷰 댓글 남겨줘"* 또는 *"PR #OO에 달린 리뷰 반영해줘"*처럼 PR 번호만 안내한다.

## 4. Pull Request 리뷰 댓글 형식 및 라벨
두 AI가 동일한 GitHub 계정을 사용하므로 GitHub의 기본 `Approve` 기능 대신 **PR 댓글 헤더와 라벨, 체크리스트**를 활용한다.

### 라벨 규칙
- 작성 주체: `by:codex`, `by:gemini`
- 진행 상태:
  - `needs:review`: 상대 AI 교차 리뷰 대기 중 (초기 PR 생성 및 추가 커밋 푸시 시)
  - `needs:fix`: 교차 리뷰에서 `[필수 수정]`이 발견되어 수정 반영 필요
  - `needs:approval`: 교차 리뷰 통과 완료 · 사용자 최종 승인 대기 중
  - `ready:merge`: 사용자가 현재 최신 커밋에 대해 명시적으로 최종 승인 완료 · `main` 병합 가능

### 리뷰 댓글 필수 형식
```markdown
[Codex Review] 또는 [Gemini Review]

- 검토 대상 커밋: <7자리 커밋 해시>
- 검토 결과: 통과 / 조건부 통과 / 수정 필요
- [필수 수정] 발견된 문제 (버그·기능 깨짐·모바일 오류·보안):
  - 없음 (또는 구체적 항목)
- [선택 제안] 개선 권고 사항 (비차단 참고 의견):
  - 없음 (또는 구체적 항목)
- 병합 가능 여부: 가능 / 수정 후 재검토 필요
```
- 검토 후 코드가 변경되면 최신 커밋 해시 기준으로 재검토 댓글을 남긴다.

## 5. PR 공통 체크리스트
- [ ] Codex 검토 완료
- [ ] Gemini 검토 완료
- [ ] GitHub Actions 통과
- [ ] Netlify Deploy Preview 확인
- [ ] 모바일 화면 확인
- [ ] 태블릿 화면 확인
- [ ] 다국어 정상 작동
- [ ] 기존 기능 이상 없음
- [ ] 사용자 최종 배포 승인

*(해당하지 않는 항목은 `N/A`로 표시한다.)*

## 6. 공통 원칙
- 상대 AI의 의견은 기술적으로 검토한 후 반영한다.
- 이견이 있는 경우 근거를 제시하고 사용자에게 판단을 요청한다.
- 커밋, PR, 리뷰 설명은 한국어를 기본으로 한다.

---

## Project Structure & Module Organization
- `src/` hosts the React client; keep shared UI in `src/components/`, route views in `src/pages/`, and data helpers in `src/data/`.
- `public/` stores static assets served by Vite; update favicons or manifests here.
- `backend/app/` contains the FastAPI service (routers, models, CRUD logic); place new endpoints in `backend/app/routers/` with matching schemas in `backend/app/schemas.py`.
- Alembic migration scripts live in `backend/backend/migrations/`; builds from `npm run build:admin` land in `backend/static/admin/` for the API to serve.

## Build, Test, and Development Commands
- `npm run dev` launches Vite on http://localhost:5173 with hot reloading; reinstall dependencies with `npm install` when packages change.
- `npm run build:admin` emits the admin bundle into `backend/static/admin/` and `npm run preview` serves the production build for smoke checks.
- `poetry install` installs backend dependencies; `poetry run uvicorn backend.app.main:app --reload` starts the API.
- `docker compose -f backend/docker-compose.yml up -d db` boots Postgres; run `poetry run alembic upgrade head` to apply migrations.

## Coding Style & Naming Conventions
- Frontend linting follows `eslint.config.js` (ESLint recommended + React hooks); keep 2-space indentation, semicolons optional, React components in PascalCase (`WaitingList.jsx`), and hooks/callbacks camelCase.
- Python modules follow PEP 8 with type hints, `snake_case` functions, and SQLAlchemy models in PascalCase; reuse `backend/app/store.py` or `crud.py` for database access.
- Migration filenames follow `<revision>_<slug>.py`; ensure upgrades and downgrades remain idempotent and reversible.

## Testing Guidelines
- Add backend tests under `backend/tests/` with `pytest` and FastAPI's `TestClient`; run via `poetry run pytest` and add the dependency to `pyproject.toml` if it is not yet listed.
- Frontend component tests belong in `src/__tests__/` using Vitest + React Testing Library; add Vitest as a dev dependency and execute with `npx vitest run --coverage`.
- Prefer fixtures representing waiting-room scenarios and favor in-memory databases (`DATABASE_URL=sqlite://`) to isolate tests from the Postgres container.

## Commit & Pull Request Guidelines
- Keep commits small, imperative, and lower-case (e.g., `feat: add waiting queue filter`); the existing history favors concise summaries.
- Reference related issues, call out schema or migration changes, and note manual steps such as `npm run build:admin`.
- PRs need a short narrative, testing notes, screenshots or recordings for UI tweaks, and confirmation that migrations ran successfully.

## Environment & Configuration
- Create `backend/.env` with `DATABASE_URL=postgresql+psycopg://lilliput:lilliput_pw@localhost:5432/lilliput`; keep secrets out of version control.
- When adding configuration keys, document them in the PR and update `backend/app/database.py` or related loaders as needed.
