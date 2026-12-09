# CLAUDE.md — papascompany-homepage

파파스컴퍼니 회사 홈페이지(운영 중). 정적 `index.html` 1장 + `/admin` 랜딩관리 CMS + Vercel Function 1개.

## 좌표

| | 값 |
|---|---|
| GitHub | `papascompany/papascompany-homepage` (**public**) · 기본 브랜치 `main` |
| 운영 | https://papascompany.co.kr · https://papascompany-homepage.vercel.app |
| 배포 | `main` push → Vercel 자동 Production 배포(Vercel 설정: Framework 'Other' · Root `.` · Production Branch `main` · 빌드 없음 — 저장소 루트를 그대로 서빙) |

⚠️ `README.md` 의 "master 브랜치 push" 는 낡았다 — 실제 기본 브랜치와 `api/publish.js` 의 `GH_BRANCH` 기본값은 `main`.

## 명령

```bash
python3 -m http.server 8000   # 로컬 미리보기(README) — /api/publish 는 동작하지 않는다
npm run extract               # scripts/extract.js — CMS 부트스트랩용(아래 주의)
```

## 구조

- `index.html` — 페이지 본체. 편집 가능 요소에 `data-k`(innerHTML) · `data-src-k`(img src) · `data-href-k`(a href) 속성이 붙어 있다.
- `content.json` — CMS 값 · `content.meta.json` — 키별 그룹·라벨·타입(관리 화면 스키마).
- `admin/index.html` — 랜딩관리 화면. 이미지를 브라우저에서 webp(최대 1280px)로 줄여 함께 보낸다.
- `api/publish.js` — 저장 엔드포인트. `lib/bake.js` 로 content 를 `index.html` 에 굽고, GitHub API 로 `index.html`·`content.json`·`img/*` 를 **`main` 에 직접 커밋**(`chore(cms): 랜딩 콘텐츠 업데이트…`) → Vercel 재배포.
- env(Vercel, 이름만): `ADMIN_PASSWORD` · `GITHUB_TOKEN` — **Production 에만** 있다(Preview·로컬에서 /api/publish 가 500 인 것은 정상). 선택 `GH_OWNER`/`GH_REPO`/`GH_BRANCH`(기본값 papascompany/papascompany-homepage/main). publish 는 어느 환경에서 불려도 `GH_BRANCH` 에 커밋하므로 Preview·Development 에 이 env 를 추가하지 않는다.
- 헤더·캐시 정책은 `vercel.json`(`content*.json` no-store, `/admin` noindex).

## 주의 (이 저장소 고유)

- **CMS 가 원격 `main` 에 직접 커밋한다** — 작업 전 `git fetch` 로 `chore(cms)` 커밋을 받고 시작한다. 로컬이 뒤처진 채 push 하면 거부되거나 CMS 편집분과 충돌한다.
- **`data-k` 계열 요소의 문구·이미지·링크를 `index.html` 에서만 고치면 다음 CMS 저장 때 `content.json` 값으로 덮인다**(`lib/bake.js` 가 content 에 있는 키를 전부 다시 쓴다). 같은 키를 `content.json` 에도 반영한다.
- `data-k`·`data-src-k`·`data-href-k` 속성과 `<style id="cms-theme">` 를 지우거나 이름을 바꾸지 않는다 — CMS 편집 연결이 끊긴다. 새 편집 요소는 `scripts/extract.js` 의 섹션 규칙과 `content.meta.json` 을 함께 맞춘다.
- **관리 화면은 로그인할 때 배포본의 `content.json` 을 한 번 받아 두었다가, 저장할 때 그 전체로 `content.json` 을 덮고 `index.html` 에 굽는다**(`admin/index.html` `load()` → `api/publish.js`) — `content.json` 을 고쳐 push 한 뒤에는 새 Production 배포가 반영된 것을 확인하고, 운영자에게 /admin 을 새로고침한 다음 저장하라고 알린다. 미리 열어 둔 탭에서 저장하면 그 수정이 원복된다.
- 루트에 `public/` 디렉터리를 만들거나 package.json 에 `build`·`vercel-build` 스크립트를 넣지 않는다 — Framework 'Other' 는 `public/` 이 있으면 그 안만 배포하고, 그 스크립트들은 배포 때 실행한다.
- `npm run extract` 는 `index.html`·`content.json`·`content.meta.json` 을 통째로 다시 쓰고 `theme.*` 를 `themeDefaults` 값으로 되돌린다 — 실행 전 diff 대상과 이유를 확인한다.
- 공개 저장소다 — 커밋되는 `content.json`·`img/`·`index.html` 에 비공개 정보를 넣지 않는다.
- 상태·인계 파일은 아직 없다(진행 기록은 `git log`).
