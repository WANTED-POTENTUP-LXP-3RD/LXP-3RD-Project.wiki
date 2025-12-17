# Category Domain Overview(v.20251217)

Category 도메인의 설계 의도, 구조, 주요 정책 및 향후 계획 정리.

## 1. 개요 (Overview)
Category 도메인은 강좌(Course)의 분류 체계를 관리하는 도메인이다. `Category`를 Root Aggregate로 하며, 강좌의 효과적인 탐색과 분류를 위한 메타 데이터를 제공한다.

* **핵심 역할**: 강좌 분류 체계 정의 및 제공 (계층 구조 지원)
* **설계 원칙**: 조회 중심(Read-Heavy), 계층형 구조(Hierarchical)

## 2. 히스토리 및 설계 의도 (History & Design Rationale)

### 2.1 조회 전용 설계 (Query Focused)
* **Query UseCase 중심**: 현재 구조상 `CategoryQueryUseCase`만 존재하며, Command(생성/수정/삭제) 로직이 분리됨.
  * *이유*: 카테고리는 변경 빈도가 매우 낮고 조회가 압도적으로 많은 정적 데이터(Reference Data) 성격임.
* **읽기 최적화**: 트랜잭션을 `readOnly = true`로 설정하여 성능 확보.

### 2.2 계층 구조 (Hierarchy)
* **Depth & Ordering**: 단순 목록이 아닌 계층 구조(대분류 > 소분류)를 표현하기 위해 `depth`(깊이)와 `ordering`(정렬 순서) 필드 사용.

## 3. 엔티티 구조 (Entity Structure)

### 3.1 Category
분류 정보를 담는 핵심 엔티티.

* **구성 요소**:
  * **기본 정보**: `name` (카테고리 이름).
  * **계층 정보**:
    * `parentId`: 상위 카테고리 ID (Root인 경우 NULL).
    * `depth`: 카테고리 깊이 (1: 대분류, 2: 중분류 등).
    * `ordering`: 동일 레벨 내 정렬 순서.
  * **공통 필드**: `createdAt`, `updatedAt` (BaseTimeEntity 상속 추정).
* **주요 특징**:
  * Self-Referencing 구조 (자신의 ID를 parentId로 참조).

## 4. 아키텍처 (Architecture)

### 4.1 계층 구조
CQRS 패턴의 Query(조회) 부분만 우선 구현된 형태.

* **Presentation**: `CategoryController`
* **Application (UseCase)**:
  * `CategoryQueryUseCase`: 전체 카테고리 목록 조회, 계층별 조회 등.
* **Domain**: `Category`, `CategoryRepository`(Interface).
* **Infrastructure**: `CategoryJpaRepository`, `CategoryRepositoryImpl`.

### 4.2 주요 흐름
* **목록 조회**: Controller → CategoryQueryUseCase → Repository → DTO 변환(`CategoryResult`/`CategoryResponse`) → Client.

## 5. 향후 계획 (Roadmap & TODO)

1. **관리자 기능 (Back-office)**:
   * 카테고리 추가, 수정, 순서 변경, 삭제를 위한 `CategoryCommandUseCase` 및 Admin API 구현 필요.
2. **캐싱 (Caching)**:
   * 데이터 변경이 거의 없으므로 Redis 또는 Local Cache(Caffeine 등)를 적용하여 DB 부하 제거 및 응답 속도 최적화.
3. **계층 조회 최적화**:
   * 트리 구조 조회 시 N+1 문제 방지.
   * 전체 데이터를 한 번에 로딩(`findAll`)하여 애플리케이션 메모리에서 트리 구조로 조립하는 방식 고려.