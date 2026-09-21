# 🗃️ Data

## 🗃️ User

### 정의

User는 카카오 간편로그인을 통해 인증된 사용자를 표현하는 데이터이다.

카카오 계정의 고유 식별자(kakaoId)를 기준으로 저장되며, 하나의 User는 여러 개의 Todo를 가질 수 있다 (1:N).

#### 역할 및 요구사항

- 카카오 로그인 시 발급되는 사용자 식별자를 기준으로 사용자를 식별하고, DB에 없으면 새로 생성(upsert)한다.
- 로그인할 때마다 카카오 계정의 닉네임·프로필 사진을 최신 값으로 갱신한다.
- 하나의 User는 여러 개의 Todo를 소유할 수 있다 (1:N).
- User가 삭제되면 소유한 Todo도 함께 삭제된다 (Cascade).

### 필요 데이터 항목

Field | Type | Nullable | Description
-- | -- | -- | --
id | UUID / BIGINT | ❌ | User의 고유 식별자 (Primary Key)
kakaoId | VARCHAR | ❌ | 카카오 계정 고유 식별자 (Unique)
nickname | VARCHAR | ⭕ | 카카오 계정 닉네임
profileImage | TEXT | ⭕ | 카카오 계정 프로필 사진 URL
createdAt | TIMESTAMP | ❌ | User 최초 생성 일시
updatedAt | TIMESTAMP | ❌ | User 정보 최종 수정 일시


***

<details>
<summary>💻 Code</summary>

- [User Table] 코드 작업 이후 추가 예정
</details>
