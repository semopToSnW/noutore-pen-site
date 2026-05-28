# のうトレぺん — Public Site (GitHub Pages)

이 폴더는 Google Play 등록에 필요한 **공개 URL** (개인정보 처리방침)을 호스팅하기 위한 정적 사이트입니다. GitHub Pages로 배포합니다.

## 📂 구성

```
site/
├── _config.yml             Jekyll 설정 (사이트 제목, 언어, 테마)
├── _layouts/default.html   공통 레이아웃 (헤더 / 푸터 / 스타일)
├── assets/
│   ├── style.css           앱 톤과 동일한 색감
│   └── icon.png            펜쨩 아이콘 (배포 시 자동 복사)
├── index.md                루트 페이지 (3개 언어로 분기)
├── ja/privacy.md           일본어 개인정보 처리방침
├── ko/privacy.md           한국어
├── en/privacy.md           영어
└── 404.html                존재하지 않는 페이지 처리
```

## 🚀 배포 방법 (5분)

### 1) 새 GitHub repo 생성 (한 번만)

GitHub 웹에서:
- repo 이름 권장: `noutore-pen-site` (어떤 이름이어도 됨)
- **Public** 으로 생성
- README, .gitignore, 라이선스는 일단 빈 채로

### 2) 이 `site/` 폴더 내용을 새 repo로 푸시

```powershell
# 새 repo를 site 폴더 위치에서 직접 초기화
cd C:\Users\semop\Documents\dev\noutore-pen\site
git init
git add .
git commit -m "feat: initial public site"
git branch -M main
git remote add origin https://github.com/<USER>/noutore-pen-site.git
git push -u origin main
```

> 또는 본 메인 repo에 합쳐서 GitHub Pages 소스를 `/site` 디렉터리로 지정해도 됩니다 (3) 참고.

### 3) GitHub Pages 활성화

repo → **Settings → Pages**

- **Source**: `Deploy from a branch`
- **Branch**: `main` / Folder: `/ (root)` (별도 repo로 분리한 경우) 또는 `/site` (한 repo로 같이 둔 경우)
- Save

1~2분 후 배포 URL이 표시됩니다:

```
https://<USER>.github.io/<REPO>/
```

### 4) Play Console에 입력할 URL

- 일본어: `https://<USER>.github.io/<REPO>/ja/privacy.html`
- 한국어: `https://<USER>.github.io/<REPO>/ko/privacy.html`
- 영어:   `https://<USER>.github.io/<REPO>/en/privacy.html`

> 마크다운 파일이 `.html`로 자동 변환됩니다 (Jekyll).

### 5) 메인 프로젝트의 store-listing-*.md에 URL 채우기

`docs/release/store-listing-ja.md`, `ko`, `en`의 `<개인정보 처리방침 URL>` 자리표시자를 위 URL로 교체.

`tool/fill_release_placeholders.py`를 확장해서 자동 치환할 수도 있습니다 (배포 후 URL이 확정되면 추가).

---

## 🔧 로컬 미리보기 (선택)

Jekyll을 로컬에서 돌려보려면:
```powershell
# Ruby + Bundler 필요
gem install jekyll bundler
cd site
jekyll serve
# http://127.0.0.1:4000 에서 확인
```

설치가 번거롭다면 그냥 GitHub에 push 후 GitHub Pages에서 확인해도 됩니다.

---

## 📝 수정 가이드

- **개인정보 처리방침 본문 변경** → `ja/privacy.md`, `ko/privacy.md`, `en/privacy.md` 직접 수정
  - `docs/release/privacy-policy-*.md` 와 **같은 내용을 유지**해야 함 (자료 일관성)
  - 한쪽 수정 시 다른 쪽도 동기화 권장
- **사이트 디자인 변경** → `assets/style.css`, `_layouts/default.html`
- **언어 추가** → 새 폴더 `<lang>/privacy.md` 생성 + `index.md`에 링크 추가
