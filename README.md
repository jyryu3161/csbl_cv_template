# csbl-cv-template

Computational Systems Biology Lab 학생용 **한 페이지 CV 템플릿**입니다.
아래로 쭉 스크롤되는 단순한 CV 한 장이며, 모든 학생이 같은 디자인(흰 배경 + 파란 포인트)을
사용해 연구실 홈페이지에서 CV 링크를 걸면 통일되고 전문적으로 보입니다.

## 사용법 (학생용, 약 5~10분)

1. 이 저장소 우측 상단 **`Use this template`** → **Create a new repository** 클릭
   - 저장소 이름은 **`아이디.github.io`** 를 권장합니다. (예: `kimminsu.github.io`)
   - 그러면 주소가 `https://아이디.github.io` 가 되어 기억하기 쉽습니다.
2. 생성한 저장소의 **Settings → Pages → Build and deployment → Source** 를
   **GitHub Actions** 로 설정합니다.
3. 아래 **4개 파일만** 수정합니다. (나머지는 절대 건드리지 마세요.)
4. 수정 후 커밋하면 GitHub Actions가 자동으로 빌드/배포합니다.
   몇 분 뒤 `https://아이디.github.io` 에서 확인할 수 있습니다.

## 학생이 수정하는 파일 (이 4개만)

```
아이디.github.io/
├── data/
│   └── profile.yml     ← 이름·소속·링크·자기소개·학력·프로젝트·수상·기술 (여기만 채우면 됨)
├── assets/
│   ├── profile.jpg     ← 프로필 사진으로 교체
│   └── cv.pdf          ← 이력서 PDF로 교체
└── publication.bib     ← 논문 목록으로 교체 (Google Scholar에서 BibTeX 내보내기)
```

> 위 4개 외 나머지 파일(`index.html`, `_config.yml`, `assets/css/`, `_includes/`,
> `.github/`, `Gemfile`)은 연구실 공통 설정이므로 **수정하지 마세요.**

## 작성 가이드

- **프로필 사진** (`assets/profile.jpg`): 정면, 흰 배경, 1000×1000px 권장
- **자기소개** (`profile.yml`의 `about`): 3~5줄, 100~150단어
- **연구 관심** (`research`): 최대 5개
- **프로젝트 / 수상 / 학력**: 최신 것부터 위에 작성
- **논문** (`publication.bib`): Google Scholar 각 논문의 `인용 → BibTeX` 를 복사해 붙여넣기
  (최신 논문이 자동으로 위에 정렬됩니다. 특수문자는 UTF-8 BibTeX 형식 유지)

## 로컬 미리보기 (선택)

```bash
bundle install
bundle exec jekyll serve
# http://localhost:4000
```

## 연구실 홈페이지 연동 예시

Members 페이지에서 학생 이름 옆에 CV 링크만 걸면 됩니다.

```
김민수 — AI Drug Discovery
[CV] → https://kimminsu.github.io   [Google Scholar]  [GitHub]
```

## 관리자 메모

- 디자인/색상은 `assets/css/style.css` 의 `:root` 변수에서 한 번에 변경할 수 있습니다.
- 페이지 구조는 `index.html` 한 파일에 있습니다. (섹션 순서/문구는 여기서 조정)
- 논문 렌더링은 `jekyll-scholar` 플러그인을 쓰므로, GitHub Pages는 반드시
  **Actions** 빌드(`.github/workflows/pages-deploy.yml`)로 배포해야 합니다.
