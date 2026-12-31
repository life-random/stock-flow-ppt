# StockFlow 발표자료

StockFlow에서 최병권이 구현한 기능과 트러블슈팅을 담은 빵집 테마 HTML 발표자료입니다. **8장 · 발표 5분 · 서비스 시연 2~3분**으로 구성했습니다.

- [HTML 발표자료](https://life-random.github.io/stock-flow-ppt/stockflow-bakery.html?v=89ff3a6)
- [슬라이드별 발표 대본과 서비스 시연 순서](https://life-random.github.io/stock-flow-ppt/stockflow-speaker-notes.html?v=89ff3a6)
- [StockFlow 원본 프로젝트 저장소](https://github.com/heebaek200/stockflow.git)

## 발표 구성

| 슬라이드 | 기여와 사용 기술 | 시간 |
| --- | --- | --- |
| 1. 담당 영역 | 점포 운영, 알림, 트러블슈팅 소개 | 0:20 |
| 2. 로그인 후 이동과 첫 설정 | 점주·직원 로그인 분기와 실제 첫 설정 화면. 완료한 단계 표시와 진행 상태 저장 | 0:45 |
| 3. 3D 화면과 목록에서 점포 선택 | React에서 점포 선택 상태를 공유해 Three.js 로딩 중 입력을 유지. 라이트·다크 모드 및 키보드·스와이프 탐색 | 0:40 |
| 4. 재고·이용권 알림 및 이메일 발송 | 재고 상태 변화 즉시 알림, Spring 스케줄러로 재고 재알림과 이용권 만료 7일·3일·1일 전 알림 생성 | 0:45 |
| 5. 품목별 현재고 동시 조회에서 발생한 커넥션 풀 고갈 해결 | HikariCP 연결 5개에서 재현. Spring에서 권한 검사에 쓴 연결을 반환한 후 조회용 연결을 빌리도록 변경. 동시 조회 2건 성공·18건 HTTP 500 → 20건 성공 | 1:05 |
| 6. 출고 확정 후 알림 이메일 발송과 중복 방지 | Spring `AFTER_COMMIT`과 매분 예약 복구, DB 조건부 갱신으로 시도 횟수 0 → 1 및 단일 호출 검증 | 1:05 |
| 7. 추가 기여 | [점포 API 권한 점검](https://github.com/heebaek200/stockflow/pull/214)과 [목록 페이지 처리 통일](https://github.com/heebaek200/stockflow/pull/206), [재고 알림 교착 해결](https://github.com/heebaek200/stockflow/pull/169), [CI 테스트 안정화](https://github.com/heebaek200/stockflow/pull/190), [입고 응답 유실 검증](https://github.com/heebaek200/stockflow/pull/270) | |
| 8. 시연 | 제빵점 등록부터 재고 부족 알림 확인까지 | |

## 서비스 시연

첫 점포가 없는 활성 이용권 테스트 계정과 점주 이메일 수신함을 미리 준비합니다. 아래 시간은 시연 목표입니다.

| 순서 | 보여줄 내용 | 목표 |
| --- | --- | --- |
| 점포 등록 | 제빵점을 만들고 자동으로 열린 첫 설정에서 점포 등록 완료를 확인 | 20초 |
| 초기 재고와 시즌 | 밀가루 10,000g 등록, 연말 시즌 12월 1~31일 설정 | 35초 |
| 발주와 알림 기준 | 발주 추천 요청, 밀가루 부족 기준 5,000g 및 앱·이메일 알림 설정 | 30초 |
| 실사와 알림 | 실사 수량 3,000g 저장 후 앱 종 아이콘과 이메일에서 부족 알림 확인 | 50초 |
| 마무리 | 첫 설정 완료 후 가게 운영 시작 | 10초 |

신규 점포에서 추천이 산출되지 않으면 다른 점포의 추천 예시로 계산 근거를 보여줍니다. 메일 도착이 늦으면 앱 알림을 먼저 확인하고 리허설에서 받은 메일을 예시로 사용합니다.

## 사전 기술 검증

- **3D 점포 선택**. 모듈 로딩을 늦춘 상태에서 고른 점포가 3D 화면이 뜬 뒤에도 유지됐습니다. WASD 탐색과 Enter 진입까지 7.5초가 걸렸습니다. [검증 기록](https://github.com/heebaek200/stockflow/pull/251)
- **이메일 동시 실행**. 격리된 MySQL·Redis 환경에서 두 번 모두 Mock 발송 호출 1회, DB 상태 `SENT`, 발송 시도 1회를 확인했습니다. Gradle 실행은 55초와 30초가 걸렸습니다. [발송 구현](https://github.com/heebaek200/stockflow/pull/169)

원본 저장소에서 Foundation CI와 같은 테스트용 MySQL·Redis 및 환경 변수를 준비한 뒤, Windows에서는 아래 명령으로 해당 테스트 하나를 실행할 수 있습니다. [Foundation CI 설정](https://github.com/heebaek200/stockflow/blob/main/.github/workflows/foundation-ci.yml)

```powershell
$env:RUN_FOUNDATION_INTEGRATION = 'true'
.\gradlew.bat test --rerun --tests 'com.stockflow.stockflow.notification.NotificationScheduleProcessorIntegrationTest.eventAndRecoveryPathsSendOnlyOnceWhenTheyOverlap'
```

## 발표자료 열기

GitHub Pages에서 바로 열거나, 저장소를 내려받아 [stockflow-bakery.html](stockflow-bakery.html)을 브라우저에서 열면 됩니다.

- 좌우 방향키로 슬라이드를 이동하고, `F` 키로 전체 화면을 전환합니다.
- 하단의 **목차**에서 원하는 슬라이드로 이동할 수 있습니다.
- 화면 캡처를 클릭하면 확대해서 볼 수 있습니다.
