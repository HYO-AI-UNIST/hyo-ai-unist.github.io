# Hyogi Kim — homepage

Website: **https://hyo-ai-unist.github.io**

한 페이지짜리 정적 홈페이지입니다. 빌드 도구, 외부 스크립트, 웹폰트 없이 `index.html` 하나로 동작합니다.

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 홈페이지 전체 (본문과 스타일) |
| `assets/Hyogi_Kim_CV.pdf` | CV PDF |
| `cv/Hyogi_Kim_CV.tex` | CV LaTeX 원본 |
| `assets/profile.jpg` | 프로필 사진 (600×600, 메타데이터 제거) |
| `assets/scholarship_certificate_2026.pdf` | 국가우수장학금 증서 (생년월일 가림) |
| `404.html` | 없는 주소로 들어왔을 때 보이는 페이지 |

## 수정하고 배포하기

1. `index.html`을 직접 고칩니다. GitHub 웹 편집기에서 고쳐도 됩니다.
2. 맨 아래 `Last updated` 날짜와 `sitemap.xml`의 `lastmod`를 바꿉니다.
3. `main`에 커밋하면 GitHub Pages가 자동으로 배포합니다.

CV PDF를 새로 만들 때는 아래 명령을 씁니다.

```bash
mkdir -p .build
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=.build cv/Hyogi_Kim_CV.tex
cp .build/Hyogi_Kim_CV.pdf assets/Hyogi_Kim_CV.pdf
```

## 로컬 미리보기

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

## 내용 원칙

- 진행 중인 연구, 제안, 끝난 결과를 구분해서 씁니다.
- 개인 기여와 팀 결과를 나눠 씁니다.
- 확인된 학력·수상 정보만 넣습니다.

## GitHub Pages 설정

Settings → Pages → **Deploy from a branch** → `main` / `/(root)`. `.nojekyll`이 있어 파일을 그대로 배포합니다.
