# 개인 개발 연대표 · 2019–2026

[프로젝트 첫 화면으로 돌아가기](../README.md)

GitHub에 남은 개인 개발을 시작 시점 순으로 정리했습니다. 이어서 개발한 프로젝트에는 해당 시기를 함께 적었습니다. 개인 프로젝트 기간은 고용 경력과 별도입니다.

| 시기 | 프로젝트 · 만든 것 | 개발 기술 | 빌드·검증·배포 | 코드·문서·영상 |
| --- | --- | --- | --- | --- |
| 2019.04–12 | **TOGO 주문 예제** · 고객 상품·옵션·장바구니와 점주 주문 처리를 연결한 개인 개발 예제 | Vue 2/Nuxt 2·Vuex·Vuetify, Rust/Actix·Diesel, PostgreSQL, WebSocket | Docker Compose 6개 서비스, CodeBuild 4개 설정, ECR·S3·CloudFront 및 별도 CodeDeploy hook | [구성도·기능·코드](order.md) · [통합 실행 구성](https://github.com/cheolgyu/order) · [고객 웹](https://github.com/cheolgyu/order-frontend-user) · [점주 웹](https://github.com/cheolgyu/order-frontend-ceo) |
| 2020–2021 | **Gamebot** · 게임 화면에서 버튼을 탐지하고 반복 조작하는 Android 앱. 출시 후 종료 | 라벨링, Darknet YOLO, TFLite, 화면 캡처·접근성 입력 | Gradle 공통 엔진과 게임별 패키지·모델 분리 | [코드](https://github.com/cheolgyu?tab=repositories&q=gamebot) · [설계](gamebot.md) · [YouTube](https://www.youtube.com/@highserpot9648) · [PDF](../pdf/gamebot.pdf) |
| 2021–2022 | **초기 주식 데이터 도구** · 시세 수집, 기간별 통계, 웹 조회 | [Go](https://github.com/cheolgyu/stockbot-go) , PostgreSQL, Vue | Docker Compose 구성과 배포 기록 | [시세 수집](https://github.com/cheolgyu/sbp-inp-data) · [배치 실행](https://github.com/cheolgyu/sb-exe) · [가격 통계](https://github.com/cheolgyu/sbp-stat-price) · [거래량 통계](https://github.com/cheolgyu/sbp-stat-volume) · [조회 API](https://github.com/cheolgyu/sf-pub-api) · [Vue 웹](https://github.com/cheolgyu/sf-pub-site) |
| 2022 시작 · 2023 집중 · 2025 재개 | **[Stockbot Rust](https://github.com/cheolgyu/stockbot-rust-portfolio)** · 최종 버전. 수집부터 배치, 시계열 분석, 운영 조회까지<br>개발 이력 · [Go 버전](https://github.com/cheolgyu/stockbot-go)(2022), Spring Batch 별도 구현(2024) | Rust/Tokio, tx/rx, PostgreSQL 파티션·윈도 함수, Actix/utoipa, Yew/WASM | 공통 ARM64 Docker 빌드, GitHub Actions 4개, ECR·S3·CodeDeploy | [Rust 공개 코드 사본](https://github.com/cheolgyu/stockbot-rust-portfolio) · [설계](stockbot.md) · [CI/CD](https://github.com/cheolgyu/stockbot-rust-portfolio/blob/main/docs/CI_CD.md) |
| 2023 | **tb_row** · 표 데이터를 지정한 열 순서로 직렬화하는 Rust 라이브러리 | Rust, Serde, derive 매크로 | crates.io 배포 | [코드](https://github.com/cheolgyu/tb_row) · [패키지](https://crates.io/crates/tb_row) |
| 2024 시작 | **웹·인증 프로젝트** · 건설사 사이트(dscity·dscwall), 개인 사이트, 인증 예제 | TypeScript, Java | — | |
| 2025–2026 | **ColaZZang** · 가족끼리 반려견 산책·배변 위치를 공유하는 앱 | Android, Wear OS, GPS, Room | 폰과 워치의 기록·마커 동기화 | [설계](colazzang-kullchip.md) · [후속 KullChip과의 계보·구성](https://github.com/cheolgyu/kullchip-engineering-case-study) |
| 2026.03–08 | **KullChip** · 워치 센서로 반려견 행동을 분석한 실험. 최종 8.1 봉인 | 센서 시각 정렬, Room, ML0·ML1·ML2, 이전 세대 Rust/JNI | RAW 저장·ACK·모델 권한 검증. 과거 서버 Docker·Protobuf 검사는 별도 세대 | [설계·코드 발췌](colazzang-kullchip.md) · [상세 사례집](https://github.com/cheolgyu/kullchip-engineering-case-study) · [구성도](https://github.com/cheolgyu/kullchip-engineering-case-study/blob/main/docs/08-system-and-build-map.md) |
| 2026.06부터 | **BlinkRoll·BlinkPage** · 눈동작으로 스크롤·페이지 넘김 | Android, MediaPipe/TFLite, 공통 눈 입력 엔진 | Android 출시 빌드의 서명·ABI·AAB 확인 | [설계·코드 발췌](blink.md) · [제품](https://kullstudio.com/) |
| 2026.07부터 | **MungLog** · 집의 폰이 반려견 소리를 감지해 밖에서 확인 | Rust FFT, YAMNet/TFLite, Rust API, PostgreSQL, React PWA | GCP·Docker Compose·Cloudflare, Google Play | [설계·코드 발췌](munglog.md) · [Google Play](https://play.google.com/store/apps/details?id=com.kullstudio.munglog) |
| 2026.08부터 | **BlinkGame** · 시선으로 좌우 이동하는 게임 | Unity/C#, Android–Unity 브리지, 공통 눈 입력 엔진 | Android 릴리스 산출물 검증 | [설계·코드 발췌](blink.md) · [Google Play](https://play.google.com/store/apps/details?id=com.kullstudio.blinkgame) |
| 2026.08 | **KullMotion · KullMenu** · 반려견 움직임 재생과 개체별 학습, 냉장고 재료 기반 레시피 탐색 | Android, Wear OS, 온디바이스 ML | — | |
| 2026.09부터 | **KullTrail** · 실제 반려견 산책을 탐험과 기록으로 연결하는 게임 | Unity, Android, GPS 경로 연동 | 개발 중 | |
| 2026.11 | **KullSound SDK · KullFeedback · KullPixify** · 소리 감지·개인화, 앱 피드백, 픽셀 펫 기능을 각각 SDK로 개발 | Android, 온디바이스 오디오, 피드백 API | SDK 개발·검증 | |

## 관련 저장소와 읽을거리

[주문 관련 저장소 목록](https://github.com/cheolgyu?tab=repositories&q=order) · [공개 코드 발췌](../evidence/README.md) · [원본 커밋·줄·해시](../evidence/manifest.json)

표의 날짜·기술·빌드·배포·링크는 기존 첫 화면의 연대표를 옮긴 것입니다. 원본 발췌는 2026.11.02 검토 기준이며, 구성도·상세 사례집과 주문 예제는 2026.11.30에 보강했습니다.
