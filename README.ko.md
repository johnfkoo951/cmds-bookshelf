# CMDS Bookshelf

[🇬🇧 English](README.md) | 🇰🇷 한국어

> [!IMPORTANT]
> **CMDS Bookshelf는 [CMDS Bases](https://github.com/johnfkoo951/cmds-bases)가 되었습니다.** 보기가 여럿이 되어 이름을 넓혔습니다. [커뮤니티 페이지](https://community.obsidian.md/plugins/cmds-bases)에서 CMDS Bases를 설치하면 처음 켤 때 설정을 가져오고, 이미 만든 Base는 그대로 열립니다. 이 저장소는 더 업데이트하지 않습니다.

옵시디언의 책 노트를 실제 책등과 실제 크기(mm)로 꽂은 책장입니다. 옵시디언 안에서도, 웹에서도 봅니다.

![옵시디언에서 책 노트를 책등으로 꽂아 본 화면](docs/obsidian-shelf.jpg)

## 들어 있는 것

| 부분 | 폴더 | 하는 일 |
|---|---|---|
| 클리퍼 템플릿 | `templates/` | 예스24 책 페이지를 속성으로 읽는 Obsidian Web Clipper 템플릿. 크기, 쪽수, 제본, 표지, 책등 사진까지 가져옵니다. 교보문고 템플릿은 참고용으로 함께 둡니다 |
| 옵시디언 플러그인 | `src/` | Base에 **책장** 보기를 더하고, 책장을 웹에 올립니다 |
| 웹사이트 | `web/` | 올린 책장. 주제, 키워드, 추천인, 별점 등으로 거르고, 책을 꺼내 보고, 의견을 남깁니다 |
| 함께 쓰는 코드 | `core/` | 노트 읽기, 크기, 색, 거르기, 책등 모양 |
| 데이터베이스 | `supabase/` | 책장, 의견, 신고, 올리기 열쇠를 담은 SQL 한 벌 |

## 책장

- 노트에 책등 사진(`spine_url`)이 있으면 그 사진을 씁니다. 없으면 표지에서 고른 색에 제목을 얹습니다.
- 가로, 세로, 두께는 `bookWidth`, `bookHeight`, `bookThickness`(mm)에서 읽습니다. 책등 사진이 있으면 사진의 비율 그대로 그립니다. 서점에 적힌 두께는 어림한 값이 많기 때문입니다. 사진도 두께도 없으면 쪽수로 짐작하고, 짐작했다고 표시합니다.
- 책을 누르면 책등에서 표지로 돌며 나옵니다. 옆에 치수가 그려지고, 끌면 돌아갑니다.
- 정렬, 그룹, 필터는 Base의 것을 그대로 씁니다. 정렬을 정하지 않으면 주제, 저자, 키 순서로 꽂습니다.

## 플러그인 설치

[커뮤니티 페이지](https://community.obsidian.md/plugins/cmds-bookshelf)에서 **Add to Obsidian**을 누르거나, 설정 → 커뮤니티 플러그인 → 탐색에서 "CMDS Bookshelf"를 찾아 설치합니다. 직접 넣으려면 릴리스에서 `main.js`, `manifest.json`, `styles.css`를 받아 `.obsidian/plugins/cmds-bookshelf/`에 넣고, **설치된 플러그인** 옆 새로고침 단추를 누른 뒤 켭니다. 켜기 전에는 이 보기를 쓰는 Base에 `Unknown view type: cmds-bookshelf`라고 나옵니다. 옵시디언 1.11.4 이상이 필요합니다.

## 볼트 밖으로 나가는 것

**이 책장을 웹에 올리기**를 실행하기 전에는 아무것도 나가지 않습니다. 올리면 제목, 저자, 출판사, 크기, 쪽수, 분류, 키워드, 태그, 읽은 상태, 별점, `myComment` 속성, 그림 주소가 나가고, 켜 두었다면 요약도 나갑니다. 노트 본문, 출판사 책소개, 목차, 책 속 문장은 보내지 않습니다. `private: true`인 노트는 건너뜁니다. 추천한 사람의 이름은 직접 켜야 나갑니다. 올리기 열쇠는 옵시디언의 비밀 저장소에 둡니다.

## 네트워크 사용과 계정

- **그림.** 책장 보기는 노트에 적힌 주소(`cover_url`, `spine_url`)에서 표지와 책등 그림을 불러옵니다. 보통 `image.yes24.com` 같은 서점 주소입니다. 처음 보는 그림은 색과 비율을 읽어 플러그인의 데이터 파일에 적어 둡니다.
- **올리기(선택).** **이 책장을 웹에 올리기** 명령만 밖으로 정보를 보내고, 설정에 적힌 웹사이트로만 보냅니다. 바꾸지 않으면 `https://books.cmdspace.work`입니다. 올리려면 그곳의 무료 계정(Google 로그인)과 내 페이지에서 만든 열쇠가 필요합니다. 책장을 보기만 할 때는 계정이 필요 없습니다. 웹사이트가 무엇을 얼마나 보관하는지는 [개인정보 안내](https://books.cmdspace.work/privacy)에 있습니다.
- 추적, 광고, 결제가 없습니다. 플러그인은 볼트 안의 노트만 읽습니다.

## 개발

```bash
npm install
npm test
npm run build
```

데이터베이스는 다른 서비스와 Supabase 프로젝트 하나를 나눠 쓰도록 만들었습니다. 표는 전용 스키마에 있고, 함수 이름은 모두 `bookshelf_`로 시작하고, `auth.users`에는 아무것도 달지 않습니다. 웹사이트는 실제 SQL을 이 컴퓨터 안의 Postgres에서 돌리는 Supabase 대역으로 시험합니다.

```bash
cd web
npm install
node dev/supabase-local.mjs 54399
```

```bash
cd web
cp .env.example .env.local
npm run build
npm start
node dev/check.cjs
```

대역을 쓸 때는 `.env.local`에 `NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54399`와 `NEXT_PUBLIC_LOGIN=google,email`을 적습니다.

## 라이선스

코드는 [MIT](LICENSE)입니다. 책 표지와 책등 사진의 권리는 각 출판사에 있습니다. 이 저장소에는 화면 캡처 안에만 보이고, 플러그인과 웹사이트는 서점에서 불러옵니다.

Yohan Koo (CMDSPACE), https://cmdspace.work
