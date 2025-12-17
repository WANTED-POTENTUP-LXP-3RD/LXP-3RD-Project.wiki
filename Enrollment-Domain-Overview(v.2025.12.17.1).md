Enrollment 도메인의 설계 의도, 구조, 주요 정책 및 향후 계획 정리.

## 1. 개요 (Overview)
Enrollment 도메인은 사용자의 '강좌 수강 등록' 상태를 관리하는 도메인이다. `Enrollment`를 Root Aggregate로 하며, 사용자가 특정 강좌에 접근할 권한이 있는지(Access Control)와 수강 생명주기를 관리한다.

* **핵심 역할**: 수강 등록/취소, 수강 권한 확인, 수강 완료 처리
* **설계 원칙**: 느슨한 결합(Loose Coupling), 외부 도메인(Course, Progress)과의 데이터 조합

## 2. 히스토리 및 설계 의도 (History & Design Rationale)

### 2.1 느슨한 결합 (Loose Coupling)
* **ID 참조 방식**: `Enrollment` 엔티티는 `User`나 `Course` 객체를 직접 참조(`@ManyToOne`)하지 않고, `userId`, `courseId` 값만 저장.
  * *이유*: 수강 내역은 독립적인 생명주기를 가지며, 타 도메인(User, Course)의 변경이 수강 이력 자체에 영향을 주지 않도록 격리. (예: 강좌가 삭제되어도 수강 이력 자체는 남아야 함).

### 2.2 어댑터 패턴을 통한 데이터 조합
* **Query 로직의 복잡성 해결**: 수강 목록 조회 시 '강좌 정보(제목, 썸네일)'와 '학습 진도율(%)'이 모두 필요함.
* **Port & Adapter**:
  * `CourseFinder`: 강좌 도메인에서 메타데이터 조회하는 Port.
  * `ProgressFinder`: 진도 도메인에서 학습률 조회하는 Port.
  * UseCase 계층에서 이들을 조합(Aggregation) : EnrollmentQueryUseCase에서 CourseFinder와 
    ProgressFinder를 통해 필요한 데이터를 가져와 조합(Aggregation)하여 완성된 DTO(EnrollmentDetail
    Result)를 반환합니다. 이는 Enrollment 도메인이 다른 도메인의 내부 구현에 직접 의존하지 않고 데이터를 가
    져올 수 있게 합니다.
## 3. 엔티티 구조 (Entity Structure)

### 3.1 Enrollment (Root Aggregate)
수강 등록 정보를 담는 핵심 엔티티.

* **구성 요소**:
  * **식별자**: 'id'(PK. Auto-increment), `studentId`, `courseId`.
  * **상태**: `status` (ENROLLED, CANCELED, COMPLETED, EXPIRED).
  * **시간 정보**: 'createdAt', 'updatedAt' 필드는 BaseAggregateRoot를 상속받아 가지고 있습니다. BaseAggregateRoot가 BaseTimeEntity 상속 받는 중. 'expiredAt' 필드는 EnrollmentCommandUseCase의 enroll() 메서드에서 LocalDateTime.now().plusYears(2)로 2년의 만료 기간이 설정되고 있습니다.
* **제약 사항**:
  * 복합 유니크 제약조건 (`uk_enrollment_user_course`): `(user_id, course_id)`
  * 동일 사용자가 같은 강좌를 중복 등록할 수 없음.

### 3.2 EnrollmentStatus (Enum)
* **ENROLLED**: 수강 중. (기본값)
* **CANCELED**: 수강 취소/환불.
* **COMPLETED**: 수강 완료 (진도율 100% 달성 시).
* **EXPIRED**: 수강 기간 만료.

## 4. 아키텍처 (Architecture)

### 4.1 계층 구조
* **Presentation**: `EnrollmentController`
* **Application (UseCase)**:
  * `EnrollmentCommandUseCase`: 등록(`enroll`), 취소(`cancel`).
  * `EnrollmentQueryUseCase`: 내 수강 목록 조회(진도율 포함).
* **Domain**: `Enrollment`, `EnrollmentRepository`.
* **Infrastructure**:
  * `EnrollmentJpaRepository`: DB 접근.
  * **Adapters**: `CourseFinderAdapter`, `ProgressFinderAdapter` (타 도메인 통신).

### 4.2 주요 흐름
* **수강 등록**:
  1. 결제 완료 또는 무료 수강 신청 시 `enroll()` 호출.
  2. 중복 등록 여부 체크 (`existsByUserIdAndCourseId`).
  3. `Enrollment` 엔티티 생성 및 저장 (`ACTIVE` 상태).
* **수강 목록 조회**:
  1. `Enrollment` 목록 조회.
  2. `courseId` 목록으로 `CourseFinder`를 통해 강좌 정보 Batch 조회 (N+1 방지).
  3. `Enrollment` ID 목록으로 `ProgressFinder`를 통해 진도율 Batch 조회.
  4. 데이터 병합 후 반환.

## 5. 향후 계획 (Roadmap & TODO)

1. **수료증 발급 (Certification)**:
  * `Progress`가 100%가 되어 `EnrollmentStatus`가 `COMPLETED`로 변경되는 시점에 수료증 발급 로직 연동.

## 6. 주의 사항
  * 성능 주의 : Enrollment 조회 시, CourseFinder나 ProgressFinder를 통한 외부 데이터 조회가 필수적이므로 성능에 민감할 수 있음. 특히 N+1 문제가 발생하지 않도록 Batch 조회가 중요함.
  * 상태 변경 로직 : EnrollmentStatus를 변경하는 로직은 반드시 Enrollment 애그리거트 내부의 메서드(예 : cancel(), completeEnrollment())를 통해서만 수행해야 함. 외부 서비스에서 상태를 직접 변경하려면 비즈니스 규칙이 깨질 수 있음.