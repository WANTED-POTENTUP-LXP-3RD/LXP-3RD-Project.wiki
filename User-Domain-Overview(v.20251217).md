User 도메인의 설계 의도, 엔티티 구조, 주요 정책 및 향후 로드맵 정리.

## 1. 개요 (Overview)
사용자 관리 및 인증/인가
 `User`를 Root Aggregate로 하여 역할(`Role`) 및 상태(`UserStatus`)를 관리하며, 인증 시스템(Auth)과 밀접하게 연동.

* **핵심 역할**: 사용자 생애 주기 관리 (가입, 정보 수정, 탈퇴), 권한 부여 및 회수
* **설계 원칙**: CQRS 패턴 적용, 불변성 지향, 단방향 연관관계

## 2. 히스토리 및 설계 의도 (History & Design Rationale)

### 2.1 연관관계 설계
* **User ↔ Role 단방향 매핑**: `User` → `Role`의 1:N 단방향 관계로 설계.
    * *이유*: Role 입장에서 User를 역참조할 일이 없으며, 순환 참조 방지 및 결합도를 낮추기 위함.
* **Fetch Join 활용**: User 조회 시 권한 확인이 빈번하므로 N+1 문제 방지를 위해 `@EntityGraph` 및 Fetch Join을 적극 활용.

### 2.2 인증/인가 구조
* **JWT 기반 Stateless 인증**: 세션을 사용하지 않고 Access/Refresh Token 구조를 채택.
* **커스텀 어노테이션 도입**: 비즈니스 로직의 가독성을 위해 AOP 기반 어노테이션을 구현
    * `@Authenticated`: 인증된 사용자 정보(ID 또는 UserInfo) 주입
    * `@UserInfo`: 사용자 정보(ID 또는 UserInfo) 주입
    * `@InstructorOnly`: 강사 권한이 필요한 API에 대한 접근 제어

### 2.3 데이터 관리 정책
* **Soft Delete**: 데이터 보존 및 감사(Audit)를 위해 `deletedAt` 필드를 사용합니다. 실제 DB 삭제 대신 논리적 삭제 처리.
* **불변성(Immutability)**: 생성 후 변경되면 안 되는 필드(`createdAt`, `roleType` 등)에 `updatable = false`를 적용.

## 3. 엔티티 구조 (Entity Structure)

### 3.1 User (Root Aggregate)
사용자 핵심 정보를 담는 Root Entity.

* **구성 요소**:
    * **기본 정보**: 이름, 닉네임, 이메일, 전화번호, 비밀번호
    * **상태(UserStatus)**: PENDING(가입대기) → ACTIVE(활동) → INACTIVE(휴면) → WITHDRAWN(탈퇴)
    * **권한(Roles)**: `Role` 엔티티와 1:N 관계 (Cascade ALL)
* **주요 특징**:
    * 이메일 유니크 제약 조건 (`uk_user_email`)
    * 정적 팩토리 메서드(`createUser`)를 통해 생성 시 기본 `STUDENT` 권한 자동 부여

### 3.2 Role
사용자의 권한(역할)을 관리하는 엔티티.

* **구성 요소**:
    * **RoleType**: STUDENT(학생), INSTRUCTOR(강사), ADMIN(관리자)
    * **매핑 정보**: User ID (단방향)
* **제약 사항**:
    * 복합 유니크 인덱스: `(user_id, role_type)` 적용. 
    * 동일 유저가 같은 권한을 중복으로 보유할 수 없음.

## 4. 아키텍처 (Architecture)

### 4.1 계층 구조
CQRS 패턴을 적용하여 명령(Command)과 조회(Query) 책임을 분리.

* **Presentation**: `UserController`, `AuthController`
* **Application (UseCase)**:
    * `UserCommandUseCase`: 생성, 수정, 삭제, 권한 부여 (Transactional)
    * `UserQueryUseCase`: 조회 전용 (`readOnly = true`, 스냅샷/변경감지 제외로 성능 최적화)
* **Domain**: `User`, `Role`, `UserRepository`(Interface)
* **Infrastructure**: `UserJpaRepository`, `UserRepositoryImpl`

### 4.2 주요 흐름
* **조회**: Controller → UserQueryUseCase (DTO 변환) → Repository
* **인증**: Filter → AuthenticatedArgumentResolver → Controller

## 5. 향후 계획 (Roadmap & TODO)

현재 프로토타입 단계에서 프로덕션 레벨로 가기 위한 개선 필요 사항.

1.  **보안 강화**:
    * 비밀번호 암호화 로직 고도화
    * Refresh Token 저장소 Redis 이관 (현재는 In-Memory Map 사용)
2.  **정책 정교화**:
    * **권한 재부여 문제 해결**: 현재 `Role` Soft Delete 후 재부여 시 Unique Constraint 충돌 발생 가능성. (Unique 제약 해제 또는 물리 삭제 고려)
    * **가입 프로세스**: `PENDING` 상태에서 이메일 인증을 거쳐 `ACTIVE`로 전환되는 로직 구현
3.  **Auditing**:
    * 변경 이력(누가 언제 권한을 변경했는지)에 대한 상세 로깅 시스템 추가
    * 로그인/로그아웃 이력 관리 필요
4.  **어노테이션 권한 구분**: 
    * @UserInfo 어노테이션은 비로그인 사용자도 허용하되(비로그인 사용자의 경우 사용자 정보 null 혹은 로그인 여부 필드에 false 반영하는 식으로 진행할 예정 ) 
    * @Authenticated 어노테이션은 로그인 사용자만 허용.