# 하루릴스: 사진과 일기로 만드는 대학생활 릴스 (바이브코딩대회)

> 대회 주제 **"AI로 다시 쓰는 대학생활"**에 낸 3인 팀 프로젝트입니다 (완료, 2026-11-06). 이 README는 저장소의 코드, 커밋, 테스트만을 근거로 정리했습니다. 참고한 코드·자료의 출처: [CREDITS.md](CREDITS.md)

## 1. 한 줄 요약 + 데모

그날의 사진·동영상과 일기를 올리면, Claude가 편집 플랜(템플릿, 클립 순서, 자막)을 만들고 브라우저가 그대로 720×1280 MP4 릴스를 합성해 달력에 쌓아 줍니다.

- 대회 당시 배포 주소 (현재 동작 여부는 확인하지 않음)
  - 앱: https://haru-reels.vercel.app
  - 서버: https://haru-reels-api.onrender.com (무료 플랜, 15분 미사용 시 잠들어 첫 요청이 최대 1분)
- 시연 영상, 스크린샷: 저장소에 남기지 않았습니다.
- 발표 순서: [docs/planning.md](docs/planning.md) "데모 시나리오"

## 2. 무엇을 만들었나

**한 것**
- 기록 작성 화면 (일기, 스타일 태그, 사진·동영상 업로드)
- 서버: 업로드 저장, SQLite, 월별·단건 조회, 삭제, 백그라운드 릴스 생성 (Claude 호출, 실패하면 스텁)
- AI 편집 플랜: 인스타그램 릴스 5개를 분석한 템플릿 4종(`emotional`·`montage`·`review`·`closeup`) 스펙 [docs/REELS_TEMPLATES.md](docs/REELS_TEMPLATES.md)
- 브라우저 MP4 합성 (WebCodecs + mp4-muxer), 9:16 릴스 플레이어, 달력 홈
- 협업 환경: 브랜치 보호, CODEOWNERS 짝 리뷰, PR 템플릿, CI, Claude Code 커맨드

**하지 않은 것** ([planning.md](docs/planning.md) "하지 않는 것")
- 로그인·회원가입 (데모 사용자 1명 고정), SNS 자동 업로드, 네이티브 앱
- 서버 ffmpeg 렌더링 (무료 서버에서 수 분이 걸려 브라우저 합성으로 대체)
- 전환 효과, BGM

## 3. 기여 경계

| 구성 요소 | 직접 작성 (@k2hop1213) | 가져옴 (출처) | AI 사용 범위 | 팀원 |
|---|---|---|---|---|
| 협업 환경 (`CONTRIBUTING.md`, `.github/`, `.claude/commands/`) | 적용, 대회용 수정 | 팀 내부 자료 github-collab-kit | 커밋 공동 작성 | — |
| 기획, API 계약 ([planning.md](docs/planning.md)) | PM으로 확정 (#4) | — | 커밋 공동 작성 | 전원 논의 |
| app·server 골격, 헬스체크, CI | 작성 (#5) | create-vite `react-ts` 템플릿 | 커밋 공동 작성 | — |
| 9:16 릴스 플레이어 `ReelPlayer.tsx` | 작성 (#11) | — | 커밋 공동 작성 | @songkh1201 이후 v2 수정 |
| 브라우저 MP4 합성 `encodeReel.ts`, `recordReel.ts`, `ReelVideo.tsx`, `ReelVideoMaker.tsx` | 작성 (#27) | [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (MIT) | 커밋 공동 작성 | — |
| 동영상 합성 속도 개선 | 작성 (#41) | — | 커밋 공동 작성 | — |
| 데모 시드, Render 배포, 배포 문서 | 작성 (#13, #26) | — | 커밋 공동 작성 | — |
| 달력 홈, 작성 화면, 생성·재생 연결, 삭제 | — | 디자인 참고 (CREDITS.md) | 커밋 공동 작성 | @sijin2170 |
| 서버 저장·조회, Claude 호출, 편집 플랜 v2, 합성기 템플릿 | — | Anthropic SDK, FastAPI 등 | 커밋 공동 작성 | @songkh1201 |

- 커밋 50개 전부에 Claude 공동 작성 표시가 있습니다. 그중 15개는 작성자 자체가 `Claude`로 기록되어 있고(기록 작성 화면 #10, 업로드 저장 #7, Claude 장면 구성 #8 등), 저장소만으로는 어느 팀원의 세션이었는지 알 수 없습니다.
- 위 "직접 작성"은 제가 이슈를 맡아 PR을 올린 범위입니다. 코드는 AI와 함께 썼습니다.
- 줄 단위로 보면(`git blame`) 제 계정으로 남은 코드는 주로 `app/src/lib/encodeReel.ts`, `recordReel.ts`, `ReelVideo*.tsx`, `ReelPlayer.tsx`, `reelFrame.ts` 일부, `server/tests/test_video.py`입니다.

## 4. 구조와 인터페이스

```
app/ (React + TS + Vite + Tailwind) ──HTTP──▶ server/ (FastAPI, SQLite, 로컬 디스크)
  작성 화면 ─ POST /api/entries (multipart) ─▶ 저장 → 202 → 백그라운드: Claude 편집 플랜 (실패하면 스텁)
  생성 중 화면 ─ GET /api/entries/{id} 폴링 ◀─ plan (v2)
  ReelVideoMaker ─ 편집 플랜대로 프레임 그리기 → WebCodecs 인코딩 → mp4-muxer ─ POST /api/entries/{id}/video
  삭제 ─ DELETE /api/entries/{id}
  달력 홈 ─ GET /api/entries?month=… ─ 썸네일 / 재생
```

| 항목 | 위치 |
|---|---|
| API 계약 | [docs/planning.md](docs/planning.md), `app/src/lib/api.ts`, `app/src/lib/types.ts` |
| 편집 플랜 스키마 (v2) | [docs/REELS_TEMPLATES.md](docs/REELS_TEMPLATES.md) §3, `server/app/reel_plan.py` |
| 서버 테스트 | `server/tests/` (pytest **85개 통과**, 2026-12-20 재실행) |
| 앱 테스트 | `app/src/**/*.test.ts(x)` (Vitest **52개 통과**, 2026-12-20 재실행) |
| CI | `.github/workflows/ci.yml` |

## 5. 평가 방법

해커톤 결과물이라 정량 평가는 하지 않았습니다.

- 기능 확인: 위 자동 테스트와 발표 데모 시나리오
- AI 편집 플랜의 품질(템플릿 선택, 자막)은 평가 기준을 정하지 않았고, 재지 않았습니다.
- 성능 수치는 #41 커밋 메시지에 한 번 적은 것이 전부입니다 (7장).

## 6. 결과

| 항목 | 값 | 근거 |
|---|---|---|
| 서버 테스트 | 85개 통과 | `pytest`, 2026-12-20 재실행 |
| 앱 테스트 | 52개 통과 | `vitest run`, 2026-12-20 재실행 |
| 10.4초 영상의 장면 합성 시간 | 약 2분 → 19초 | `f92048b` 커밋 메시지 (측정 환경·횟수 기록 없음) |
| 배포 | Vercel + Render | 1장 주소, [docs/DEPLOY.md](docs/DEPLOY.md) |

실패 사례와 남은 문제
- v1(`scenes`) 형식으로 만든 기록은 v2 화면에서 열리지 않습니다 (로컬 DB를 지워야 함).
- 무료 서버라 첫 요청이 최대 1분 걸립니다.

## 7. 문제 해결 기록

| 증상 | 원인 | 수정 | 수정 전 | 수정 후 | 근거 |
|---|---|---|---|---|---|
| 동영상 장면 합성이 매우 느림 | 프레임마다 `<video>`를 탐색(seek) | 가까우면 그대로, 1초 이내 앞이면 재생으로 따라가고 뒤·멀리만 탐색. 화면에 없는 `<video>`는 `currentTime`을 직접 확인 | 약 2분 (10.4초 영상) | 19초 | `f92048b` (#41) |
| 업로드 파일로 stored XSS 가능 | 확장자 허용 목록이 없음 | 허용 목록 고정, `nosniff`, 재시작 시 processing 복구, 덮어쓰기 원자화 | — | — | `f2cc356` (#7) |
| Windows에서 `pip install` 실패 | `requirements.txt` 한글 주석 (cp949) | 한글 주석 제거 | 설치 실패 | 설치됨 | `76cd8fb` (#25) |
| 같은 사진이 이어지면 1초마다 확대가 리셋됨 | 연속된 같은 사진을 컷마다 나눔 | 하나의 긴 컷으로 합침 | — | — | `38f9f38` |
| 합쳐진 구간이 영상보다 길면 마지막 프레임에 멈춤 | 영상 길이를 넘는 구간 처리 없음 | 반복 재생 | — | — | `31fd151` (#40 리뷰) |

속도 개선 외에는 수정 전후를 수치로 재지 않았습니다.

## 8. 한계와 미검증 항목

- AI 편집 플랜의 품질은 평가하지 않았습니다.
- 합성 속도 수치는 한 번 잰 값이고, 기기·브라우저 조건을 기록하지 않았습니다.
- 브라우저 합성은 WebCodecs를 지원하는 브라우저에서만 됩니다. 지원 범위는 시험하지 않았습니다.
- 배포 주소가 지금도 동작하는지 확인하지 않았습니다.
- `Claude`가 작성자로 기록된 커밋 15개의 담당 팀원은 저장소에서 확인되지 않습니다.

## 9. 재현 방법

준비물: Node.js 24 LTS 이상, Python 3.13 이상

```bash
git clone https://github.com/k2hop1213/vibe-coding-contest.git
cd vibe-coding-contest
cp .env.example server/.env    # Claude 키를 비워 두면 AI 없이 스텁으로 릴스 생성
```

```bash
# 서버 (터미널 1)
cd server
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements-dev.txt   # macOS/Linux: .venv/bin/python
.venv/Scripts/python -m uvicorn app.main:app --reload         # http://localhost:8000/api/health → {"ok":true}
.venv/Scripts/python -m pytest                                # 85 passed
```

```bash
# 앱 (터미널 2)
cd app
npm ci
npm run dev        # http://localhost:5173
npx vitest run     # 52 passed
```

- Claude를 쓰려면 `server/.env`에 학교 BAZE 게이트웨이(`ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`) 또는 `ANTHROPIC_API_KEY`를 넣습니다. 기본 모델은 `claude-opus-5-5`입니다.
- v1 형식 기록이 남아 있으면 서버를 끄고 `server/haru.db`와 `server/media/`를 지운 뒤 다시 시작하세요.
- 배포 방법: [docs/DEPLOY.md](docs/DEPLOY.md)

---

## 부록: 팀 협업 방식

| 역할 | GitHub |
|---|---|
| PM & Infra | [@k2hop1213](https://github.com/k2hop1213) |
| Frontend | [@sijin2170](https://github.com/sijin2170) |
| Backend · AI | [@songkh1201](https://github.com/songkh1201) |

- 협업 규칙: [CONTRIBUTING.md](CONTRIBUTING.md). `feat/* → main` PR, 짝 리뷰어 1명 승인 + CI
- Claude Code 커맨드: `/kickoff`(주제 발표 직후), `/catchup`(라운드 시작), `/task <이슈>`, `/review <PR>`. 사용 요령은 [docs/PROMPTING.md](docs/PROMPTING.md)

```
app/      프론트엔드 (React + TypeScript + Vite + Tailwind)
server/   백엔드 · AI (FastAPI), tests/ 는 pytest
docs/     기획(planning.md), 릴스 템플릿 스펙, 배포, 참고 문서
```
