# 책별 (bookbyul)

어린이 독서 사진 인증 웹앱. 단일 HTML 파일(`index.html`)로 동작하며, 기록은 브라우저 `localStorage`에 저장됩니다.

- 웹: https://shgusduq-stack.github.io/Bookbyul/
- 원본 프로토타입: `bookgem-prototype/index.html`

## 수정 방법

1. `index.html`을 고친다.
2. 커밋 후 `main` 브랜치에 푸시하면 1~2분 안에 웹주소에 반영된다.

## 앱 아이콘 · 홈 화면 추가

- `icon-192.png` · `icon-512.png` · `apple-touch-icon.png`(180×180) · `icon-32.png` — 버터 옐로우 배경에 별보석과 웃는 책 심볼(글자 없음)
- `manifest.webmanifest` — 이름 `책별`, `display: standalone`, 테마색 `#FFD95A`
- 휴대폰 브라우저에서 연 뒤 **홈 화면에 추가**하면 책별 아이콘의 앱처럼 열린다.
- 아이콘은 1254×1254 원본을 LANCZOS로 축소해 만들었다. 모양을 바꿀 때는 정사각 캔버스에 가장자리 여백 15%를 두고 다시 그린 뒤 같은 크기로 줄인다.

## 지난 날짜 기록 올리기

`내기록` 탭 달력에서 오늘 이전 날짜를 누르면 그날 읽은 책이 뜨고, **📸 이 날 책 사진 올리기**로 그 날짜에 책을 올릴 수 있다. 별보석은 그 날짜에 아직 받지 않은 한글/영어 몫만, 연속 출석도 그 날짜 기준으로 다시 계산된다.
