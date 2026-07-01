# 바이브코딩 용어·통역 사전 — GitHub Pages 배포

> 더루멘(The Rumen) AI교육 · 비개발자를 위한 용어·통역 사전
> 코딩을 몰라도 AI로 만드는 시대. 낯선 개발 용어와 AI의 대답을 쉬운 우리말로 풀어 드립니다.

외부 서버·빌드가 전혀 필요 없는 **정적 사이트(HTML 한 장)** 입니다. 그대로 GitHub Pages에 올리면 됩니다.

---

## 📁 폴더 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 사전 본체 (진입점). 이 파일 하나에 모든 것이 들어 있습니다. |
| `og.png` | 카카오톡·SNS 공유 시 뜨는 미리보기 이미지 (1200×630) |
| `404.html` | 잘못된 주소로 들어왔을 때 보여줄 안내 페이지 |
| `.nojekyll` | GitHub Pages의 Jekyll 처리를 끄는 빈 파일 (그대로 두세요) |
| `.github/workflows/deploy.yml` | (선택) push하면 자동 배포되는 GitHub Actions 설정 |

---

## 🚀 배포 방법 A — 브랜치 배포 (가장 쉬움, 추천)

1. GitHub에서 새 저장소(repository)를 만듭니다. 예: `rumen-dictionary`
2. 이 폴더의 **모든 파일**을 저장소에 올립니다.
   - 웹에서: 저장소 → **Add file → Upload files** → 파일 드래그 → **Commit**
   - (`.nojekyll`, `.github` 폴더까지 함께 올리세요)
3. 저장소 상단 **Settings → Pages** 이동
4. **Build and deployment → Source**를 **`Deploy from a branch`** 로 선택
5. Branch를 **`main`** / 폴더 **`/ (root)`** 로 지정하고 **Save**
6. 1~2분 뒤 아래 주소로 접속하면 사전이 뜹니다:

   ```
   https://<깃허브사용자명>.github.io/<저장소명>/
   ```

---

## ⚙️ 배포 방법 B — GitHub Actions (자동 배포)

`main` 브랜치에 파일을 push할 때마다 자동으로 다시 배포되게 하려면:

1. 파일을 올릴 때 `.github/workflows/deploy.yml` 도 함께 올립니다. (이미 포함되어 있음)
2. **Settings → Pages → Source**를 **`GitHub Actions`** 로 선택
3. 이후 `main`에 push할 때마다 **Actions** 탭에서 자동 배포가 진행됩니다.

> 방법 A와 B 중 **하나만** 쓰면 됩니다. 처음이라면 방법 A가 간단합니다.

---

## 🖼 공유 미리보기(OG 이미지) 안내

카카오톡·페이스북 등에서 링크를 공유하면 `og.png` 가 미리보기로 뜹니다.
대부분 상대경로로도 잘 뜨지만, **가장 안정적으로 표시하려면** 배포 주소가 정해진 뒤
`index.html` 의 아래 두 줄을 **절대 URL**로 바꿔 주세요.

```html
<meta property="og:image" content="og.png">
<meta name="twitter:image" content="og.png">
```
↓ 예시 (본인 주소로 교체)
```html
<meta property="og:image" content="https://<사용자명>.github.io/<저장소명>/og.png">
<meta name="twitter:image" content="https://<사용자명>.github.io/<저장소명>/og.png">
```

> 카카오톡은 미리보기를 캐시합니다. 바꿔도 안 바뀌면 **카카오 디벨로퍼스의 캐시 초기화** 또는 URL 뒤에 `?v=2` 를 붙여 확인하세요.

---

## 🌐 (선택) 커스텀 도메인 연결

`dict.therumen.kr` 같은 도메인을 쓰려면:

1. 저장소 루트에 `CNAME` 파일을 만들고 한 줄에 도메인만 적습니다. 예: `dict.therumen.kr`
2. 도메인 관리자(가비아 등)에서 **CNAME 레코드**를 `<사용자명>.github.io` 로 연결합니다.
3. **Settings → Pages → Custom domain** 에 도메인을 입력하고 **Enforce HTTPS** 체크.

---

## 💻 로컬에서 미리 보기

- 가장 간단: `index.html` 을 브라우저로 그냥 열기 (더블클릭)
- 정식 확인(권장): 폴더에서 아래 실행 후 `http://localhost:8000` 접속
  ```bash
  python -m http.server 8000
  ```

---

## ✅ 배포 후 점검 체크리스트

- [ ] 첫 화면(히어로)과 통역 다이어그램이 정상 표시되는가
- [ ] 분야 4갈래 → 세부 분야 필터가 작동하는가
- [ ] 용어 카드 클릭 시 상세 패널이 열리는가 (모바일은 하단 시트)
- [ ] 검색(⌘K / 화면 상단 🔍)이 작동하는가
- [ ] 모바일에서 가로 스크롤 없이 잘 보이는가
- [ ] 링크 공유 시 `og.png` 미리보기가 뜨는가

---

더루멘 The Rumen · 대전 기반 AI·교육 콘텐츠 · therumen.kr
