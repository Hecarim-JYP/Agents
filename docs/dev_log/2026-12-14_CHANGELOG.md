# 변경 이력 — 2026-12-14

> 작업 베이스: 2026-12-07 커밋 aee1ad9(main) 이후.
> 주간 버전 갱신 예약 작업의 첫 실행(2026-12-07 사용자 결정 — general.md 8-1절 "검증된 최신").
> 핵심 주제: **① 보류가 같은 계열의 패치까지 가리던 check-versions 빈틈 ② Spring Boot 4.1.3·Gradle 9.9.4·Playwright 1.66.0 ③ 429 재시도**

---

## 1. check-versions — 보류는 계열 밖만 가린다 (fix)

기존: `HOLDS` 항목은 그 고정값의 모든 새 버전을 가렸다. Spring Boot 4.2.0을 보류하자 같은 4.1 계열의 패치 **4.1.3**도 알리지 않았다(주간 점검 출력은 "4.1.2 → 4.2.0 보류"뿐). 보안 패치가 조용히 밀리는 구조였다.
변경: 보류 항목에 `line`(머무는 계열, 예 `'4.1'`)을 둔다. 보류 중에도 그 계열 안의 최신 패치보다 낮으면 `✗ … → 4.1.3 (보류 계열 4.1.x 안의 최신 — 4.2.0는 보류)`로 실패한다. Maven Central·Gradle Plugin Portal에서 버전 목록을 읽는 종류(`gradle-plugin`·`maven`)에 적용했다.

또 Maven Central의 **429(요청 과다)** 때문에 오늘 첫 실행에서 ArchUnit 조회가 실패했다(버전과 무관). 기존 재시도는 1·2초 간격이라 다시 429가 났다. 429면 `Retry-After`(없으면 5초씩 늘려, 최대 30초)만큼 기다리고 시도 횟수를 4번으로 늘렸다.

**변경 파일**
- `scripts/check-versions.mjs` — `mavenVersions`·`LINE_VERSIONS`, 보류 계열 판정, Boot 보류에 `line: '4.1'`, 429 대기

---

## 2. 주간 갱신

| 항목 | 이전 → 지금 | 비고 |
|---|---|---|
| Spring Boot | 4.1.2 → **4.1.3** | 4.1 계열 안의 패치. 4.2.0은 계속 보류 — MyBatis 스타터는 아직 4.1.0(2026-12-14 확인). Spring Framework 7.0.11·Hibernate 7.4.15·MariaDB 드라이버 3.5.11로 올라가고 Flyway 12.4.0·Tomcat 11.0.27은 같다 |
| Jackson 보안 패치 덮어쓰기 | `ext['jackson-bom.version'] = '3.1.8'` → **삭제** | Boot 4.1.3이 3.1.8을 관리한다 — 남겨 두면 다음 Boot 갱신 때 더 새 버전을 끌어내린다. 지금 템플릿에 덮어쓰기 없음 |
| Gradle (spring.md 생성 명령) | 9.9.3 → 9.9.4 | |
| Playwright 이미지 (seo.md·pdf-output.md) | v1.65.2-noble → v1.66.0-noble | Node 26.15.0, Chromium 160 |

### 실측

| 확인 | 결과 |
|---|---|
| Spring 템플릿 그대로(Gradle 9.9.4, Temurin 25 툴체인) | `clean check` 통과(ArchitectureTest 3규칙 + 단위 테스트). 덮어쓰기 없이 jackson-databind가 3.1.8로 해석 |
| 위반 검출 | 패키지 순환 → `noCycles()` 실패, 와일드카드 import → `[AvoidStarImport]`, 들여쓰기 → spotlessCheck 실패, 되돌리면 통과 |
| JPA·QueryDSL 선택지(b) | Q클래스 생성, `check` 통과 |
| Playwright v1.66.0-noble 이미지 | Node 26.15.0, 브라우저 chromium-1259·firefox-1586·webkit-2405, 한글 지원 글꼴은 이전과 같음(WenQuanYi·Unifont — pdf-output.md 서술 그대로 사실). 이미지 안에서 `playwright@1.66.0`으로 Chromium 렌더링(한글 제목·본문)과 `page.pdf` 출력 정상 |

**변경 파일**
- `scaffolds/templates/build.gradle` — Boot 4.1.3, Jackson 덮어쓰기 삭제, 검증 기록, 보류 확인일
- `scaffolds/templates/docker-compose.deploy.yml` — Flyway 주석(Boot 4.1.3도 12.4.0)
- `conventions/spring.md` — Gradle 9.9.4
- `conventions/features/seo.md`·`pdf-output.md` — Playwright v1.66.0-noble, 현재 태그의 Node 버전

---

## 3. 검증

| 확인 | 결과 |
|---|---|
| check-versions | 고정값 91건 / 낡음 0건 / 보류 1건(Boot 4.2) — 덮어쓰기 1건이 빠져 92→91 |
| check-refs · check-rules-sync | 통과 |
| verify-templates.sh | 통과 |
| test-hooks · test-upgrade · test-eslint-templates | 통과 |
| install.sh | exit 0, 설치되는 바뀐 파일이 저장소와 같음 |
| 인코딩 | 바꾼 파일에 BOM·CRLF 없음 |

- 예약 작업은 작업 브랜치까지만 push했다(main은 사용자 승인 후). main 반영: 2026-12-14 02:07 UTC push(aee1ad9 → 2e9329a), main CI(verify·verify-windows·template-audit) 통과.

---

## 커밋 코멘트

```
@@ 2026-12-14 @@
주간 버전 갱신 — Boot 4.1.3·Gradle 9.9.4·Playwright 1.66.0, check-versions 보류 계열·429 재시도

■ check-versions
- 보류(line)는 계열 밖 새 버전만 가린다 — Boot 4.2 보류가 4.1.3을 가리던 빈틈
- 429면 Retry-After만큼 기다려 다시 묻는다

■ 갱신
- Spring Boot 4.1.3(Jackson 덮어쓰기 삭제 — Boot가 3.1.8 관리), Gradle 9.9.4, Playwright 1.66.0
```
