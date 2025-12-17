Course 도메인의 설계 의도, 구조, 주요 정책 및 향후 계획 정리.

## 1. 개요 (Overview)
Course 도메인은 LMS(Learning Management System)의 핵심인 '강좌' 콘텐츠를 관리하는 도메인이다. 강좌(`Course`)를 Root Aggregate로 하여, 계층화된 커리큘럼 구조(`Section` > `Lecture`)와 학습 자원(`LectureResource`)을 총괄한다.

* **핵심 역할**: 강좌 생성 및 관리, 커리큘럼 구성, 강좌 발행(Publishing) 제어
* **설계 원칙**: Aggregate 패턴 준수, 상태 기반 생명주기 관리, 데이터 무결성 보장

## 2. 히스토리 및 설계 의도 (History & Design Rationale)

### 2.1 계층형 커리큘럼 구조
* **3단 구조 (Course - Section - Lecture)**:
  * 단순한 목록이 아닌 챕터(Section)와 강의(Lecture)로 이루어진 계층 구조를 채택하여 체계적인 학습 경험 제공.
  * **Aggregate 관리**: `Course`를 통해서만 하위 엔티티(`Section`, `Lecture`)의 생명주기를 관리하도록 설계하여 일관성 유지 (Cascade, OrphanRemoval 적용).

### 2.2 상태 기반 생명주기 (State Machine)
* **Status 도입**: `CourseStatus`를 통해 강좌의 노출 여부와 수정 가능 상태를 엄격히 제어.
  * **DRAFT**: 작성 중. 자유롭게 수정 가능.
  * **PUBLISHED**: 발행됨. 학생들에게 노출됨. 수정 제한(크리티컬한 메타데이터 등).
  * **DELETED**: 삭제됨 (Soft Delete).
* **발행 검증 (`publish()`)**: `PUBLISHED` 상태로 전환 시 커리큘럼의 완성도(섹션 존재 여부, 강의 리소스 유무 등)를 도메인 레벨에서 검증.

### 2.3 성능 최적화
* **Batch Size 적용**: `Section.lectures`, `Lecture.lectureResources` 컬렉션 조회 시 N+1 문제를 완화하기 위해 `@BatchSize` 적용.
* **CQRS 적용**:
  * **Command**: 강좌 생성/수정/발행 등 상태 변경 로직. 파일 업로드 처리 포함.
  * **Query**: 조회 전용. `UserQueryPort`, `CategoryQueryPort` 등을 통해 타 도메인(강사명, 카테고리명) 데이터를 조합하여 DTO로 반환.

## 3. 엔티티 구조 (Entity Structure)

### 3.1 Course (Root Aggregate)
강좌의 메타데이터와 전체 생명주기를 관리하는 Root Entity.

* **구성 요소**:
  * **기본 정보**: `title`, `description`, `summary`, `price`, `thumbnailUrl`.
  * **분류**: `instructorId` (강사 ID), `categoryId` (카테고리 ID), `courseLevel` (난이도).
  * **상태**: `courseStatus` (DRAFT / PUBLISHED / DELETED).
  * **하위 요소**: `List<Section>` (1:N, Cascade ALL).
* **주요 로직**:
  * `publish()`: 발행 처리 및 유효성 검증.
  * `validateOwner(userId)`: 강좌 소유권 확인.

### 3.2 Section
커리큘럼의 대단원(챕터)을 나타내는 엔티티.

* **구성 요소**:
  * `title`: 섹션 제목.
  * `orderIndex`: 섹션 순서 관리.
  * `lectures`: 소속 강의 목록 (1:N).
* **특징**: `Course` 내에서 순서가 중복되지 않도록 검증 로직 포함.

### 3.3 Lecture & LectureResource
실제 학습 콘텐츠 단위.

* **Lecture**:
  * 강의 메타데이터 (`title`, `totalDurationSeconds`, `isPreview`, `orderIndex`).
* **LectureResource**:
  * 실제 미디어 파일 정보 (`fileUrl`, `fileKey`, `resourceType`).
  * 스트리밍 URL, 다운로드 가능 여부 등 관리.

## 4. 아키텍처 (Architecture)

### 4.1 포트 & 어댑터 (Ports & Adapters)
강좌 도메인은 독립적이지만 조회 시 타 도메인 정보가 필수적이므로, Outbound Port를 통해 의존성을 격리.

* **UserQueryPort**: 강사 이름 조회.
* **CategoryQueryPort**: 카테고리 계층 경로(Breadcrumb) 조회.
* **EnrollmentQueryPort**: 수강생 수, 수강 여부 확인.

### 4.2 주요 흐름
* **강좌 발행**:
  1. `CourseCommandUseCase.publishCourse` 호출
  2. `Course.publish()` 실행 → 도메인 내부 검증(빈 강의 확인 등)
  3. 검증 통과 시 상태 변경 (`DRAFT` → `PUBLISHED`)
* **강좌 상세 조회**:
  1. `CourseQueryUseCase`
  2. `CourseRepository` (강좌 정보) + `Ports` (강사, 카테고리, 수강정보) 병렬/순차 조회
  3. `CourseDetailResult` 조립 및 반환

## 5. 향후 계획 (Roadmap & TODO)

1. **미디어 처리 고도화**:
   * 현재는 단순 파일 업로드/URL 저장 방식.
   * **동영상 인코딩/트랜스코딩**: 다양한 해상도 지원 및 HLS 스트리밍 적용 필요.
2. **검색 기능 강화**:
   * 단순 DB `Like` 검색에서 **Elasticsearch** 등을 도입하여 전문 검색(Full-text Search) 및 필터링 성능 개선.
3. **리뷰 및 평점**:
   * 강좌에 대한 수강생 피드백 시스템(별점, 후기) 추가 및 `Course` 엔티티 연동.
4. **통계 데이터 정합성**:
   * 수강생 수(`studentCount`) 등을 실시간 쿼리에서 이벤트 기반의 집계 필드(반정규화)로 변경 고려.
5. **순서 변경 기능**:
   * 섹션 & 강의 순서 변경 기능 구현 필요
6. **썸네일 사진 & 동영상 업로드 위치 수정**:
   * 썸네일 사진이나 동영상을 현재 로컬에 저장하고있습니다. 외부 스토리지로 변경 고려
   * 내 애기들 잘 부탁한다!!