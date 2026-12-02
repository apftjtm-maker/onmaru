# ONMARU VetDeck

수의학 용어 음성 단어장(PWA). 3,272개 용어의 영어 발음·강세·뜻을 듣고, 함정 발음 3지선다와
뜻 2지선다 복습 퀴즈로 외웁니다. 콤보·피버·일일미션·스티커 도감을 갖춘 단일 페이지 앱입니다.

## 라이브

- [https://apftjtm-maker.github.io/onmaru/vetdeck/](https://apftjtm-maker.github.io/onmaru/vetdeck/)

휴대폰 브라우저에서 위 주소를 열고 **홈 화면에 추가**하면 앱처럼(standalone) 실행되고,
서비스 워커가 핵심 파일을 캐시하므로 오프라인에서도 동작합니다.

## 구성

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

빌드 과정이 없는 순수 정적 사이트이며, GitHub Pages(`main` 브랜치 루트)가 `vetdeck/` 폴더를
그대로 서빙합니다.

## 수정·배포

1. `vetdeck/` 안의 파일을 고친다.
2. 캐시를 갱신하려면 `sw.js`의 `CACHE` 값을 올린다(예: `vetdeck-v7-2` → `vetdeck-v7-3`).
3. `main`에 커밋·푸시하면 GitHub Pages가 몇 분 안에 반영한다.

학습 기록(진행도·스티커·설정)은 기기 브라우저 저장소에 남고 서버로 전송되지 않습니다.
앱 안의 백업/복원 기능으로 JSON 파일로 내보내고 옮길 수 있습니다.

## 저작권

© 2026 ONMARU Animal Medical Center. Designed & Curated by Yongmin Lee, DVM.
무단 복제·배포·도용을 금합니다.
