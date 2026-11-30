# 개인 개발 프로젝트

앱·서버·데이터 흐름을 연결하며 해결한 문제와 구현 근거를 정리했습니다.

프론트엔드·백엔드·Android 개발 포지션을 찾고 있습니다. **연락처** · [rb7480@naver.com](mailto:rb7480@naver.com)

<a id="시스템-구성도와-코드-바로-보기"></a>

## 구현 바로 보기

### 백엔드·웹

| 프로젝트 | 만든 것 | 살펴보기 |
| --- | --- | --- |
| **Stockbot Rust** | 주가 수집·배치·SQL 분석·WASM 조회 도구 | [구성도·코드](https://github.com/cheolgyu/stockbot-rust-portfolio#readme) · [PDF](pdf/stockbot.pdf) |
| **TOGO 주문 예제** | 고객·점주 Vue 웹과 Rust 주문 API·매장 알림을 연결한 개발 예제 | [구성도·코드](docs/order.md) · [저장소](https://github.com/cheolgyu/order) |

### Android·온디바이스 AI

| 프로젝트 | 만든 것 | 살펴보기 |
| --- | --- | --- |
| **ColaZZang → KullChip** | 가족 산책 기록·워치 센서·ML 실험. KullChip 8.1은 핵심 ML 제품 기준 미달로 봉인 | [설계·검증 사례집](https://github.com/cheolgyu/kullchip-engineering-case-study) · [PDF](pdf/colazzang-kullchip.pdf) |
| **Gamebot** | YOLO로 게임 화면을 탐지해 조작하는 Android 앱. 출시 후 종료 | [설계·코드](docs/gamebot.md) · [영상](https://www.youtube.com/@highserpot9648) |
| **MungLog** | 집의 폰에서 반려견 소리를 감지하고 밖에서 확인하는 앱 | [설계·코드](docs/munglog.md) · [PDF](pdf/munglog.pdf) |
| **Blink 3종** | 눈동작 스크롤·페이지 넘김·시선 좌우 이동 앱 | [설계·코드](docs/blink.md) · [PDF](pdf/blink.pdf) |

<a id="개발-시기와-프로젝트"></a>

## 전체 기록

- **[전체 개발 연대표 · 2019–2026](docs/project-timeline.md)** — 시기·기술·배포·영상과 tb_row·SDK·후속 프로젝트
- **[공개 코드 발췌와 출처](evidence/README.md)** · [원본 커밋·줄·해시](evidence/manifest.json)

<details>
<summary>대표 구현 코드 바로가기</summary>

- [Stockbot의 tx/rx 생산자·소비자](https://github.com/cheolgyu/stockbot-rust-portfolio/blob/27940257af4ed50fcdd3e262fbee2d316c07a06e/batch/src/job/bound/step_bound_upsert.rs#L34-L106)
- [Gamebot의 IoU NMS](https://github.com/cheolgyu/gamebot-common-background/blob/3338a8495375b693bcb6d94a711737d729aeccad/src/main/java/com/highserpot/tf/tflite/YoloV4Classifier.kt#L54-L91)
- [MungLog의 녹음 단위 학습·평가 분리](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/munglog/source-split.kt#L8-L45)
- [Blink의 이벤트 확인 대기열](https://github.com/cheolgyu/engineering-problem-solving-notes/blob/306f41cf6bb116e31b5b483ae028eec047bb4d57/evidence/blink/event-buffer.kt#L8-L59)

</details>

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
