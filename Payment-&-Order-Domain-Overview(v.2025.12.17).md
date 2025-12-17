결제 및 주문 처리 시스템의 설계 의도, 구조, 주요 흐름 및 향후 계획 정리.

## 1. 개요 (Overview)
Payment 도메인은 사용자의 '구매 의도(Order)'를 '실제 거래(Payment)'로 확정 짓는 도메인이다. PG(Payment Gateway)사와의 연동을 통해 결제 유효성을 검증하고, 결제 완료 시 수강 등록(Enrollment) 프로세스를 트리거한다.

* **핵심 역할**: 주문 생성, 결제 검증(Verification), 수강 권한 부여 연동
* **설계 원칙**: 데이터 무결성(검증 중심), 외부 시스템 의존성 격리(Adapter 패턴)

## 2. 히스토리 및 설계 의도 (History & Design Rationale)

### 2.1 검증 기반 결제 (Verification First)
* **신뢰할 수 있는 서버 모델**: 클라이언트가 PG사에서 결제를 완료했다고 해서 바로 믿지 않음.
* **Flow**: `Prepare`(사전 검증) → `Client PG 결제` → `Confirm`(사후 검증) 단계로 구성.
  * *이유*: 클라이언트 위변조 방지 및 결제 금액 불일치(Discrepancy) 감지.

### 2.2 주문(Order)과 결제(Payment)의 분리
* **Order**: "무엇을 얼마에 사려고 하는가?" (장바구니, 가격, 상품 정보).
* **Payment**: "실제로 돈을 지불했는가?" (PG 거래 번호, 승인 시각, 결제 수단).
* **분리 이유**:
  * 결제 실패 시 주문은 유지하고 재시도 가능하게 함.
  * 하나의 주문에 대해 여러 번의 결제 시도(실패 이력 등)를 추적하기 위함.

### 2.3 포트 & 어댑터 (Ports & Adapters)
* **순환 참조 방지**: Payment 도메인은 `Order`와 `Enrollment` 도메인을 직접 알지 못함.
* **구현**:
  * `OrderQueryPort` / `OrderCommandPort`: 주문 정보 조회 및 상태 변경.
  * `EnrollmentCommandPort`: 결제 성공 시 수강 등록 처리.

## 3. 엔티티 구조 (Entity Structure)

### 3.1 Payment (Root Aggregate)
실제 결제 트랜잭션 정보를 담는 엔티티.

* **구성 요소**:
  * **연관 정보**: `orderId` (주문 ID), `userId` (구매자).
  * **PG 정보**: `paymentKey` (PG사 고유 거래 ID), `pgProvider` (TOSS, KAKAO 등).
  * **금액 정보**: `totalAmount` (실제 승인 금액).
  * **상태**: `status` (READY, DONE, CANCELED).
* **주요 로직**:
  * `Payment.create()`: 결제 이력 생성.

### 3.2 Order (Root Aggregate)
구매 내역을 관리하는 엔티티.

* **구성 요소**:
  * `userId`: 주문자.
  * `status`: `PENDING`(결제대기) → `PAID`(결제완료) → `CANCELLED`(취소).
  * `orderLines`: 주문 항목 목록 (강좌 ID, 가격).
* **특징**: `Course`의 가격 정보를 스냅샷 형태로 저장하여, 추후 강좌 가격이 변동되어도 주문 당시 가격을 보존.

## 4. 아키텍처 (Architecture)

### 4.1 결제 프로세스 (Transaction Script)
`PaymentCommandUseCase`가 전체 트랜잭션을 조율하는 Facade 역할을 수행.

1.  **결제 준비 (`preparePayment`)**:
    * 주문 유효성 확인.
    * 이미 처리된 주문인지 확인 (Idempotency).
2.  **결제 승인 (`confirmPayment`)**:
    * PG사 결제 검증 (결제된 금액 == 주문 금액).
    * `Payment` 엔티티 저장 (`DONE`).
    * `Order` 상태 변경 (`PENDING` → `PAID`).
    * `Enrollment` 생성 요청 (수강권 부여).

### 4.2 주요 컴포넌트
* **Domain**: `Payment`, `Order`, `OrderLine`.
* **Infrastructure**:
    * `PaymentRepository`, `OrderRepository`.
    * `OrderCommandAdapter`: 주문 상태 변경 구현체.
    * `EnrollmentCommandAdapter`: 수강 등록 구현체.

## 5. 향후 계획 (Roadmap & TODO)

1.  **PG사 연동 고도화**:
    * 현재는 검증 로직이 Mock 또는 단순화되어 있음.
    * 실제 PortOne(Iamport) 또는 Toss Payments API 연동 및 Webhook 처리 구현 필요.
2.  **환불 처리 (Refund)**:
    * 전액 환불 및 부분 환불 로직 구현.
    * 환불 시 `Enrollment` 상태(`ACTIVE` → `CANCELED`) 동기화 및 수강 권한 회수.
3.  **동시성 제어**:
    * 동일 주문에 대해 중복 결제 요청이 올 경우에 대한 분산 락(Distributed Lock) 적용 고려.
4.  **쿠폰 및 할인 가능성 고려**:
    * `Order` 생성 시 쿠폰 적용 로직 및 `Payment` 금액 차감 로직 추가.