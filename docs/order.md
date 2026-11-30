# TOGO 주문 예제 | Vue 고객·점주 웹과 Rust 주문 API 연결

[개인 개발 프로젝트 목록](../README.md) · [통합 실행 저장소](https://github.com/cheolgyu/order)

고객의 상품·옵션 선택부터 점주의 주문 확인·처리까지 연결한 **2019년 개인 개발 예제**입니다.

**Vue 2 · Nuxt 2 · Rust/Actix · PostgreSQL · WebSocket**

- **고객 화면:** 옵션 선택과 장바구니의 수량·금액을 연결했습니다. [Vuex 구현](https://github.com/cheolgyu/order-frontend-user/blob/4bac86c37a1b81368c05009c96c42ef44af4a92d/store/product.js#L42-L105)
- **주문·알림:** 주문 저장 뒤 매장에 알리고 점주 화면이 다시 조회하도록 구성했습니다. [저장 후 알림](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/src/api/v1/user/order/router.rs#L32-L76)
- **실행·배포 설정:** 개발용 Compose 6개 서비스와 CodeBuild 4개 경로를 나눴습니다. 아래 그림에서 구성을 볼 수 있습니다.

## 1. 전체 구성과 주문 데이터 흐름

```mermaid
flowchart LR
    CEO["점주 웹<br/>Vue 2 · Nuxt 2"] -->|상품·옵션 구성 / 주문 처리| API["Rust REST API<br/>Actix · Diesel"]
    User["고객 웹<br/>상품·옵션·장바구니"] -->|주문 요청| API
    API <-->|상품·주문·상태 기록| DB["PostgreSQL"]
    API -->|주문 저장 후 매장 알림| WS["Actix WebSocket 서버<br/>매장별 room"]
    WS -->|새 주문 메시지| CEO
    CEO -->|현재 주문 REST 재조회| API
    API --> FCM["FCM 호출 경로"]
```

점주 웹은 WebSocket 메시지를 받은 뒤 주문 데이터를 REST API에서 다시 읽습니다. 알림 전달과 주문 목록 조회를 나눈 구현입니다. [매장 room 가입](https://github.com/cheolgyu/order-frontend-ceo/blob/2b5545b9715bfd6fa430f5b17a378f49f434d486/store/ws.js#L12-L29) → [메시지 수신](https://github.com/cheolgyu/order-frontend-ceo/blob/2b5545b9715bfd6fa430f5b17a378f49f434d486/components/ws.vue#L20-L43) → [현재 주문 재조회](https://github.com/cheolgyu/order-frontend-ceo/blob/2b5545b9715bfd6fa430f5b17a378f49f434d486/store/order.js#L58-L74)에서 확인할 수 있습니다.

## 2. 저장소별 역할

<details>
<summary>고객·점주 웹, API, WebSocket, 실행 구성과 모바일 실험 · 저장소 6개</summary>


| 저장소 | 맡은 부분 | 확인한 구현 기술 |
| --- | --- | --- |
| [order](https://github.com/cheolgyu/order) | 여러 저장소를 함께 실행하는 구성 | Docker Compose, 별도 Nginx HTTPS 구성 |
| [order-backend-rust](https://github.com/cheolgyu/order-backend-rust) | 상품·주문·상태 REST API와 주기 작업 | Rust, Actix 1.0, Diesel 1.4, r2d2, PostgreSQL |
| [order-backend-websocket](https://github.com/cheolgyu/order-backend-websocket) | 매장 room 가입과 주문 알림 | Rust, Actix actor/WebSocket |
| [order-frontend-user](https://github.com/cheolgyu/order-frontend-user) | 고객 상품·옵션 선택, 장바구니, 주문 화면 | Vue 2, Nuxt 2, Vuex, Vuetify |
| [order-frontend-ceo](https://github.com/cheolgyu/order-frontend-ceo) | 점주 상품·옵션 편집, 현재 주문, 상태 처리 | Vue 2, Nuxt 2, Vuex, Vuetify |
| [order-frontend-react-native](https://github.com/cheolgyu/order-frontend-react-native) | 로그인·FCM·WebView 연동 실험 | React Native 0.61. 웹 주문 흐름과 구분한 후속 실험 |

기본 브랜치 커밋 기준으로 점주 웹은 2019.04부터, Rust API는 2019.05부터, 고객 웹은 2019.07부터 구현 기록이 있습니다. RN 구현은 2019.10–11이며 2020년 의존성 자동 갱신을 새 기능 개발 기간으로 세지 않았습니다. 당시 라이브러리 버전을 기준으로 보존된 코드입니다.

</details>

## 3. 무엇을 구현했는지 코드로 보기

<details>
<summary>상품·장바구니·주문·매장 알림·상태 처리·주기 작업의 코드 근거</summary>


| 구현 | 설계와 연결 | 고정 커밋 코드 |
| --- | --- | --- |
| 점주 상품·옵션 편집 | 상품·옵션 그룹을 공통 드래그 편집 UI로 조립. 중복 선택 방지, ID 목록 직렬화, 기본 옵션 가격 합산 | [드래그 UI](https://github.com/cheolgyu/order-frontend-ceo/blob/2b5545b9715bfd6fa430f5b17a378f49f434d486/components/contents/add/draggable/index.vue#L12-L76) · [선택과 가격 계산](https://github.com/cheolgyu/order-frontend-ceo/blob/2b5545b9715bfd6fa430f5b17a378f49f434d486/components/contents/add/draggable/index.vue#L243-L336) |
| 고객 장바구니 | 옵션 변경에 따른 금액 갱신, 상품 추가·삭제, 수량·총액 표시 | [Vuex 상태 계산](https://github.com/cheolgyu/order-frontend-user/blob/4bac86c37a1b81368c05009c96c42ef44af4a92d/store/product.js#L42-L105) · [장바구니 UI](https://github.com/cheolgyu/order-frontend-user/blob/4bac86c37a1b81368c05009c96c42ef44af4a92d/components/cart.vue#L3-L25) |
| 주문 저장 후 매장 알림 | Diesel에서 `insert_order` SQL 함수 호출, 저장 결과의 주문·매장 정보로 WebSocket·FCM 호출 | [주문 생성](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/src/api/v1/user/order/handler.rs#L12-L45) · [알림 연결](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/src/api/v1/user/order/router.rs#L32-L76) |
| 매장별 WebSocket | API의 HTTP push를 actor 메시지로 넘기고, 가입한 매장 room에 전달 | [push 처리](https://github.com/cheolgyu/order-backend-websocket/blob/bbe763b22f67c7d6fbe9c533ba20c77cfc0aceb2/src/main.rs#L61-L74) · [room 가입](https://github.com/cheolgyu/order-backend-websocket/blob/bbe763b22f67c7d6fbe9c533ba20c77cfc0aceb2/src/main.rs#L180-L188) |
| 주문 상태 처리 | 대기·수락·수령 상태별 검사·갱신과 상세 기록 | [상태 분기와 DB 갱신](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/src/api/v1/ceo/order_detail/handler.rs#L18-L82) |
| 주기 작업 | Actix Batch actor가 3초 주기로 미응답 주문 취소·수령 알림 후보 처리를 호출 | [두 작업 등록](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/src/batch/mod.rs#L20-L65) · [DB executor와 Batch 시작](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/src/main.rs#L84-L99) |

WebSocket 서버는 Actix chat 예제를 바탕으로 매장 알림에 맞게 확장한 코드입니다. 프레임워크와 actor 기반을 처음부터 독자 구현했다고 설명하지 않습니다.

</details>

## 4. Docker Compose: 6개 서비스를 한 환경으로 연결

```mermaid
flowchart TB
    Compose["기본 Docker Compose - 6개 서비스"]
    Compose --> API["Rust API"]
    Compose --> WS["WebSocket 서버"]
    Compose --> User["고객 Nuxt 웹"]
    Compose --> CEO["점주 Nuxt 웹"]
    Compose --> DB["PostgreSQL 11"]
    Compose --> Adminer["Adminer DB 관리 화면"]
    API --> DB
    Adminer --> DB
```

[기본 Compose](https://github.com/cheolgyu/order/blob/eaa21499e911f2fc38ef971ae3275bef6874cf45/docker-compose.yml#L3-L76)는 소스 bind mount, Rust watch·npm dev와 서비스별 포트를 연결합니다. [HTTPS 구성](https://github.com/cheolgyu/order/blob/eaa21499e911f2fc38ef971ae3275bef6874cf45/docker-compose.https.yml#L3-L90)에는 Nginx가 추가되어 7개 서비스가 됩니다. 이 검토에서 컨테이너를 실행하거나 현재 환경의 재현성을 검증하지는 않았습니다.

## 5. CodeBuild 설정 4개: 실행 이미지 2개와 정적 웹 2개

```mermaid
flowchart LR
    API["Rust API buildspec"] --> Image["Docker build / ECR push"]
    WS["WebSocket buildspec"] --> Image
    Image --> Def["imagedefinitions.json"]
    User["고객 Nuxt buildspec"] --> Generate["nuxt generate"]
    CEO["점주 Nuxt buildspec"] --> Generate
    Generate --> S3["S3 정적 업로드"] --> CDN["CloudFront invalidation"]
```

| 설정 | 확인할 코드 |
| --- | --- |
| API 이미지 build/push | [API buildspec](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/buildspec.yml#L3-L24) |
| WebSocket 이미지 build/push | [WebSocket buildspec](https://github.com/cheolgyu/order-backend-websocket/blob/bbe763b22f67c7d6fbe9c533ba20c77cfc0aceb2/buildspec.yml#L3-L24) |
| 고객 웹 정적 빌드·배포 | [고객 buildspec](https://github.com/cheolgyu/order-frontend-user/blob/4bac86c37a1b81368c05009c96c42ef44af4a92d/buildspec.yml#L3-L15) |
| 점주 웹 정적 빌드·배포 | [점주 buildspec](https://github.com/cheolgyu/order-frontend-ceo/blob/2b5545b9715bfd6fa430f5b17a378f49f434d486/buildspec.yml#L3-L15) |
| API 이미지의 빌드·실행 단계 분리 | [다단계 Dockerfile](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/ecr.run.Dockerfile#L9-L30) |
| 별도 API 배포 hook | [CodeDeploy appspec](https://github.com/cheolgyu/order-backend-rust/blob/174845985cef8448b4d30aead71baee1cb248ecf/appspec.yml#L3-L13) |

GitHub Actions workflow는 확인되지 않았습니다. CodeBuild 설정과 별도 CodeDeploy 스크립트가 있다는 범위이며, 둘이 하나의 자동 파이프라인으로 연결되어 성공했거나 무중단 배포를 검증했다는 뜻은 아닙니다.

## 6. 구현 범위와 남은 과제

- 고객·점주 UI, 주문 저장, 매장별 알림, 상태 처리와 개발·배포 설정을 연결한 개인 개발 예제입니다.
- 주문 입력 검증이 `true`로 남아 있고 고객이 보낸 가격을 모델에 넣는 경로가 있어 서버의 가격 재검증이 필요합니다. 상용 결제·정산 구현으로 설명하지 않습니다.
- 매장 주문번호의 `COUNT + 1`과 상태 갱신·상세 기록의 트랜잭션 경계는 보완 대상입니다. 동시 주문의 정합성·원자성을 보장한다고 주장하지 않습니다.
- FCM 호출과 RN 연동은 코드가 있는 범위이며, 현재 푸시 전달·실기기 동작을 재검증한 결과는 아닙니다.
- 이번 기록은 2026.11.30에 공개 소스·설정·Git 이력을 읽고 작성했습니다. 실제 사용자 규모·운영 성과나 현재 AWS 실행 상태는 확인하지 않았습니다.
