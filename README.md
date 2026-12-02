# ONMARU 앱 모음

온마루 동물메디컬센터에서 쓰는 정적 웹앱(PWA)을 GitHub Pages로 서빙하는 저장소입니다.
빌드 과정이 없고, `main` 브랜치 루트의 폴더를 그대로 서빙합니다.

| 경로 | 앱 | 라이브 |
| --- | --- | --- |
| `/vetdeck/` | ONMARU VetDeck — 수의학 용어 음성 단어장 | [https://apftjtm-maker.github.io/onmaru/vetdeck/](https://apftjtm-maker.github.io/onmaru/vetdeck/) |
| `/inventory/` | 동물병원 재고 · 자동발주 체크 | [https://apftjtm-maker.github.io/onmaru/inventory/](https://apftjtm-maker.github.io/onmaru/inventory/) |

휴대폰 브라우저에서 해당 주소를 열고 **홈 화면에 추가**하면 앱처럼(standalone) 실행되고,
서비스 워커가 핵심 파일을 캐시하므로 오프라인에서도 동작합니다.

## vetdeck/ — ONMARU VetDeck

3,272개 용어의 영어 발음·강세·뜻을 듣고, 함정 발음 3지선다와 뜻 2지선다 복습 퀴즈로 외웁니다.
콤보·피버·일일미션·스티커 도감을 갖춘 단일 페이지 앱입니다.

```
vetdeck/
  index.html            화면 마크업
  style.css             스타일
  app.js                앱 로직·용어 데이터·퀴즈·진행 저장
  manifest.json         PWA 매니페스트
  sw.js                 서비스 워커(오프라인 캐시)
  icon-32/180/192/512.png
  books/tobias_2nd.json  용어 덱(발음·강세·뜻)
  stickers/*.webp        캐릭터 스티커
```

## inventory/ — 동물병원 재고 · 자동발주 체크

품목별 현재고·안전재고를 관리하고, 안전재고 이하로 내려간 품목을 거래처별 발주서로 자동 정리합니다.
첫 실행 시 실제 병원 다빈도 품목 34종 프리셋이 들어가고, 이후 값은 브라우저 저장소에 남습니다.
백업 저장/불러오기(JSON)를 지원합니다.

```
inventory/
  index.html            화면 마크업 + 스타일 + 앱 로직(단일 파일)
  manifest.webmanifest  PWA 매니페스트
  sw.js                 서비스 워커(오프라인 캐시)
  icon-32/180/192/512.png
  icon-512-maskable.png
```

## 수정·배포

1. 앱 폴더(`vetdeck/`, `inventory/`) 안의 파일을 고친다.
2. 캐시를 갱신하려면 해당 앱 `sw.js`의 캐시 상수를 올린다
   (`vetdeck-v7-2` → `vetdeck-v7-3`, `onmaru-inventory-v1` → `onmaru-inventory-v2`).
3. `main`에 커밋·푸시하면 GitHub Pages가 몇 분 안에 반영한다.

두 앱은 같은 오리진(`apftjtm-maker.github.io`)을 쓰므로, 서비스 워커는 **자기 앱 캐시만**
지우도록 되어 있습니다(`inventory/sw.js`는 `onmaru-inventory-` 접두사 캐시만 정리).
범위(scope)는 각 앱 폴더로 한정됩니다.

학습 기록·재고 데이터는 기기 브라우저 저장소에 남고 서버로 전송되지 않습니다.
VetDeck은 앱 안의 백업/복원, 재고 앱은 백업/복원 기능으로 JSON 파일로 내보내고 옮길 수 있습니다.

## 저작권

© 2026 ONMARU Animal Medical Center. Designed & Curated by Yongmin Lee, DVM.
무단 복제·배포·도용을 금합니다.
