강의 콘텐츠(동영상, 파일)의 관리 구조, 저장 전략 및 설계.

## 1. 개요 (Overview)
`LectureResource`는 강의(`Lecture`)의 실제 콘텐츠 데이터를 담당하는 엔티티다. 강의의 메타데이터(제목, 시간 등)와 물리적 파일 정보(경로, URL, 타입)를 분리하여 관리한다.

* **핵심 역할**: 강의 자료(동영상, 문서 등)의 메타데이터 관리 및 물리적 파일 연결
* **설계 원칙**: 메타데이터와 리소스의 분리, 저장소 추상화(Storage Abstraction)

## 2. 히스토리 및 설계 의도 (History & Design Rationale)

### 2.1 메타데이터와 리소스 분리
* **구조**: `Lecture`(1) ↔ `LectureResource`(N) (현재는 1:1로 사용되나 확장성 고려)
* **이유**:
  * 강의 내용 수정(제목 변경)과 파일 수정(영상 교체)의 라이프사이클이 다름.
  * 추후 하나의 강의에 여러 자료(영상 + 강의록 PDF + 실습 코드)를 붙일 수 있는 확장성 확보.

### 2.2 파일 관리 추상화 (Storage Abstraction)
* **Port & Adapter 패턴 적용**:
  * `FileStorage` 인터페이스를 통해 저장 로직을 추상화.
  * 현재는 `LocalFileStorage`로 구현되어 있으나, 코드를 수정하지 않고 `S3Storage` 등으로 교체 가능하도록 설계.

### 2.3 경로 생성 전략 (Path Generation)
* **전략 패턴**: `FilePathGenerator` 인터페이스 사용.
* **구조화된 경로**: `LectureResourceFilePathGenerator`를 통해 파일을 체계적으로 분류.
  * 포맷: `courses/{courseId}/sections/{sectionId}/lectures/{lectureId}/{uuid}_{filename}`
  * *이유*: 객체 스토리지(S3 등) 사용 시 폴더링 효과를 내고, 리소스의 소속을 경로만으로 파악하기 위함.

## 3. 엔티티 구조 (Entity Structure)

### 3.1 LectureResource
물리적 파일에 대한 메타 정보를 담는 엔티티.

* **구성 요소**:
  * **식별 정보**: `resourceType` (VIDEO, FILE 등), `originFileName`(원본 파일명).
  * **경로 정보**:
    * `fileKey`: 스토리지 내의 고유 식별자 (경로 포함).
    * `fileUrl`: 클라이언트 접근용 URL (CDN 또는 서명된 URL).
  * **설정 정보**: `isDownloadable` (다운로드 허용 여부).
* **연관 관계**: `Lecture`와 N:1 관계 (단, 생명주기는 `Lecture`에 종속).

### 3.2 ResourceType (Enum)
* **VIDEO**: 강의 동영상.
* **FILE**: 강의 자료 (PDF, ZIP 등).
* **LINK**: 외부 링크 (유튜브 등 - 추후 확장 대비).

## 4. 아키텍처 (Architecture)

### 4.1 파일 업로드 흐름
1. **요청**: 클라이언트가 파일과 함께 생성/수정 요청.
2. **검증**: `FileValidator`를 통해 확장자 및 용량 제한 검사.
3. **경로 생성**: `FilePathGenerator`가 저장될 고유 경로(`fileKey`) 생성.
4. **저장**: `FileStorage.save()`를 호출하여 물리적 저장 (로컬/S3).
5. **DB 저장**: 생성된 `fileKey`와 `fileUrl`을 `LectureResource` 엔티티에 저장.

### 4.2 주요 컴포넌트
* **Domain**: `LectureResource`, `ResourceType`.
* **Application**: `FileUploader`(Facade), `FileValidator`.
* **Infrastructure**:
  * `LocalFileStorage`: 로컬 디스크 저장 구현체.
  * `LectureResourceFilePathGenerator`: 도메인 규칙에 따른 경로 생성기.

## 5. 향후 계획 (Roadmap & TODO)

1. **클라우드 스토리지 이전**:
   * `LocalFileStorage`를 AWS S3 기반의 `S3Storage`로 교체.
   * `FileUploader` 로직은 유지한 채 인프라 계층만 변경.
2. **미디어 처리 파이프라인**:
   * 동영상 업로드 시 트랜스코딩(HLS/DASH) 서버로 작업 위임.
   * `LectureResource`에 인코딩 상태(`PENDING`, `PROCESSING`, `COMPLETE`) 필드 추가 필요.
3. **보안 강화**:
   * `fileUrl`을 퍼블릭 URL 대신 **Presigned URL**(시간 제한 접근)로 변경하여 무단 공유 방지.