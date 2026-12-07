# Changelog

## Unreleased

## 0.1.0 — 2026-12-07

stDeck의 첫 버전입니다. Ersin KOÇ의 [PhoneBox 0.10.14](https://github.com/ersinkoc/phonebox/blob/v0.10.14/CHANGELOG.md)(MIT)를
기반으로 합니다. 그 이전의 변경 이력은 원본 저장소의 CHANGELOG에 있습니다.

### 새 기능
- **설정 전용 창 (Windows)**: 트레이, 시작 메뉴, 바탕화면 바로가기에서 설정이 브라우저 대신 stDeck 창으로 열립니다.
- **새 설정 화면**: 다크 테마, 정리된 메뉴, 고급 옵션 접기, 첫 실행 가이드, 설정 백업·복원, 자연스러운 한국어.
- **기능 표시**: 쓰지 않는 기능을 체크 해제해서 숨길 수 있습니다. "간단 모드"로 꼭 필요한 것만 남길 수 있습니다.
- **Stream Deck 방식 단축키**: 폴더, 키 그리드 편집기, 여러 동작을 묶은 키, "Claude에게 명령"(새 터미널 또는 백그라운드 실행).
- **Claude Code 질문지**: 여러 문항·복수 선택·미리보기·직접 입력이 있는 질문에 태블릿에서 답할 수 있습니다.
- **Windows 알림 미러링**: 카카오톡, Teams 같은 PC 알림을 태블릿에 표시합니다(기본 꺼짐).
- **PC 잠금 연동 (Windows)**: Win+L 잠금, 종료, 절전 시 폰 화면을 끄고 잠금 해제·재개 시 다시 켭니다.
- **새 위젯**: Claude 비용(API 환산 추정), PC 화면 미리보기, Jira·Linear·Notion·GitLab.
- **상위 프로세스**: CPU / 메모리 / CPU+메모리 정렬.
- **패널**: 태블릿에 맞게 커진 글자, 정돈된 카드, 한글 글꼴, 아래 바의 새로고침 버튼(길게 누르면 화면 다시 불러오기).

### 한국 기본값
- 날씨는 서울, 미세먼지는 환경부 기준 등급, 도시 검색은 OpenStreetMap 병행으로 빨라졌습니다.
- 주식은 네이버 증권(국내 종목·지수, 분봉), 환율은 원화 기준, 암호화폐는 원화 시세입니다. 종목·뉴스는 검색해서 추가합니다.
- 뉴스는 연합뉴스·한국경제·GeekNews 기본, 인기 한국 피드 목록과 사이트 주소로 피드 찾기를 지원합니다.
- 달력은 일요일 시작, 토요일 파란색, 공휴일·대체공휴일·음력 표시입니다.

### 바뀐 점
- PhoneBox에서 stDeck으로 이름을 바꿨습니다. Android 앱은 `com.erestie.stdeck`로 별도 설치됩니다.
- 중국 주식 포럼, Hacker News, Slack, 3D 프린터(Klipper·Bambu·OctoPrint), 글자 시계, 기도 시간, 펫, 이퀄라이저, 외부 믹서,
  Plex, MIDI/OSC, iOS 앱, Scoop·winget·macOS .dmg 배포를 제거했습니다.
- 설치 파일과 업데이트는 [stDeck-releases](https://github.com/Erestie0224/stDeck-releases)에서 받습니다.
