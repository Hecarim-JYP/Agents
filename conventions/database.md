# 데이터베이스 컨벤션

스키마 설계와 DB 운영 표준. 쿼리 작성 스타일은 `sql.md`, 변경 관리는 `migration.md`, 컨테이너 운영은 `docker.md`를 따른다.

## 1. 기본

- 표준 DB: **MariaDB/MySQL**. 다른 DB를 채택할 경우 프로젝트 시작 시 결정하고 CLAUDE.md에 기록한다 (이 문서의 원칙은 동일 적용).
- **기초 테이블은 표준 스키마(`~/.claude/jyp/schemas/`)로 시작한다**: schema_migrations, 인증·권한(user/role/permission/login_history), 공통코드, 파일 메타, 감사 로그, (멀티테넌트 시) company — 새로 설계하지 말고 이 DDL을 프로젝트 첫 마이그레이션으로 복사·조정한다.
- 운영은 Docker 컨테이너 + named volume (docker.md 4절), 백업·복구 절차는 ops.md 6절.
- **지원 최소 버전: MariaDB 10.4+ / MySQL 8.0+** (근거: 구버전은 인덱스 키 한계가 767바이트라 utf8mb4 `VARCHAR(255)` UNIQUE 생성이 실패한다 — 최신 버전은 DYNAMIC 행 포맷 기본으로 3,072바이트). Docker로 DB를 직접 기동하므로(docker.md) 버전은 compose에서 고정한다.
  - 위는 **기술적 최저선**이다 — **신규 프로젝트는 지원 중인 LTS만** 쓴다 (general.md 8-1절): MariaDB는 compose 템플릿 값(12.3 LTS — 2029-06-12 종료), MySQL을 써야 하면 **9.7 LTS**(2034-04-30 종료 — 가장 새 LTS. 8.4 LTS는 2032-04-30 종료). MySQL 8.0은 2026-04-30에 지원이 끝났다. MariaDB 10.4·10.6도 종료.
  - 실측 2026-10-20: 스키마 26종이 MariaDB 11.4·12.3 LTS, MySQL 8.4·9.7 LTS에서 그대로 생성되고, MySQL 전용 차이(앱 계정 트리거 ERROR 1419, 같은 테이블 서브쿼리 UPDATE ERROR 1093, 중복 키 메시지의 `테이블.키이름` 형식)와 레시피 SQL 결과가 8.0 때와 같다.
- 문자셋·정렬: **`utf8mb4` / `utf8mb4_unicode_ci` 고정** (근거: utf8=utf8mb3은 3바이트까지만 저장하는 불완전 UTF-8이라 이모지·일부 한자에서 깨진다. `utf8mb4_0900_ai_ci`는 MariaDB에 없어 MySQL↔MariaDB 이관이 깨지므로 양쪽 지원되는 unicode_ci 채택).
  - `_ci`는 대소문자를 무시하고 비교한다 — 대소문자 구분이 필요한 컬럼(토큰, 외부 시스템 키 등)은 해당 컬럼만 `utf8mb4_bin`으로 예외 선언.
  - **`CHARSET`만 쓰고 `COLLATE`를 빼면 서버 설정이 적용되지 않는다** — MariaDB는 `DEFAULT CHARSET=utf8mb4`·컬럼 `CHARACTER SET utf8mb4`·`CONVERT(… USING utf8mb4)`에 `utf8mb4_uca1400_ai_ci`(MariaDB 전용)를 붙인다. 서버 기본이 `unicode_ci`여도 그렇다. 그 테이블은 MySQL로 옮길 수 없고, 기존 `unicode_ci` 컬럼과 비교·조인하면 정렬 규칙 혼합 오류가 난다. 아무것도 안 쓴 테이블만 서버 기본을 받는다 — 그래서 7절처럼 둘 다 적는다 (실측 2026-12-07: MariaDB 11.4.14·12.3.4 같은 결과, `character_set_collations` 기본값 때문).
- **커넥션 문자셋도 utf8mb4로 명시 (STRICT)**: 드라이버 풀 설정에 `charset: 'utf8mb4'` — 테이블만 utf8mb4이고 커넥션이 utf8이면 이모지 저장 시 `Incorrect string value` 에러 또는 깨짐이 발생한다.
- 시간대: 서버·DB·앱의 시간대를 하나로 통일하고(기본 `Asia/Seoul`) CLAUDE.md에 기록 — 저장은 `DATETIME`, 변환은 앱 계층에서.

## 2. 네이밍

| 대상 | 규칙 | 예시 |
|---|---|---|
| 테이블 | snake_case 단수형, 도메인 접두사 허용 | `ct_request`, `user_custom_setting` |
| 컬럼 | snake_case | `request_no`, `created_at` |
| PK | **`{테이블명}_id`** (전체 테이블명 + `_id`) | `ct_request_id`, `preservative_test_item_id` |
| FK 컬럼 | 참조 테이블의 PK 컬럼명 그대로 | 자식 테이블에 `ct_request_id` |
| 인덱스 | `idx_{테이블}_{컬럼}`, 유니크는 `uq_` 접두사 | `idx_ct_request_status`, `uq_ct_request_no` |

## 3. 공통 컬럼 (모든 업무 테이블 필수)

```sql
created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
created_by   BIGINT,
updated_at   DATETIME NULL ON UPDATE CURRENT_TIMESTAMP,
updated_by   BIGINT,
```

- 소프트삭제 대상 테이블은 추가로: `is_active TINYINT(1) NOT NULL DEFAULT 1`, `deleted_at`, `deleted_by` (규칙: sql.md 5절).
- **여러 사용자가 수정할 수 있는 업무 테이블은 `version INT NOT NULL DEFAULT 0` 추가 (STRICT)** — 낙관적 락으로 잃어버린 갱신을 막는다 (sql.md 8절). 단일 작성자만 다루는 로그성·이력성 테이블은 제외.

### 멀티테넌트 (다중 법인 — 시작 결정 체크리스트 항목)

멀티테넌트 여부는 프로젝트 시작 시 결정한다 — 나중에 스코프 컬럼을 전 테이블에 소급하는 비용이 크다.

- 테넌트 기준 테이블은 표준 스키마 `05_company.sql`로 시작한다 (멀티테넌트 프로젝트만 복사).
- **스코프 컬럼(`company_id`)을 모든 업무 테이블에 두고**, 조회 인덱스의 선두 컬럼으로 삼는다 (5절). `user`에도 필수 — 토큰 페이로드의 회사 ID(auth.md 2절)가 여기서 나온다.
- 스코프 값은 쿼리마다 **서버 신뢰값으로 강제 주입** (express.md/spring.md 5·6절, sql.md) — 클라이언트 전송값 사용 금지.
- 시작 시 함께 결정해 CLAUDE.md에 기록: ① 법인 간 로그인 ID 중복 허용 여부(user UNIQUE 범위), ② role·common_code를 전사 공통/법인별 중 어느 쪽에 둘지, ③ 전사 횡단 조회(그룹 관리자)가 필요한 역할과 그 권한 게이트.

## 4. 타입 규칙

- **금액·정밀 수치는 `DECIMAL`** — `FLOAT`/`DOUBLE` 금지 (근거: 부동소수점 오차로 합계가 안 맞는 버그).
- 불리언: `TINYINT(1)` 0/1.
- ID: `BIGINT UNSIGNED AUTO_INCREMENT` (드라이버 BigInt 직렬화 주의: express.md 7절). 외부에 노출하는 ID는 PK를 바꾸지 않고 별도 컬럼으로 둔다 — `public_id` + `ascii_bin` 콜레이션 (`features/public-id.md`).
- 상태·구분값: 매직 넘버 금지 — 코드 문자열 또는 공통코드 테이블 FK로. 의미는 스키마나 CLAUDE.md에 문서화.
- 날짜만 필요하면 `DATE`, 시각 포함은 `DATETIME`. 문자열로 날짜 저장 금지.

## 5. 인덱스·제약 (STRICT)

- WHERE/JOIN에 반복 사용되는 컬럼에 인덱스를 건다. 멀티테넌트는 `(scope_key, ...)` 복합 인덱스의 선두에 스코프 컬럼.
- **유일성은 DB의 UNIQUE 제약으로 보장한다** — 앱 검증만으로는 동시 요청 경쟁에서 뚫린다 (채번 규칙과 연계: sql.md 7절).
- **FK는 논리적(암묵적) 참조로만 관리한다 — FOREIGN KEY 제약을 선언하지 않는다 (2026-07-12 확정).** 관계는 컬럼 네이밍(참조 테이블 PK명 그대로)으로 표현하고, 정합성은 앱 계층이 책임진다: 저장 시 참조 대상 존재 검증(서비스 계층), 삭제 시 자식 데이터 확인(소프트삭제 체계와 결합). (근거: 소프트삭제 중심 설계에서는 물리 삭제가 드물어 제약의 실익이 작고, 마이그레이션·시드·테이블 재구성 시 순서 제약과 잠금이 운영 부담 — 대규모 서비스 실무의 일반적 선택.)
- ⚠ **FK 컬럼에는 인덱스를 직접 건다 (STRICT)** — FK 제약이 자동 생성해주던 인덱스가 사라지므로, 빼먹으면 JOIN 성능이 조용히 무너진다.
- 대량 테이블의 인덱스 추가·컬럼 변경 마이그레이션은 테이블 잠금 시간을 확인하고 배포 시간대를 조정한다.

## 6. 커넥션·운영

- 커넥션은 **풀(pool)로만** 사용하고, 풀 크기·타임아웃은 설정값으로 분리한다.
- 트랜잭션 커넥션 관리는 express.md 4절 (서비스 소유, 쿼리 함수는 conn pass-through).
- 운영 DB는 슬로우 쿼리 로그를 활성화하고, 배포 후 정기적으로 확인한다 (성능 문제의 조기 발견).
- canonical DDL 파일(테이블 원본 정의)을 저장소에 유지하고 마이그레이션과 동기화한다 (migration.md 5절).
- 운영 DB에 수동 쿼리로 데이터를 직접 수정하지 않는다 — 불가피하면 실행 전 백업 + 실행 쿼리를 changelog에 기록.

## 7. 테이블 생성 규칙 (DDL, STRICT)

- 테이블 생성·변경은 **반드시 마이그레이션 파일로** 한다 (migration.md) — DB 툴에서 즉석 CREATE 금지. 기초 테이블은 표준 스키마(1절) 복사로 시작.
- **모든 CREATE TABLE에 명시**: `IF NOT EXISTS`(멱등) + `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci`.
- **PK 없는 테이블 금지** — `{테이블명}_id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY`.
- 코드값·구분값 컬럼에는 인라인 주석으로 의미를 남긴다 (예: `-- '{module}.{action}' 형식`).

```sql
CREATE TABLE IF NOT EXISTS example_item (
    example_item_id  BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    example_id       BIGINT UNSIGNED NOT NULL,        -- 부모 FK
    item_name        VARCHAR(100) NOT NULL,
    status           VARCHAR(20)  NOT NULL DEFAULT 'PENDING',  -- common_code: ITEM_STATUS
    sort_order       INT NOT NULL DEFAULT 0,
    is_active        TINYINT(1) NOT NULL DEFAULT 1,
    version          INT NOT NULL DEFAULT 0,          -- 낙관적 락 (sql.md 8절)
    created_at       DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by       BIGINT,
    updated_at       DATETIME NULL ON UPDATE CURRENT_TIMESTAMP,
    updated_by       BIGINT,
    UNIQUE KEY uq_example_item_name (example_id, item_name),
    KEY idx_example_item_example_id (example_id, is_active)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

- 포맷: 컬럼명 + **공백 정렬** + 타입 (sql.md SELECT 컬럼 정렬과 동일 원칙). 순서 = PK → FK 컬럼 → 업무 컬럼 → 상태/플래그 → 공통 컬럼(3절), UNIQUE/KEY는 컬럼 뒤에 모아서. FOREIGN KEY 제약은 선언하지 않는다(5절) — 대신 FK 컬럼 인덱스 필수.

## 8. 타 DB 채택 시 (PostgreSQL / MSSQL / Oracle 등)

이 문서의 **원칙 층은 DB 무관**이다: 네이밍(2절), 공통 컬럼(3절), 타입 원칙(4절 — DECIMAL·매직넘버 금지), 논리 FK·UNIQUE(5절), 커넥션·운영(6절). **MySQL 구현 층**은 1절 문자셋·버전, 7절 DDL 문법, 표준 스키마(`~/.claude/jyp/schemas/`)다.

다른 DB를 채택하면 아래 매핑으로 구현 층을 치환한다:

| 항목 | MySQL/MariaDB (기준) | PostgreSQL | MSSQL | Oracle |
|---|---|---|---|---|
| 자동증가 PK | `AUTO_INCREMENT` | `GENERATED AS IDENTITY` | `IDENTITY(1,1)` | `IDENTITY` (12c+) |
| 불리언 | `TINYINT(1)` | `BOOLEAN` | `BIT` | `NUMBER(1)` |
| 문자 인코딩 | `utf8mb4` | DB 인코딩 `UTF8` | `NVARCHAR` / UTF-8 collation | `AL32UTF8` |
| `updated_at` 자동 갱신 | `ON UPDATE CURRENT_TIMESTAMP` | 트리거 또는 앱 계층 | 트리거 또는 앱 계층 | 트리거 또는 앱 계층 |
| 페이징 | `LIMIT ? OFFSET ?` | 동일 | `OFFSET…FETCH` | `OFFSET…FETCH` (12c+) |
| 바인딩 파라미터 | `:name` | `$1` | `@name` | `:name` |
| DDL 트랜잭션 | 암묵 커밋 (분리 필수) | **롤백 가능** | 롤백 가능 | 암묵 커밋 (분리 필수) |

채택 시점 조치 (auth.md 6절의 스택 매핑과 동일 패턴):
1. 표준 스키마를 해당 DB 문법으로 변환해 `schemas/{db}/`로 작성 (미리 만들어두지 않는다 — 성급한 추상화 방지).
2. migration.md의 DDL/DML 분리 근거 재검토 — PostgreSQL/MSSQL은 DDL도 롤백되므로 분리는 유지하되 이유가 달라진다.
3. 드라이버 고유 이슈 확인 — express.md의 BigInt `Number()` 변환은 mariadb/mysql2 드라이버 전용, pg/mssql은 별도 확인.
4. 확정 내용을 프로젝트 CLAUDE.md와 이 표에 반영한다.
- 작성 스타일의 살아있는 레퍼런스 = 표준 스키마(`~/.claude/jyp/schemas/*.sql`).
