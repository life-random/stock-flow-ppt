# StockFlow 발표자료

StockFlow에서 최병권이 구현한 기능과 트러블슈팅을 담은 빵집 테마 HTML 발표자료입니다. **7장 · 발표 5분 · 테스트 시연 2~3분**으로 구성했습니다.

- [HTML 발표자료](https://life-random.github.io/stock-flow-ppt/)
- [슬라이드별 발표 대본과 테스트 시연 순서](stockflow-speaker-notes.md)
- [StockFlow 원본 프로젝트 저장소](https://github.com/heebaek200/stockflow.git)

## 발표 구성

| 슬라이드 | 기여와 사용 기술 | 시간 |
| --- | --- | --- |
| 1. 담당 영역 | 점포 운영, 알림, 트러블슈팅 소개 | 0:20 |
| 2. 점주 로그인과 첫 설정 | 진행 상태를 저장하고 첫 설정 여부와 점포 수에 따라 화면 이동 | 0:45 |
| 3. 3D 화면과 목록에서 점포 선택 | React에서 점포 선택 상태를 공유해 Three.js 로딩 중 입력을 유지. 라이트·다크 모드 및 키보드·스와이프 탐색 | 0:40 |
| 4. 재고·이용권 알림 및 이메일 발송 | 재고 상태 변화 즉시 알림, Spring 스케줄러로 재고 재알림과 이용권 만료 7일·3일·1일 전 알림 생성 | 0:45 |
| 5. 품목별 현재고 동시 조회에서 발생한 커넥션 풀 고갈 해결 | HikariCP 연결 5개에서 재현. Spring 트랜잭션 경계를 바꿔 동시 조회 2건 성공·18건 HTTP 500 → 20건 성공 | 1:05 |
| 6. 출고 확정 후 알림 이메일 발송과 중복 방지 | Spring `AFTER_COMMIT`과 매분 예약 복구, DB 조건부 갱신으로 시도 횟수 0 → 1 및 단일 호출 검증 | 1:05 |
| 7. 검증과 예외 상황 대응 | 3D 점포 선택 유지와 이메일 발송 호출 1회 검증, 실측 소요 시간, 점주 계정 추가 구현 | 0:20 |

## 테스트 시연

| 실제 검증 | 결과 | 실측 소요 시간 |
| --- | --- | --- |
| 3D 점포 선택 | 로컬 Chrome에서 테스트 점포 2곳으로 검증. 로딩 중 고른 2호점이 3D가 뜬 뒤에도 유지됐으며 WASD 탐색과 Enter 진입도 성공 | **7.5초**. 의도적으로 준 Three.js 로딩 지연 포함 |
| 이메일 동시 실행 | 격리된 MySQL·Redis에서 통합 테스트 2회 통과. 각 실행에서 Mock 발송 호출 1회, DB 상태 `SENT`·발송 시도 1회 확인 | **Gradle 첫 실행 55초 · 재실행 30초** |

두 테스트의 실측 합계는 **약 38~63초**입니다. 설명과 화면 전환을 포함해 아래 순서에 **2분 30초**를 배정했습니다. 테스트 계정 로그인과 MySQL·Redis 기동은 시연 전에 마칩니다.

1. **점포 선택 · 1분**. 점포가 두 곳 이상 있는 테스트 계정에서 3D 로딩 중 방향키로 점포를 고르고, 같은 점포가 3D 화면에도 선택되는지 확인합니다. 3D가 열린 뒤에는 WASD로도 탐색할 수 있습니다. [Chrome 검증 기록](https://github.com/heebaek200/stockflow/pull/251)
2. **이메일 동시 실행 · 1분 30초**. 격리된 테스트 환경에서 즉시 발송과 예약 복구가 겹치는 통합 테스트를 실행합니다. Mock 발송기 호출 1회와 DB의 `SENT`·시도 1회를 확인합니다. 발표 전에 동일 테스트의 실행 결과도 준비합니다. [이메일 발송 구현](https://github.com/heebaek200/stockflow/pull/169)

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
