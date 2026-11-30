# 대표 프로젝트의 문제와 설계

[개발 연대기로 돌아가기](../README.md)

**반복 작업을 줄이는 앱, 수집한 데이터를 쓸 수 있게 만드는 시스템을 개발했습니다.**

주가 수집부터 SQL·배치·웹 조회까지, 게임 화면 학습부터 Android 자동 조작 앱 출시까지 연결한 개인 개발 기록입니다. 아래에서 **해결한 문제 → 설계 선택 → 실제 코드·실행 영상**을 따라볼 수 있습니다.

프론트엔드·백엔드·Android 개발 포지션을 찾고 있습니다. **연락처** · [rb7480@naver.com](mailto:rb7480@naver.com)

**바로 탐색하기** · [Stockbot](#stockbot) · [Gamebot 영상](#gamebot) · [KullChip](#kullchip) · [MungLog](#munglog) · [Blink](#blink) · [TOGO](#togo)

<a id="시스템-구성도와-코드-바로-보기"></a>

## 구현 바로 보기

<a id="백엔드웹"></a>
<a id="stockbot"></a>

### Stockbot Rust · 주가 수집을 분석과 운영 화면까지 연결

같은 종목도 기간·거래일 기준이 다르면 비교하기 어렵습니다. HTTP·파일로 수집한 주가·거래량을 가공하고, 기간별 통계와 배치 실행이력을 웹에서 조회하는 **개인 리서치 도구**를 만들었습니다.

```mermaid
flowchart LR
    In["HTTP · KRX 파일 수집"] --> Batch["Rust Job / Step<br/>tx → rx"]
    Batch --> DB["PostgreSQL<br/>원천 · 구간 · 집계"]
    DB --> API["Actix API<br/>utoipa / OpenAPI"]
    API --> Web["Yew / Rust WASM<br/>통계 · 배치 운영 조회"]
```

- **작업마다 실행 코드를 다시 만들지 않기:** Spring Batch를 참고해 [Batch·Job 계약](https://github.com/cheolgyu/stockbot-rust-portfolio/blob/27940257af4ed50fcdd3e262fbee2d316c07a06e/batch/src/utils/batch/batch.rs#L1-L60)과 Step의 read/process/write를 분리했습니다.
- **계산·저장을 분담하기:** [tx/rx 생산자·소비자](https://github.com/cheolgyu/stockbot-rust-portfolio/blob/27940257af4ed50fcdd3e262fbee2d316c07a06e/batch/src/job/bound/step_bound_upsert.rs#L34-L106)를 나누고, 용량 1 채널이 가득 차면 `send().await`가 빈자리를 기다리게 했습니다.
- **SQL에서 비교 기준 만들기:** [RANGE 파티션·거래일 RANK·LAG·기간별 집계](https://github.com/cheolgyu/stockbot-rust-portfolio/blob/main/docs/SQL_AND_SCHEMA.md)와 방향 구간 bound를 연결했습니다. 배치 실행시각·상태도 DB에 기록해 API·WASM 화면에서 조회합니다.
- **서로 다른 배포 경로 관리하기:** [공통 ARM64 Docker 빌드 → API·배치·스케줄러·WASM의 Actions 4개](https://github.com/cheolgyu/stockbot-rust-portfolio/blob/main/docs/CI_CD.md)로 나눴습니다. AWS의 ECR·S3·CodeDeploy와 EC2 실행·정지를 연결한 과거 구성입니다.

**원래 Rust 버전의 수집·배치·API·배포 기반은 AI 코딩 에이전트를 사용하기 전에 직접 구축했습니다.** Go·Spring 버전도 실험했고 최종 버전은 Rust입니다. 2026년 에이전트 보조 전환 작업은 구분해 기록했습니다.

**[전체 시스템·Docker 분기 그림 보기](https://github.com/cheolgyu/stockbot-rust-portfolio#readme)** · [SQL·운영 조회 개발 기록](stockbot.md) · [PDF](../pdf/stockbot.pdf)

---

<a id="android온디바이스-ai"></a>
<a id="gamebot"></a>

### Gamebot · 직접 학습한 YOLO를 Android 조작 앱으로 출시

게임의 보상 확인·팝업 닫기·가방 정리 같은 반복 조작을 줄이려고 만들었습니다. **2020–2021년, AI 코딩 에이전트 없이 혼자 라벨링·Darknet 학습·TFLite 변환·Android 적용·출시까지 진행했습니다. 출시 후 종료한 서비스입니다.**

<a href="https://www.youtube.com/watch?v=7n4ax93YGdg"><img src="https://i.ytimg.com/vi/7n4ax93YGdg/hqdefault.jpg" width="400" alt="Gamebot 바람의나라 과거 실행 영상 — 클릭하면 YouTube에서 재생"></a>

**[당시 실행 영상 보기 · 바람의나라](https://www.youtube.com/watch?v=7n4ax93YGdg)** · [다른 게임 실행 영상](https://www.youtube.com/@highserpot9648)

`영상·라벨 → Darknet → TFLite → 화면 캡처 → 객체 탐지 → 상태·행동 → 접근성 입력`

- **탐지한 버튼을 곧바로 누르지 않기:** [클래스별 IoU NMS](https://github.com/cheolgyu/gamebot-common-background/blob/3338a8495375b693bcb6d94a711737d729aeccad/src/main/java/com/highserpot/tf/tflite/YoloV4Classifier.kt#L54-L91)로 겹친 후보를 정리하고, [관측 창의 반복 일치 검사](https://github.com/cheolgyu/gamebot-common-background/blob/3338a8495375b693bcb6d94a711737d729aeccad/src/main/java/com/highserpot/tf/Target.kt#L233-L273)와 이전 행동으로 다음 입력을 결정했습니다.
- **모델 좌표를 실제 터치로 연결하기:** 캡처의 stride·padding, 화면 회전과 좌표 복원을 다뤘습니다. 공통 Android 라이브러리는 캡처·추론·입력을 맡고 게임별 앱은 패키지·모델·출시 단위를 나눴습니다.
- **처음 쓰는 도구를 실제 기기까지 가져가기:** [Darknet 실행 환경 질문](https://github.com/AlexeyAB/darknet/issues/5710)과 [자체 모델 추론 질문](https://github.com/hunglc007/tensorflow-yolov4-tflite/issues/103)에 당시 시행착오가 남아 있습니다.

**[학습·추론·입력 설계와 코드 보기](gamebot.md)** — 모델 패키징, 화면 버퍼, 자원 정리와 게임별 앱의 경계까지 정리했습니다.

## 이어서 살펴볼 설계

<a id="kullchip"></a>

### ColaZZang → KullChip · 산책 기록에서 워치 센서 분석으로

가족이 번갈아 반려견을 산책시키며 배변 위치와 앞선 기록을 공유하려고 시작했습니다. 휴대폰을 꺼내는 대신 워치로 마커를 입력하고, 이후 센서로 행동을 자동 기록하는 실험으로 확장했습니다.

**전송됐어도 저장됐다는 뜻은 아닙니다.** [휴대폰 저장 후 ACK](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/commit-before-ack.kt#L1-L20)를 보내야 워치의 미확인 묶음을 정리하도록 구성했습니다. ML0·ML1·ML2는 각기 다른 책임으로 나눴지만, 자동 행동·상대 위치는 제품 기준에 미달해 **KullChip 8.1에서 중단·봉인**했습니다.

[Phone/Wear·ACK·ML 구성도와 검증 사례집](https://github.com/cheolgyu/kullchip-engineering-case-study) · [PDF](../pdf/colazzang-kullchip.pdf)

<a id="munglog"></a>

### MungLog · 집의 폰이 듣고, 밖의 폰에서 확인

집에 남는 폰을 반려견 소리 알림기로 쓰는 앱입니다. Android 소리 감지부터 Rust API·PostgreSQL·알림과 웹 조회까지 연결했습니다.

**재전송 요청을 같은 작업으로 다루도록** [요청 ID별 잠금·응답 재사용](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/munglog/idempotency.rs#L8-L53)과 outbox를 나눴습니다. 개인화에서는 [같은 원본 녹음의 조각이 학습·평가에 섞이지 않게](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/munglog/source-split.kt#L8-L45) recordingGroup 단위로 분리했습니다.

[감지·재전송·알림·동기화 설계](munglog.md) · [Google Play](https://play.google.com/store/apps/details?id=com.kullstudio.munglog) · [PDF](../pdf/munglog.pdf)

<a id="blink"></a>

### Blink 3종 · 눈동작을 스크롤·페이지 넘김·게임 이동으로

**BlinkRoll은 스크롤, BlinkPage는 페이지 넘김, BlinkGame은 시선으로 좌우 이동**합니다. 공통 눈 입력을 Android 앱과 Unity 게임에 연결했습니다.

**오래된 눈 상태와 실행할 명령을 다르게 처리합니다.** 상태는 최신 값으로 교체하고, 명령은 [이벤트 ID·poll/confirm·유한 대기열](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/blink/event-buffer.kt#L8-L59)로 전달과 실행 확인을 구분했습니다.

[공통 엔진·Android–Unity 연결과 코드](blink.md) · [PDF](../pdf/blink.pdf)

<a id="togo"></a>

### TOGO · 고객 주문을 점주 화면까지 연결한 2019년 예제

고객·점주 Vue 웹, Rust API·WebSocket, PostgreSQL을 연결했습니다. [주문을 저장한 뒤 매장에 알리고](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/src/api/v1/user/order/router.rs#L32-L76), 점주 화면이 주문을 다시 조회하도록 나눴습니다.

**Compose 6개 서비스와 CodeBuild 4개 설정**의 분기 그림을 제공합니다. 상용 결제·정산이나 동시 주문 정합성 검증을 완료한 서비스가 아닌 개인 개발 예제입니다.

[주문 흐름·Compose·CodeBuild 그림과 코드](order.md) · [통합 실행 저장소](https://github.com/cheolgyu/order)

<a id="개발-시기와-프로젝트"></a>

## 전체 기록

- **[전체 개발 연대표 · 2019–2026](project-timeline.md)** — 시기·기술·배포·영상과 tb_row·SDK·후속 프로젝트
- **[공개 코드 발췌와 출처](../evidence/README.md)** · [원본 커밋·줄·해시](../evidence/manifest.json)

<a id="ai-workflow"></a>

<details>
<summary>AI 에이전트 활용과 직접 맡은 일</summary>

Gamebot은 2020-2021년 AI 코딩 에이전트 없이 데이터 준비부터 Darknet 학습·변환·Android 적용과 출시를 혼자 진행했습니다. Stockbot의 원래 Rust 수집·API·AWS·Actions도 직접 구축했습니다. 2026년 Stockbot 후속 전환, KullChip·MungLog·Blink의 최근 구현·리팩터링·시험에는 AI 에이전트를 활용했습니다.

문제와 작업 범위·현장 데이터·설계 경계·평가 기준은 직접 정하고 결과의 채택·중단을 판단했습니다. 코드 리뷰·회귀 시험·실제 기기·배포 산출물을 구분해 확인합니다. 예를 들어 [학습에 같은 원본이 섞이는지 검사](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/munglog/source-split.kt#L8-L45)하고, [모델 계보가 다른 ML 입력을 거부](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/kullchip/ml2-input-lineage.kt#L1-L42)하며, [이벤트의 전달·확인을 분리](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/blink/event-buffer.kt#L8-L59)합니다.

</details>

<details>
<summary>공개 자료의 범위와 검토 기준</summary>

Stockbot은 운영 식별값을 바꾼 공개 검토 사본이며, Gamebot과 주문 예제는 공개 원본의 commit/line 링크입니다. Stockbot 원본·개발 이력은 이력서의 연락처로 이메일을 알려 주시면 초대합니다. 이 허브의 `evidence/`는 비공개 원본에서 설명에 필요한 부분만 공개한 **실제 코드 발췌**입니다. [선별 코드 목록](../evidence/README.md)과 [원본 커밋·줄·해시](../evidence/manifest.json)를 함께 제공합니다. 생략된 의존성이 있어 발췌만으로 앱 전체를 실행할 수는 없습니다. 별도 KullChip 사례집의 독립 Rust bounded-sync 예제는 재구성한 설명용 예제로 구분합니다.

원본 발췌는 2026.11.02 검토 기준이며, 2026.11.30에 구성도·상세 사례집 링크와 2019년 주문 예제의 코드·설정 검토를 보강했습니다. 구현·과거 시험·출시·미완료 연구를 나눠 적었습니다. 개인 프로젝트 기간은 고용 경력과 별도입니다.

</details>
