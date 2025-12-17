Enrollment 도메인의 설계 의도, 구조, 주요 정책 및 향후 계획 정리.

## 1. 개요 (Overview)
Enrollment 도메인은 사용자의 '강좌 수강 등록' 상태를 관리하는 도메인이다. `Enrollment`를 Root Aggregate로 하며, 사용자가 특정 강좌에 접근할 권한이 있는지(Access Control)와 수강 생명주기를 관리한다.

* **핵심 역할**: 수강 등록/취소, 수강 권한 확인, 수강 완료 처리
* **설계 원칙**: 느슨한 결합(Loose Coupling), 외부 도메인(Course, Progress)과의 데이터 조합

## 2. 히스토리 및 설계 의도 (History & Design Rationale)

### 2.1 느슨한 결합 (Loose Coupling)
* **ID 참조 방식**: `Enrollment` 엔티티는 `User`나 `Course` 객체를 직접 참조(`@ManyToOne`)하지 않고, `userId`, `courseId` 값만 저장.
  * *이유*: 수강 내역은 독립적인 생명주기를 가지며, 타 도메인의 변경이 수강 이력 자체에 영향을 주지 않도록 격리. (예: 강좌가 삭제되어도 수강 이력은 남아야 함).

### 2.2 어댑터 패턴을 통한 데이터 조합
* **Query 로직의 복잡성 해결**: 수강 목록 조회 시 '강좌 정보(제목, 썸네일)'와 '학습 진도율(%)'이 모두 필요함.
* **Port & Adapter**:
  * `CourseFinder`: 강좌 도메인에서 메타데이터 조회.
  * `ProgressFinder`: 진도 도메인에서 학습률 조회.
  * UseCase 계층에서 이들을 조합(Aggregation)하여 완성된 DTO(`EnrollmentDetailResult`)를 반환.

## 3. 엔티티 구조 (Entity Structure)

### 3.1 Enrollment (Root Aggregate)
수강 등록 정보를 담는 핵심 엔티티.

* **구성 요소**:
  * **식별자**: `userId`, `courseId`.
  * **상태**: `status` (ACTIVE, CANCELED, COMPLETED).
  * **시간 정보**: `enrolledAt`(등록일), `completedAt`(수료일).
* **제약 사항**:
  * 복합 유니크 제약조건 (`uk_enrollment_user_course`): `(user_id, course_id)`
  * 동일 사용자가 같은 강좌를 중복 등록할 수 없음.

### 3.2 EnrollmentStatus (Enum)
* **ACTIVE**: 수강 중. (기본값)
* **CANCELED**: 수강 취소/환불.
* **COMPLETED**: 수강 완료 (진도율 100% 달성 시).
* **EXPIRED**: 수강 기간 만료 (추후 도입 예정).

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
2. **수강 기한 제한**:
  * 현재는 무제한 수강(`Lifetime Access`).
  * 추후 `expiredAt` 필드를 추가하여 기간제 수강권 기능 구현 필요.
3. **대량 등록 (Bulk Enrollment)**:
  * B2B 기업 교육 등을 위해 엑셀 업로드 등을 통한 일괄 수강 등록 기능.