# 변경 이력 — 2026-12-07

> 작업 베이스: 2026-10-29 커밋 9a0f793(Node 26 LTS 전환) 이후 — 9a0f793은 오늘 main에 반영했다.
> 핵심 주제: **① 버전 정책을 "검증된 최신"으로 ② MariaDB 12.3 LTS 전환 ③ 밀린 고정값 갱신(Spring Boot 4.2는 보류) ④ 주 1회 자동 갱신 예약**
> 사용자 결정: "노드랑 스프링 모두 최신 LTS를 따르도록, 다른 라이브러리도 마찬가지로" → 권장안(새 프로젝트 기본값 + 검증·짝 맞춤·자동 실행) 승인, MariaDB도 올림.

---

## 1. 버전 정책 개정 — general.md 8-1절

기존: "프로젝트 시작 시점에 지원 종료가 3년 이상 남은 LTS 중 가장 새것". Node는 LTS 기간이 약 30개월이라 이 조건을 만족하는 버전이 없었다(26도 진입 시점에 2.5년). MariaDB는 별도 판단으로 한 LTS 뒤(11.4)에 머물렀다.
변경: **LTS가 있으면 검증된 가장 새 LTS, 없으면 가장 새 정식 버전**(사전 릴리스 금지). 짝이 아직 대응하지 않거나 검증에서 동작이 달라진 것만 사유·기한을 적고 고정한다. 짝으로 움직이는 의존성은 함께 올린다. 적용 범위는 **새 프로젝트의 기본값(템플릿)**이고, 운영 중인 프로젝트는 지금처럼 지원 종료 6개월 전에 업그레이드를 계획한다.

- 판단 근거: main의 주간 버전 점검(verify.yml schedule)이 **11-09부터 5주 연속 실패**한 채 9건이 밀려 있었다. 라이브러리는 이미 "최신" 정책이었지만 실행이 안 됐다 → 정책만 넓히지 않고 갱신 자체를 주 1회 예약 작업으로 돌린다(4절).
- dev-rules 요약을 새 정책으로 바꾸고 요약 확인일을 2026-12-07로 올렸다. 8-1절 머리 표기를 `(MANDATORY, 2026-12-07 개정 — 2026-10-20 확정)`으로 해 check-rules-sync가 이 개정을 잡게 했다(이 검사는 괄호 안 첫 날짜만 읽는다).

**변경 파일**
- `conventions/general.md` — 8-1절 개정
- `rules/dev-rules.md` — 요약·확인일

---

## 2. MariaDB 11.4 → 12.3 LTS

12.3 LTS: 2026-05-28 출시, 최신 12.3.4, 지원 종료 **2029-06-12**(11.4는 2029-05-29). MySQL 호환 기준도 가장 새 LTS **9.7**(2034-04-30 종료)로 맞췄다. 2026-10-20 실측에서 스키마 26종이 9.7에서도 그대로 생성됐다. 출처는 endoflife.date 원본 데이터 저장소다(공식 API·endoflife.date는 프록시가 막음).

### 2-1. 실측 — 템플릿 그대로 조립(배포 모드), 같은 표본을 11.4.14와 12.3.4에 나란히

| 확인 | 결과 |
|---|---|
| db 서비스 헬스체크(`healthcheck.sh --connect --innodb_initialized`) | 12.3 healthy(12초) |
| 표준 스키마 29종(테이블 45개) 생성 | 둘 다 실패 0, `SHOW CREATE TABLE` 전체가 같다, 정렬 규칙 분포 같음 |
| 백업 → 복원 (2만 행 한글·이모지 + 프로시저) | 12.3: 백업 exit 0, 복원 exit 0, `CHECKSUM TABLE` 같음, 프로시저 복원 |
| 실패 경로 — 비밀번호 오류 / 기록 테이블 없음 / 디스크 기준 초과 / 디스크 가득 참(64KB tmpfs) | 두 버전 같은 종료 코드(2 / 1 / 1 + DISK_CHECK FAILED / 1, 남은 파일 없음), 출력 같음 |
| Flyway(템플릿 migrate 서비스, CLI 12.11.0) | 경고 없이 성공, 출력은 DB 버전 표기만 다름 |
| Node(mysql2 3.26.1) — 워커 DB 준비 SQL(root `CREATE DATABASE`·`GRANT`) + 앱 계정 한글·이모지 왕복 | 같음(인증 플러그인 mysql_native_password) |
| Spring(MariaDB JDBC 4.0.0) — 앱 계정 한글·이모지 왕복 | 같음 |

- 차이 하나: `mariadb` CLI의 기본 연결 문자셋이 11.4는 `utf8mb3`, 12.3은 `utf8mb4`다(UTF-8 로캘). 그래서 `docker exec … mariadb -e`로 이모지를 넣으면 11.4는 `ERROR 1366`, 12.3은 성공한다. 나아진 쪽이고 앱 드라이버는 문자셋을 직접 지정해 영향이 없다.
- 운영 중인 프로젝트는 옮기지 않는다(1절 적용 범위 — DB 메이저 업그레이드는 데이터 디렉터리 전환이라 지원 종료 일정에 맞춰 따로 계획).

### 2-2. 함께 기록한 함정 (11.4부터 같음)

`DEFAULT CHARSET=utf8mb4`·컬럼 `CHARACTER SET utf8mb4`·`CONVERT(… USING utf8mb4)`처럼 **COLLATE를 빼면** 서버 기본(`unicode_ci`)이 아니라 MariaDB 전용 `utf8mb4_uca1400_ai_ci`가 붙는다(`character_set_collations` 기본값). 그 테이블은 MySQL로 옮길 수 없고, 기존 컬럼과 비교하면 정렬 규칙 혼합 오류가 난다. 아무것도 안 쓴 테이블만 서버 기본을 받는다. database.md 문자셋 항목에 기록했다(표준 스키마는 둘 다 적어 영향 없음).

**변경 파일**
- `scaffolds/templates/docker-compose.yml`·`docker-compose.dev.yml`·`docker-compose.deploy.yml`(backup 서비스, Flyway 주석에 12.3 실측 추가)
- `scaffolds/default.md` — test.yml 서비스 이미지, CLAUDE.md 템플릿 지원 종료일 예시
- `conventions/docker.md` — 고정 원칙 예시
- `conventions/database.md` — 신규 프로젝트 LTS(MariaDB 12.3·MySQL 9.7), COLLATE 생략 함정
- `scripts/check-versions.mjs` — MariaDB 보류 삭제

---

## 3. 밀린 고정값 갱신 (check-versions 9건 → 0건, 보류 1건)

| 항목 | 이전 → 지금 | 비고 |
|---|---|---|
| Gradle (spring.md 생성 명령) | 9.8.2 → 9.9.3 | |
| Spotless | 8.10.4 → 8.12.0 | |
| Checkstyle | 14.3.0 → 14.5.0 | |
| QueryDSL(포크) | jpa·apt 7.7 → **jpa 7.8.2 + apt 7.8** | 포크는 모듈마다 패치를 따로 낸다(core 7.8.1, jpa 7.8.2, apt·codegen 7.8) — 같은 7.8 계열의 모듈별 최신이 짝 |
| osv-scanner (audit.yml 템플릿) | v2.7.0 → v2.7.1 | 받아서 실행 확인 |
| Playwright 이미지 (seo.md·pdf-output.md) | v1.64.1-noble → v1.65.2-noble | 한글 글꼴 구성 같음(WenQuanYi·Unifont), Node 26.14 |
| **Spring Boot** | 4.1.2 **유지 — 4.2.0 보류(~2027-01-31)** | 짝인 mybatis-spring-boot-starter 4.2가 아직 없다(최신 4.1.0). 템플릿 주석·check-versions `HOLDS`에 사유 |

- **Playwright 서술 정정**: seo.md는 "이미지의 Node 메이저는 태그가 정한다(v1.64.1-noble = Node 24.21)"였는데, **같은 태그가 지금 Node 26.13으로 다시 빌드돼 있었다**(2026-10-20 실측 24.21). 태그는 Playwright 버전만 고정한다 — Node가 중요하면 digest로 고정하라고 고쳤다.
- 실측 — Spring 템플릿 그대로 새 프로젝트(Gradle 9.9.3, Temurin 25.0.5.1 툴체인, 클래스 파일 major 69):
  - `spotlessApply` → `check` 통과(ArchitectureTest 3규칙 + 단위 테스트)
  - 위반 검출: 패키지 순환 → `noCycles()` 실패, 와일드카드 import → `[AvoidStarImport]`, 들여쓰기 → spotlessCheck 실패. 되돌리면 다시 통과
  - JPA·QueryDSL 선택지(b)를 켜면 apt 7.8이 Q클래스를 생성하고, jpa 7.8.2(+core 7.8.1)로 컴파일·`check` 통과
  - `config/header.txt`는 `$FILE` 자리표시자(`/* 파일명 : $FILE */`)로 spring.md ArchitectureTest의 헤더 형태가 그대로 나온다
- 기존 프로젝트로 옮기는 업그레이드 단계는 넣지 않는다 — 일상적인 버전 상향이라 1절 적용 범위 밖.

**변경 파일**
- `scaffolds/templates/build.gradle`, `conventions/spring.md`, `scaffolds/default.md`(osv-scanner), `conventions/features/seo.md`, `conventions/features/pdf-output.md`, `scripts/check-versions.mjs`(Boot 보류)

---

## 4. 주 1회 버전 갱신 예약 작업

"주간 버전 갱신 (검증된 최신)" — 매주 월요일 10:23 KST(주간 버전 점검 CI 직후), 이 세션으로 실행. 첫 실행 2026-12-14.
흐름: check-versions → 보류 사유 해소 확인(Boot 4.2 ↔ MyBatis 스타터) → 8-1절대로 갱신(짝 함께) → 저장소 CLAUDE.md "검증" 절대로 실측 → 기록·커밋·작업 브랜치 push·CI → **main은 반영하지 않고 보고**(사용자 승인 후).

---

## 5. 검증

| 확인 | 결과 |
|---|---|
| check-versions | 고정값 92건 / 낡음 0건 / 보류 1건(Boot 4.2) |
| check-refs · check-rules-sync | 통과 |
| verify-templates.sh | 통과 — 두 모드 compose 병합·변수 치환 |
| test-hooks · test-upgrade · test-eslint-templates | 통과 |
| install.sh | exit 0, 설치되는 바뀐 파일 12개 모두 저장소와 같음 |
| 인코딩 | 바꾼 파일에 BOM·CRLF 없음 |

---

## 커밋 코멘트

```
@@ 2026-12-07 @@
버전 정책을 "검증된 최신"으로 바꾸고 MariaDB 12.3 LTS·밀린 고정값 갱신

■ 정책
- general.md 8-1절: 가장 새 LTS(없으면 가장 새 정식), 사유 있는 보류만 허용, 새 프로젝트 기본값 범위

■ MariaDB 12.3 LTS
- 템플릿·문서 전환, 11.4와 나란히 실측(스키마·백업 복원·실패 경로·Flyway·mysql2·JDBC 동일)
- COLLATE 생략 시 uca1400이 붙는 함정 기록

■ 고정값 갱신
- Gradle 9.9.3·Spotless 8.12.0·Checkstyle 14.5.0·QueryDSL 7.8.x·osv-scanner 2.7.1·Playwright 1.65.2
- Spring Boot 4.2 보류(MyBatis 스타터 4.2 미출시)

■ 주 1회 갱신 예약 작업
```
