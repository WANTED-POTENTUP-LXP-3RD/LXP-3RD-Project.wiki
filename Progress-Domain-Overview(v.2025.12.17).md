Progress 도메인의 설계 의도, 구조, 주요 정책 및 향후 계획 정리.

## 1. 개요 (Overview)
Progress 도메인은 수강생의 실제 학습 활동을 추적하고 기록하는 도메인이다. `Enrollment`(수강신청)와 `LectureResource`(강의자료)를 연결하여, 사용자가 어디까지 학습했는지(진도율)와 완료 여부를 관리한다.

* **핵심 역할**: 강의별/리소스별 진도율 계산, 학습 완료 처리, 최근 학습 지점 기록
* **설계 원칙**: 데이터 정합성 보장(유효한 수강권 확인), 세밀한 추적(Granular Tracking)

## 2. 히스토리 및 설계 의도 (History & Design Rationale)

### 2.1 역할 분리 (Separation of Concerns)
* **Enrollment vs Progress**:
  * `Enrollment`: "이 강의를 들을 수 있는가?" (접근 제어, 수강 기간)
  * `Progress`: "얼마나 들었는가?" (학습 시간, 완료 여부)
  * 이 둘을 분리함으로써, 수강 권한 로직과 학습 기록 로직이 섞이지 않게 설계함.

### 2.2 상세 추적 (Granular Tracking)
* **Resource 단위 기록**: 단순히 '강의(Lecture)'를 봤다가 아니라, 강의 내의 특정 '리소스(`LectureResource`)'를 얼마나(`watchedDuration`) 봤는지 기록.
* **이유**: 추후 하나의 강의에 영상, 퀴즈, 실습 등 여러 리소스가 붙을 경우를 대비하여 가장 작은 단위인 `LectureResource` 기준으로 진도를 매핑함.

## 3. 엔티티 구조 (Entity Structure)

### 3.1 Progress
개별 리소스에 대한 학습 상태를 담는 엔티티.

* **식별 관계**:
  * `enrollment`: 어떤 수강 내역에 속하는지 (수강생 식별).
  * `lectureResource`: 어떤 자료를 학습했는지 (콘텐츠 식별).
* **상태 정보**:
  * `watchedDuration`: 시청 시간 (초 단위).
  * `isCompleted`: 완료 여부 (동영상 100% 시청 또는 완료 버튼 클릭).
  * `lastWatchedAt`: 마지막 학습 일시 (이어보기 기능 지원용).
* **주요 로직**:
  * `updateProgress()`: 수강 만료 여부 및 재생 시간 유효성 검증 후 업데이트.
  * `calculateProgressRate()`: 전체 길이 대비 시청 비율(%) 계산.

## 4. 아키텍처 (Architecture)

### 4.1 계층 구조
* **Presentation**: `ProgressController`
* **Application (UseCase)**:
  * `ProgressCommandUseCase`: 진도 업데이트 (트랜잭션).
  * `ProgressQueryUseCase`: 학습 이력(Learning History) 조회.
* **Domain**: `Progress`, `ProgressRepository`.

### 4.2 주요 흐름
* **진도 업데이트 (`updateProgress`)**:
  1. `Enrollment` 유효성(본인 확인, 만료 여부) 검증.
  2. `watchedDuration`이 전체 길이를 초과하지 않는지 검증.
  3. 완료 조건(90% 이상 시청 등) 달성 시 `isCompleted = true` 처리.
* **학습 이력 조회 (`getLearningHistory`)**:
  1. `CourseFinder`를 통해 전체 커리큘럼(강의/리소스 목록) 조회.
  2. `ProgressRepository`에서 내 진도 데이터 조회.
  3. 두 데이터를 매핑하여 리소스별 진도율(`LectureProgressResult`) 조립.
  4. 전체 진도율(Overall Progress) 계산 및 마지막 학습 위치(`lastWatchedVideoId`) 반환.

## 5. 향후 계획 (Roadmap & TODO)

1. **이어보기 고도화**:
  * 현재는 마지막으로 본 리소스 ID와 시간만 저장.
  * 추후 디바이스별(PC/Mobile) 이어보기 연동 및 정밀한 타임스탬프 동기화 필요.
2. **부정 수강 방지**:
  * 비정상적으로 빠른 진도율 증가(API 조작 등)를 감지하는 로직 추가.
  * `watchedDuration` 업데이트 간격 제한(Throttling).
3. **통계 및 분석**:
  * 학습 패턴 분석(어느 구간에서 이탈이 많은지)을 위한 로그성 데이터 적재(Data Warehouse) 파이프라인 구축.