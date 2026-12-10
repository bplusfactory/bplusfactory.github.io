# bplusfactory.github.io

비플러스팩토리(BPLUS FACTORY) 공식 홈페이지입니다. GitHub Pages로 공개됩니다.

- 주소: **https://bplusfactory.github.io/**
- 저장소: `bplusfactory/bplusfactory.github.io` (`main` 브랜치, 루트 `/`)
- 구성: 정적 사이트(빌드 도구 없음). `index.html` + `styles.css` + `script.js` + `assets/`

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 전체 페이지 (한 페이지 구성) |
| `styles.css` | 디자인·반응형 |
| `script.js` | 헤더, 모바일 메뉴, 스크롤 등장, 문의 폼, 유튜브 임베드 |
| `assets/` | 로고, OG 이미지, 작품 스틸, 현장 사진, 분위기용 스톡 사진(`assets/stock/`) |
| `STOCK-LICENSES.md` | 스톡 사진 출처·라이선스(Pexels 무료)·크롭 규격 |
| `robots.txt` | 검색 로봇 정책 + 사이트맵 위치 |
| `sitemap.xml` | 사이트맵 (구글·네이버 제출용) |
| `.nojekyll` | Jekyll 처리 없이 파일을 그대로 배포 |
| `37aa629b2376ef61f435407cf4e9b31d.txt` | IndexNow 키 파일 — **지우지 마세요** |
| `google10402e59d977cbbe.html` | 구글 서치 콘솔 소유확인 파일 — **지우지 마세요** |

## 수정 방법

이 폴더의 파일을 그대로 고쳐서 `main` 브랜치에 커밋·푸시하면 1~2분 안에 반영됩니다.
이미지·CSS·JS 경로는 상대 경로이므로 도메인 루트(`/`)에서 그대로 동작합니다.

canonical·OG·JSON-LD·sitemap의 절대 URL은 모두 `https://bplusfactory.github.io/` 기준입니다.

## 검색 수집

- IndexNow 알림 예시: `curl "https://api.indexnow.org/indexnow?url=https://bplusfactory.github.io/&key=37aa629b2376ef61f435407cf4e9b31d"`
- 구글 서치 콘솔·네이버 서치어드바이저에 사이트를 등록하고 `sitemap.xml`을 제출하면 수집이 빨라집니다.

## 스톡 사진

분위기용 사진은 Pexels 무료 라이선스(상업적 이용 가능·출처 표기 불필요) 사진을 웹용으로 크롭해 사용했습니다.
파일별 원본 페이지와 라이선스는 `STOCK-LICENSES.md`에 정리되어 있습니다.
스톡 사진은 실제 작업·현장으로 소개하지 않으며, 페이지에도 안내 문구를 표기합니다.
사진은 장비·공간(스튜디오·세트·무대) 위주로 고르고, 얼굴이 크게 드러나는 인물 사진은 쓰지 않습니다.

## 참고

- 사업장 주소, 개인 휴대폰 번호, 생년월일은 사이트에 넣지 않았습니다. 공개 정보는 상호·대표·사업자등록번호·이메일(`bplus24@naver.com`)뿐입니다.
- 작품 스틸은 유튜브 공개본(〈나는 미래를 보았다〉 EP.1)에서 추출했습니다. 저작권은 원 제작사에 있습니다.
- 대표작 스틸(`assets/thumb-mirae-ep1.jpg`)은 04:10 장면에서 두 여성 출연자만 남기고 16:9로 확대 크롭한 이미지입니다.
