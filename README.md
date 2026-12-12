# 골프 멤버 & 차량 조사 (화면)

다음 주 골프 라운딩 멤버와 차량을 모으는 설문 화면입니다. GitHub Pages로 열립니다.

- 참여자용: https://korea-hotnews.github.io/golf/ — 입력 폼 + 날짜별 현황 탭만 있습니다(관리자 설정 없음).
- 관리자용: 위 주소 뒤에 `?admin=<관리자 토큰>`을 붙여 엽니다. (토큰은 공개 저장소에 올리지 않습니다)
  - 서버가 `isAdmin: true`를 내려줄 때만 **관리자 전용 화면**이 뜨고, 참여자 입력 폼·탭은 표시되지 않습니다.
  - 관리자 화면: 제목 · 대상 주차 · 마감 일시(휠 피커) · 참여자 링크 복사 · 현재 응답 현황 · 새 주차 시작(초기화).

## 구조

- 이 저장소는 **화면만** 담당합니다 (`index.html`).
- 응답 저장·집계·마감 설정은 Google Apps Script 웹 앱이 JSON API로 처리합니다.
  - `GET  <exec URL>?api=1[&admin=토큰]` → `{ ok, isAdmin, config, responses, serverTime }`
  - `POST <exec URL>` (본문 text/plain JSON) → `{ action: "submit" | "adminUpdateConfig" | "adminResetResponses", payload | token + cfg }`
- 관리자 토큰은 이 파일들에 하드코딩되어 있지 않습니다. 관리자 주소로 열었을 때만 주소창의 값을 서버에 확인하고, 서버가 `isAdmin: true`를 내려줄 때 관리자 카드를 그립니다.
