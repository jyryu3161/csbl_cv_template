# csbl-cv-template

Computational Systems Biology Lab 학생들을 위한 공식 개인 CV 홈페이지 템플릿입니다.
모든 학생이 같은 메뉴 구성·색상·폰트·아이콘을 사용해 통일된 디자인으로 개인 홈페이지를
만들 수 있도록 만들어졌습니다.

## 1. 시작하기 (학생용)

1. 이 저장소 우측 상단의 **`Use this template`** 버튼을 눌러 자신의 저장소를 생성합니다.
   - 저장소 이름은 `사용자명.github.io` 로 만드는 것을 권장합니다. (예: `jykim.github.io`)
2. 저장소 `Settings → Pages`에서 Source를 **GitHub Actions**로 설정합니다.
3. 아래 "수정해야 할 파일" 목록을 따라 본인 정보로 채웁니다.
4. `main` 브랜치에 push하면 GitHub Actions가 자동으로 빌드/배포합니다.
5. 몇 분 후 `https://사용자명.github.io` 에서 확인할 수 있습니다.

### 로컬에서 미리보기 (선택)

```bash
bundle install
bundle exec jekyll serve
# http://localhost:4000
```

## 2. 수정해야 할 파일

| 파일 | 내용 |
|---|---|
| `_config.yml` | 이름, 소속, 이메일, GitHub/Scholar/ORCID/LinkedIn 아이디 |
| `index.md` | About(자기소개), Research Interests |
| `_bibliography/publication.bib` | 논문 목록 (BibTeX) — 수정만 하면 Publications 페이지가 자동 생성됩니다 |
| `_data/projects.yml` | 프로젝트 목록 |
| `_data/education.yml` | 학력 |
| `_data/awards.yml` | 수상/장학 내역 |
| `_data/skills.yml` | 보유 기술 |
| `assets/images/profile.png` | 프로필 사진 |
| `assets/cv.pdf` | CV/이력서 PDF |

## 3. 페이지 구성 (모든 학생 공통)

```
Home / Publications / Projects / Education / Awards / Skills
```

Contact(Email, GitHub, Google Scholar, ORCID)는 별도 페이지 없이
모든 페이지 상단/하단에 아이콘으로 표시되어, 어느 페이지에서도 바로 연락처를 확인할 수 있습니다.

## 4. 저장소 구조

```
username.github.io/
├── _config.yml
├── index.md            # Home (사진, 이름, About, Research Interests, Contact)
├── publications.md      # publication.bib 기반 자동 생성
├── projects.md
├── education.md
├── awards.md
├── skills.md
├── _bibliography/
│   └── publication.bib
├── _data/
│   ├── projects.yml
│   ├── education.yml
│   ├── awards.yml
│   └── skills.yml
└── assets/
    ├── images/profile.png
    └── cv.pdf
```

## 5. 작성 가이드 (필독)

- **프로필 사진**: 정면, 흰 배경, 1000×1000px 권장, `assets/images/profile.png`(또는 `.jpg`)에 저장
- **자기소개(About)**: 100~150단어, 3~5줄 이내
- **Research Interests**: 최대 5개
- **Projects**: 최신 연도부터 위에 작성
- **Publications**: Google Scholar 인용 정보 기준으로 `publication.bib`에 BibTeX 추가 (최신 논문이 위로 자동 정렬)
- **GitHub 프로필**: Pinned Repository 6개 정리 권장

## 6. 디자인 원칙

- 배경 흰색 + 파란색(`#2563eb`) 포인트 컬러
- 폰트: Inter
- 아이콘: Email / GitHub / Google Scholar / ORCID / LinkedIn 로 통일
- 위 값은 `assets/css/style.scss`의 `:root` 변수에서 한 번에 바꿀 수 있습니다. (템플릿 관리자만 수정)

## 7. 연구실 홈페이지 Members 페이지 연동 예시

```
김철수 — AI Drug Discovery
[CV] → https://kimchulsoo.github.io
[Google Scholar] [GitHub]
```

각 학생의 CV 링크만 걸어주면 되므로, 연구실 홈페이지 쪽 유지보수 부담이 거의 없습니다.
