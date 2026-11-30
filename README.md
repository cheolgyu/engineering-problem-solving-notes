# 개인 개발 연대기

**주문 웹 → 객체 탐지 앱 → 주식 데이터 시스템 → 워치·온디바이스 AI 앱으로 이어 온 개인 개발 기록입니다.**

프론트엔드·백엔드·Android 개발 포지션을 찾고 있습니다. **연락처** · [rb7480@naver.com](mailto:rb7480@naver.com)

[개발 연대기](#timeline) · [Gamebot 실행 영상](#gamebot-video) · [문제와 설계·코드](docs/project-highlights.md) · [전체 기술·저장소 목록](docs/project-timeline.md)

<a id="timeline"></a>
<a id="개발-시기와-프로젝트"></a>
<a id="구현-바로-보기"></a>
<a id="시스템-구성도와-코드-바로-보기"></a>

## 2019–2024 · 웹·모바일·데이터 시스템

시작 시점 순서입니다. 이어서 개발한 기간은 서로 겹치며, 개인 프로젝트 기간은 고용 경력과 별도입니다.

| 시기 | 프로젝트 · 만든 것 | 핵심 기술 · 빌드/배포 | 살펴보기 |
| --- | --- | --- | --- |
| 2019.04–12 | <a id="togo"></a><a id="백엔드웹"></a>**TOGO 주문 예제**<br>고객 주문 → 점주 확인·처리 | Vue/Nuxt · Rust/Actix · PostgreSQL · WebSocket<br>Compose 6개 서비스 · CodeBuild 설정 4개 | [구성·코드](docs/order.md) |
| 2020–2021 | <a id="gamebot"></a><a id="android온디바이스-ai"></a>**Gamebot**<br>객체 탐지로 게임 반복 조작 · 출시 후 종료 | 라벨링 → Darknet YOLO → TFLite → Android<br>공통 엔진 + 게임별 앱·모델 | [학습·앱 코드](docs/gamebot.md) · [영상](#gamebot-video) |
| 2021–2022 | **초기 주식 데이터 도구**<br>시세 수집·가격/거래량 통계·웹 조회 | Go · PostgreSQL · Vue<br>Docker Compose | [초기 저장소들](docs/project-timeline.md) |
| 2022 시작<br>2023 집중·2025 재개 | <a id="stockbot"></a>**[Stockbot Rust](https://github.com/cheolgyu/stockbot-rust-portfolio)** · 최종 버전<br>수집 → 배치·SQL 분석 → WASM 조회 | Tokio tx/rx · 자체 Job/Step · PG 파티션·윈도 함수<br>공통 ARM64 Docker · Actions 4개 · AWS | [구성·코드](https://github.com/cheolgyu/stockbot-rust-portfolio#readme) · [CI/CD](https://github.com/cheolgyu/stockbot-rust-portfolio/blob/main/docs/CI_CD.md) |
| 2023 | **tb_row**<br>열 순서를 지정하는 표 데이터 직렬화 라이브러리 | Rust · Serde · derive 매크로<br>crates.io 배포 | [코드](https://github.com/cheolgyu/tb_row) · [패키지](https://crates.io/crates/tb_row) |
| 2024 시작 | **웹·인증 프로젝트**<br>건설사 사이트·개인 사이트·인증 예제 | TypeScript · Java | 상세 미공개 |

Stockbot은 Go 버전과 2024년 Spring Batch 별도 구현도 실험했습니다. **위 링크는 최종 Rust 버전**이며, [세부 개발 시기와 버전별 저장소](docs/project-timeline.md)를 따로 볼 수 있습니다.

## 2025–2026 · 산책 기록과 온디바이스 AI

| 시기 | 프로젝트 · 만든 것 | 핵심 기술 · 빌드/배포 | 살펴보기 |
| --- | --- | --- | --- |
| 2025.02–2026.01 | **ColaZZang**<br>가족의 산책·배변 위치 공유, 워치 마커 입력 | Kotlin/Compose · Wear OS · Room · Maps<br>Phone/Wear 제어·기록 동기화 | [설계·코드](docs/colazzang-kullchip.md) |
| 2026.03–08 | <a id="kullchip"></a>**KullChip**<br>반려견 워치 센서·행동 분석 실험 · 8.1 봉인 | RAW 저장 → ACK · ML0/ML1/ML2<br>폰 로컬 처리 · 모델 적용 기준 · 과거 서버 별도 | [사례집·그림](https://github.com/cheolgyu/kullchip-engineering-case-study) · [코드](docs/colazzang-kullchip.md) |
| 2026.06부터 | <a id="blink"></a>**BlinkRoll · BlinkPage**<br>눈동작으로 스크롤·페이지 넘김 | Android · MediaPipe/TFLite · 공통 눈 입력<br>서명·ABI·AAB 확인 | [설계·코드](docs/blink.md) |
| 2026.07부터 | <a id="munglog"></a>**MungLog**<br>집의 폰이 반려견 소리를 감지, 밖에서 확인 | YAMNet/TFLite · Rust API · PostgreSQL<br>GCP · Docker Compose · Cloudflare · Play | [설계·코드](docs/munglog.md) · [앱](https://play.google.com/store/apps/details?id=com.kullstudio.munglog) |
| 2026.08부터 | **BlinkGame**<br>시선으로 좌우 이동하는 게임 | Unity/C# · Android–Unity 브리지<br>공통 눈 입력 · 릴리스 산출물 검증 | [설계·코드](docs/blink.md) · [앱](https://play.google.com/store/apps/details?id=com.kullstudio.blinkgame) |
| 2026.08 | **KullMotion · KullMenu**<br>반려견 움직임 재생·개체 학습 / 재료 기반 레시피 탐색 | Android · Wear OS · 온디바이스 ML | 상세 미공개 |
| 2026.09부터 | **KullTrail**<br>실제 반려견 산책을 탐험·기록으로 연결 | Unity · Android · GPS 경로<br>개발 중 | 상세 미공개 |
| 2026.11 | **KullSound · KullFeedback · KullPixify**<br>소리 감지·개인화 / 피드백 / 픽셀 펫 SDK | Android · 온디바이스 오디오 · 피드백 API<br>기능별 SDK 개발·검증 | 상세 미공개 |

KullChip의 자동 행동 판정·상대 위치는 제품 기준에 미달해 중단했습니다. 과거 Rust/JNI·원격 서버와 최종 Phone/Wear 로컬 구조는 [사례집](https://github.com/cheolgyu/kullchip-engineering-case-study)에서 구분합니다.

<a id="gamebot-video"></a>

## Gamebot · 당시 실행 영상

**AI 코딩 에이전트 없이 혼자 라벨링·Darknet 학습·TFLite 변환·Android 적용·출시까지 진행했습니다.** 아래는 출시 후 종료한 서비스의 과거 실행 영상입니다.

<a href="https://www.youtube.com/watch?v=7n4ax93YGdg"><img src="https://i.ytimg.com/vi/7n4ax93YGdg/hqdefault.jpg" width="400" alt="Gamebot 바람의나라 과거 실행 영상 — 클릭하면 YouTube에서 재생"></a>

[바람의나라 실행 영상](https://www.youtube.com/watch?v=7n4ax93YGdg) · [라오킹 실행 영상](https://www.youtube.com/watch?v=iBO9y7JlAYw) · [왕좌의게임 실행 영상](https://www.youtube.com/watch?v=zg9mrhnAg3o)

## 코드로 더 살펴보기

[대표 프로젝트의 문제 → 설계 → 코드](docs/project-highlights.md)에는 배치 인터페이스·tx/rx·SQL, 객체 탐지 후 행동 결정, 워치 저장/ACK, 소리 감지 재전송, 눈 입력 이벤트 전달을 정리했습니다.

[전체 기술·배포·저장소 연대표](docs/project-timeline.md) · [공개 코드 발췌](evidence/README.md) · [원본 커밋·줄·해시](evidence/manifest.json)

<a id="ai-workflow"></a>

<details>
<summary>AI 에이전트 활용과 직접 맡은 일</summary>

Gamebot은 2020-2021년 AI 코딩 에이전트 없이 데이터 준비부터 Darknet 학습·변환·Android 적용과 출시를 혼자 진행했습니다. Stockbot의 원래 Rust 수집·API·AWS·Actions도 직접 구축했습니다. 2026년 Stockbot 후속 전환, KullChip·MungLog·Blink의 최근 구현·리팩터링·시험에는 AI 에이전트를 활용했습니다.

문제와 작업 범위·현장 데이터·설계 경계·평가 기준은 직접 정하고 결과의 채택·중단을 판단했습니다. 코드 리뷰·회귀 시험·실제 기기·배포 산출물을 구분해 확인합니다. 예를 들어 [학습에 같은 원본이 섞이는지 검사](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/munglog/source-split.kt#L8-L45)하고, [모델 계보가 다른 ML 입력을 거부](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/ml2-input-lineage.kt#L1-L42)하며, [이벤트의 전달·확인을 분리](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/blink/event-buffer.kt#L8-L59)합니다.

</details>

<details>
<summary>공개 자료의 범위와 검토 기준</summary>

Stockbot은 운영 식별값을 바꾼 공개 검토 사본이며, Gamebot과 주문 예제는 공개 원본의 commit/line 링크입니다. Stockbot 원본·개발 이력은 이력서의 연락처로 이메일을 알려 주시면 초대합니다. 이 허브의 `evidence/`는 비공개 원본에서 설명에 필요한 부분만 공개한 **실제 코드 발췌**입니다. [선별 코드 목록](evidence/README.md)과 [원본 커밋·줄·해시](evidence/manifest.json)를 함께 제공합니다. 생략된 의존성이 있어 발췌만으로 앱 전체를 실행할 수는 없습니다. 별도 KullChip 사례집의 독립 Rust bounded-sync 예제는 재구성한 설명용 예제로 구분합니다.

원본 발췌는 2026.11.02 검토 기준이며, 2026.11.30에 구성도·상세 사례집 링크와 2019년 주문 예제의 코드·설정 검토를 보강했습니다. 구현·과거 시험·출시·미완료 연구를 나눠 적었습니다. 개인 프로젝트 기간은 고용 경력과 별도입니다.

</details>
