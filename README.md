# 신영섭 포트폴리오 웹사이트

정적 배포용 파일입니다.

## 구성

- `index.html`: 포트폴리오 본문
- `style.css`: 전체 스타일
- `assets/`: 프로필 사진, 프로젝트 구조도, 원본 PDF

## 실행

로컬에서는 `index.html`을 브라우저로 열면 됩니다.
정적 호스팅에는 폴더 전체를 그대로 업로드하면 됩니다.

예: GitHub Pages, Netlify, Vercel 정적 사이트, S3 정적 웹 호스팅


## UX 변경 사항

프로젝트 영역은 요약 카드와 아키텍처 이미지를 먼저 보여주고, 카드를 클릭하면 주요 구현 및 트러블슈팅 상세 내용이 펼쳐지는 accordion 방식으로 구성했습니다. JavaScript 없이 HTML `<details>` / `<summary>`를 사용합니다.
