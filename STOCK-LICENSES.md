# 스톡 이미지 출처·라이선스 (STOCK IMAGES)

비플러스팩토리 홈페이지에 분위기용으로 사용한 무료 스톡 사진 목록입니다.
모두 **Pexels**의 사진이며, [Pexels 라이선스](https://www.pexels.com/license/)에 따라
**상업적 이용 무료 · 출처 표기 불필요**(표기는 권장) 조건으로 사용했습니다.
사이트에는 저작권을 침해하지 않도록 원본을 웹용으로 크롭·리사이즈·색보정해 올렸습니다.

- 라이선스 확인일: 2026-12-10 (2026-12-10 장비·공간 위주로 2컷 교체, 라이선스 재확인)
- Pexels 라이선스 요지: "All photos and videos on Pexels are free to use. Attribution is not required. You can modify the photos and videos from Pexels."
- 금지 사항: 원본 그대로 재판매, 인물·브랜드의 보증(엔도스먼트) 암시, 다른 스톡 플랫폼에 재배포, 상표·상호로 사용 — 본 사이트는 이에 해당하지 않습니다.
- 모든 사진은 Pexels 페이지에서 **License: Free** 표기를 확인했습니다(유료 Premium 아님).

## 사용 파일

| 사이트 파일 | 쓰임 | 원본 제목 / 촬영자 | Pexels 원본 페이지 | 원본 크기 |
| --- | --- | --- | --- | --- |
| `assets/stock/hero-cinema.jpg` | 히어로 배경 | Cameraman using an Easyrig to film in a dimly lit studio with spotlight effects / Harry Shelton | https://www.pexels.com/photo/man-in-sweater-holding-a-black-video-camera-7239913/ | 6048 × 4024 |
| `assets/stock/field-webdrama.jpg` (+`-800.jpg`) | 제작 분야 · 웹드라마 | A Man Working in a Film Set / Bence Szemerey | https://www.pexels.com/photo/a-man-working-in-a-film-set-7513427/ | 5000 × 3340 |
| `assets/stock/field-advertising.jpg` (+`-800.jpg`) | 제작 분야 · 광고·홍보영상 | Man in Green and Brown Camouflage Jacket Holding Black Video Camera / Kyle Loftus | https://www.pexels.com/photo/man-in-green-and-brown-camouflage-jacket-holding-black-video-camera-5488369/ | 2792 × 1861 |
| `assets/stock/field-youtube.jpg` (+`-800.jpg`) | 제작 분야 · 유튜브 콘텐츠 | Professional Podcast Recording Studio Setup / Jakub Zerdzicki | https://www.pexels.com/photo/professional-podcast-recording-studio-setup-38578266/ | 3000 × 2000 |
| `assets/stock/field-film.jpg` (+`-800.jpg`) | 제작 분야 · 단편영화 | Professional Film Crew Behind the Scenes in Studio / Cemrecan Yurtman | https://www.pexels.com/photo/professional-film-crew-behind-the-scenes-in-studio-38058993/ | 6192 × 3480 |
| `assets/stock/field-stage.jpg` (+`-800.jpg`) | 제작 분야 · 축제·공연 촬영 | Silhouette Crowded People and Stage Lights / Lukas Blazek | https://www.pexels.com/photo/silhouette-crowded-people-and-stage-lights-1309599/ | 4928 × 3264 |
| `assets/stock/band-set.jpg` | 시네마틱 배너 | Professional Video Camera on Tripod in Studio Setting / Sinan KRIYA | https://www.pexels.com/photo/professional-video-camera-on-tripod-in-studio-setting-40399666/ | 6634 × 4423 |
| `assets/stock/band-post.jpg` | 진행 방식 · 편집·색보정 비주얼 | Professional Video Editing Studio Setup / Jakub Zerdzicki | https://www.pexels.com/photo/professional-video-editing-studio-setup-39694504/ | 3000 × 2001 |

## 제작 방법

원본은 Pexels CDN에서 2000px 폭으로 내려받아 아래 규격으로 크롭·축소했습니다.

| 파일 | 최종 크기 | 포맷 |
| --- | --- | --- |
| `hero-cinema.jpg` | 1920 × 1080 | JPEG progressive q78 |
| `field-*.jpg` | 1200 × 675 | JPEG progressive q80 |
| `field-*-800.jpg` | 800 × 450 | JPEG progressive q78 |
| `band-set.jpg`, `band-post.jpg` | 1920 × 820 | JPEG progressive q80 (배너 사진은 어두워서 밝기를 약 8% 올려 크롭) |

전체 `assets/stock/` 용량은 약 1.1MB이며, 히어로 1장만 즉시 로드하고 나머지는 `loading="lazy"`로 불러옵니다.

## 주의

- 스톡 사진은 **분위기용 이미지**입니다. 비플러스팩토리의 실제 촬영 작품·현장으로 소개하지 않습니다.
  사이트에도 "※ 분야별 사진은 분위기를 전달하기 위한 스톡 이미지입니다"라는 안내를 넣었습니다.
- 실제 작업 스틸(`thumb-mirae-ep1*.jpg`)과 현장 사진(`gallery/on-set-0*.jpg`)은 기존 자료를 그대로 유지했습니다.
- 사진을 교체할 때는 이 표의 출처·라이선스를 함께 갱신해 주세요.
- 2026-12-10 교체 기준: 분위기용 사진은 **장비(카메라·조명·마이크)와 공간(스튜디오·세트) 위주**로 고르고, 얼굴이 크게 드러나는 인물 사진은 쓰지 않습니다.
  이번에 `field-youtube.jpg`(인터뷰 의자에 앉은 인물 클로즈업)와 `band-set.jpg`(창가의 인물 얼굴이 크게 보이던 흑백 배너)를 위 표의 장비·공간 컷으로 바꿨습니다.
  나머지 6컷(hero-cinema·field-webdrama·field-advertising·field-film·field-stage·band-post)은 인물의 얼굴이 드러나지 않거나 실루엣·손·장비 중심이라 그대로 두었습니다.
