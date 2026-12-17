---
title: Security - 개발 프로세스에 보안 점검 넣기
date: 2026-12-04 21:00:00 +0900
categories: [지식 더하기, Security]
tags: [Security, CI]
published: false
---

## 개요

---

> AI를 활용한 공격이 늘면서 보안 취약점이 거의 매일 공개되고 있다.

- 지금까지 내가 신경쓴 보안은 보안팀 정기 점검에서 나온 취약점을 조치하는 정도였다.
- 이제는 개발팀도 자체적으로 보안을 챙길 방법이 필요하다고 생각해서, 개발 프로세스에 넣어 볼 만한 점검을 정리한다.



## 1. 무엇을 점검할까

---

| 점검 대상 | 무엇을 찾나 |
| --- | --- |
| 의존성 (SCA) | 가져다 쓰는 라이브러리에 공개된 취약점(CVE) |
| 코드 (SAST) | 직접 작성한 코드의 결함 (SQL 인젝션, 인가 누락 등) |
| 시크릿 | 저장소에 올라간 키, 비밀번호, 토큰 |
| 컨테이너 이미지 | 베이스 이미지의 OS 패키지 취약점 |
| 인프라 설정 (IaC) | 의도치 않은 외부 노출, 과한 권한 |

## 2. 의존성 취약점 점검 (SCA,  Software Composition Analysis)

---

> 프로젝트가 쓰는 라이브러리 버전을 취약점 DB에 조회해 공개된 취약점이 있는지 확인한다.

* 직접 선언한 의존성뿐 아니라 그 의존성이 끌고 오는 전이 의존성까지 대상이다.
* 도구에 따라 취약점 말고 라이선스 위반(예: 상용 제품에 GPL 라이브러리 포함)도 같이 검사한다.

### 대표적인 SCA 도구

<!-- TODO: Trivy 외 도구는 문서 기준. 직접 돌려 보고 버전 명시. Dependency-Check의 SBOM 입력 지원 여부, Dependabot의 Maven 전이 의존성 처리 확인 -->

| 도구 | 구분 | 의존성 목록                                      | 취약점 DB | 특징 |
| --- | --- |---------------------------------------------| --- | --- |
| [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) | 무료 | 빌드 플러그인(Maven, Gradle)의 해석 결과, 폴더 안의 jar 파일 | NVD | NVD의 CPE로 매칭해 오탐이 비교적 많다. NVD API 키가 없으면 첫 DB 다운로드가 매우 느리다 |
| [Trivy](https://trivy.dev/) | 무료 | 매니페스트, lockfile, 산출물, 컨테이너 이미지, SBOM        | GHSA, OS 배포판 보안 공지 등을 모은 자체 DB | 매니페스트는 스스로 해석한다. 이미지, IaC, 시크릿 스캔과 SBOM 생성까지 한 바이너리로 된다 |
| [OSV-Scanner](https://google.github.io/osv-scanner/) | 무료 | lockfile, 매니페스트, SBOM                       | OSV | Google이 만든 CLI |
| [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot) | 무료 (GitHub) | 저장소의 매니페스트, lockfile                        | GHSA | 저장소 설정만 켜면 동작한다. 수정 버전으로 올리는 PR을 자동으로 만든다. GitHub 저장소 전용 |
| [Snyk](https://snyk.io/) | 상용 (무료 플랜 있음) | 빌드 도구 실행 결과, lockfile, SBOM                 | Snyk 자체 DB | 자체 보안팀이 검수한 DB, 수정 PR, IDE 플러그인을 제공한다. 무료 플랜은 테스트 횟수 제한이 있다 |
| [Dependency-Track](https://dependencytrack.org/) | 무료 | SBOM만                                       | NVD, GHSA, OSV 등 | 스캐너가 아니라 SBOM 관리 서버다. 올려 둔 SBOM을 DB 갱신에 맞춰 계속 재분석하고 알림을 보낸다 |

<!-- TODO: Dependency-Track 도커로 띄워 SBOM 업로드, 알림 흐름 확인 -->

### 취약점 DB를 조회하는 방식

> SCA 도구가 하는 일은 "의존성 목록"과 "취약점 DB"를 대조하는 것이다.

| 방식 | 동작 | 도구 | 특징 |
| --- | --- | --- | --- |
| 로컬 DB | DB 파일을 내려받아 두고 로컬에서 조회한다. 주기적으로 새 DB를 다시 받는다 | Trivy, Dependency-Check | 첫 실행은 DB 다운로드로 느려서 CI에서는 DB 캐시가 필요하다.<br>의존성 목록이 외부로 나가지 않고, 폐쇄망에서도 DB 파일만 반입하면 동작한다.<br>결과는 마지막으로 받은 DB 시점 기준이다 |
| 원격 API | 실행할 때마다 의존성 목록을 API로 보내 결과를 받는다 | OSV-Scanner(기본 모드) | 다운로드 없이 바로 실행되고 조회 시점의 최신 DB를 쓴다.<br>의존성 목록이 외부로 전송되고, 폐쇄망에서는 쓸 수 없다 |
| 서버 | 의존성 목록이 서버로 가고, 조회는 서버의 DB에서 일어난다 | Dependabot, Snyk, Dependency-Track | 서버가 DB를 계속 갱신하므로 코드 변경 없이도 새 취약점 알림을 받는다.<br>SaaS(Dependabot, Snyk)는 의존성 목록이 외부로 나가고, 직접 띄우는 Dependency-Track은 내부에 머문다 |

**Trivy**
- 첫 실행 때 `~/.cache/trivy/db/trivy.db`를 받는다.
- 이 글 작성 시점 기준 1.8GB의 [BoltDB](https://github.com/etcd-io/bbolt)(Go용 임베디드 키-값 DB) 파일이다.
- 함께 받는 `metadata.json`에는 `UpdatedAt`, `NextUpdate`가 있다.
- DB는 하루 단위로 다시 빌드돼 배포되고, `NextUpdate`가 지나면 다음 실행 때 새로 받는다.
- Java는 jar 해시로 groupId, artifactId를 찾는 `trivy-java.db`(1.5GB)를 따로 받는다.
- DB를 받은 뒤에는 컨테이너 네트워크를 끊고(`--network none --skip-db-update --offline-scan`) 스캔해도 같은 결과(130건)가 나왔다.


**Dependency-Check**
- NVD API로 데이터를 받아 로컬 H2 DB 파일에 쌓는다.
- 첫 실행이 오래 걸리는 이유다. 이후에는 바뀐 부분만 받는다.

**OSV-Scanner**
- 기본은 `api.osv.dev` 호출이다.
- 오프라인 모드를 켜면 생태계별 DB를 zip으로 받아 로컬에서 조회한다.

**Dependabot, Snyk**
- GitHub, Snyk 서버가 조회한다.
- Snyk CLI는 로컬에서 의존성 트리를 만들어 서버로 보낸다.

**Dependency-Track**
- 직접 띄운 서버가 NVD, GHSA, OSV 등을 주기적으로 받아 자체 DB에 미러링한다.
- 로컬 DB 방식을 서버로 옮긴 형태다.

<!-- TODO: Trivy 외 도구의 DB 방식은 문서 기준. 직접 확인 -->

### 의존성 목록을 제공하는 대표적인 형태
> 취약점 DB는 SCA 도구가 제공하므로, **결과의 정확도는 의존성 목록이 좌우**한다.

- 정확한 결과를 위해 의존성 목록에는 다음 두 개가 반드시 포함되어야한다.
  - 전이 의존성
  - 의존성 버전


| 형태                                    | 예 | 만드는 방법 | 전이 의존성 | 버전 확정 | 특징 |
|---------------------------------------| --- | --- | --- | --- | --- |
| 매니페스트                                 | `pom.xml`, `build.gradle`, `package.json` | 개발자가 직접 작성 | 없음 | 안 됨 | 선언만 있다. 도구가 스스로 해석(parent, 전이 의존성 pom 다운로드)해야 목록이 된다 |
| 빌드 도구의 해석 결과                          | Maven, Gradle이 해석한 의존성 트리 | `mvn dependency:tree`, `./gradlew dependencies`. SCA 빌드 플러그인은 빌드 중에 직접 읽는다 | 있음 | 됨 | 실제 빌드와 같은 결과. 빌드가 돌아가는 환경이 필요하다 |
| lockfile                              | `package-lock.json`, `gradle.lockfile` | npm, yarn은 설치 시 자동 생성. Gradle은 [dependency locking](https://docs.gradle.org/current/userguide/dependency_locking.html)을 켜고 `--write-locks` | 있음 | 됨 | 저장소에 커밋돼 있으면 빌드 없이 읽을 수 있다. Maven에는 표준 lockfile이 없다 |
| 빌드 산출물                                | 실행 jar, war, 컨테이너 이미지 | 빌드(`mvn package`, `docker build`) | 있음 | 됨 | 실제 배포물 기준. 산출물 안에 식별 정보(`pom.properties` 등)가 없는 구성 요소는 빠진다 |
| SBOM<br> (Software Bill of Materials) | `bom.json` (CycloneDX), SPDX 문서 | 생성 도구(CycloneDX Maven, Gradle 플러그인, Syft, Trivy 등) | 있음 | 됨 | 위 방법 중 하나로 얻은 목록을 표준 형식 파일로 남긴 것.<br>형식은 [CycloneDX](https://cyclonedx.org/)(OWASP)와 [SPDX](https://spdx.dev/)(Linux Foundation, ISO/IEC 5962)가 널리 쓰인다.<br>구성 요소마다 `purl` 식별자(예: `pkg:maven/org.springframework/spring-beans@5.3.16`)와 의존성 그래프가 담긴다.<br>빌드마다 남겨 두면 새 CVE가 공개됐을 때 소스나 빌드 없이 파일만으로 다시 조회할 수 있다 |


### 실습 : 스캔 대상에 따라 달라지는 결과

> 같은 프로젝트를 스캔 대상만 바꿔 Trivy 0.58.1로 스캔했다. (조회일 2026-12-04)

* 프로젝트 : 게시글 CRUD API 하나를 가진 Spring Boot 2.6.4 (web, validation, data-jpa, h2). Spring4Shell(`CVE-2022-22965`) 영향 버전을 일부러 골랐다.
* SBOM : CycloneDX Maven 플러그인 2.9.1, 테스트 전용 의존성 제외

```bash
mvn org.cyclonedx:cyclonedx-maven-plugin:2.9.1:makeAggregateBom -DoutputFormat=json -DincludeTestScope=false

trivy fs     ./source          # 소스 폴더 (pom.xml)
trivy rootfs ./jar             # 빌드된 실행 jar
trivy sbom   bom.json          # SBOM
```

| 스캔 대상 | 인식한 라이브러리 | 취약점 |
| --- | --- | --- |
| 소스 폴더, Maven Central 요청 제한(429) | 4 (버전 없음) | 0 |
| 소스 폴더, 로컬 `~/.m2` 제공 | 72 | 131 |
| 실행 jar | 55 | 129 |
| SBOM | 62 | 130 |

* **소스 폴더 (429)** : parent pom을 받지 못해 스타터 버전을 정하지 못했다. 로그에는 `Dependency version cannot be determined. Child dependencies will not be found.` 경고 한 줄만 남고 스캔은 정상 종료된다.
* **소스 폴더 (`~/.m2`)** : 같은 `pom.xml`로 전이 의존성까지 다 풀었다. SBOM보다 10개 많은 건 테스트 의존성(junit, assertj 등)이 들어갔기 때문이고, 겹치는 라이브러리의 버전은 모두 같았다.
* **실행 jar** : `spring-boot-starter-*` 같은 스타터가 빠졌다. 스타터는 의존성을 묶어 주기만 하는 artifact다. 그래서 스타터 `spring-boot-starter-web`에 붙은 Spring4Shell 1건이 빠졌지만, 같은 CVE가 실제 코드가 있는 `spring-beans`, `spring-webmvc`에서는 잡혔다.
* **SBOM** : 빌드가 해석한 목록 그대로라 네트워크나 산출물 형태에 영향받지 않는다.


## 3. 코드 취약점 점검 (SAST, Static Application Security Testing)

---

> 직접 작성한 코드에서 취약한 패턴을 찾는다. <br>
> Static(정적) : 프로그램을 실행하지 않고 소스 코드, 바이트코드, 바이너리를 분석

### CVE처럼 관리되는 목록이 있나

* CVE는 배포된 제품의 특정 취약점 하나하나에 붙는 ID다.
  * 서비스 코드의 결함에는 보통 CVE를 발급하지 않는다.
* 대신 결함의 **유형**을 분류한 [CWE](https://cwe.mitre.org/)가 있다. (예: `CWE-89` SQL 인젝션, `CWE-862` 인가 누락)
* SAST 도구의 탐지 규칙은 CWE나 [OWASP Top 10](https://owasp.org/Top10/)에 매핑돼 있다.

<!-- TODO: 실제 SAST 결과 하나 보여 주고 CWE 매핑 확인 -->

### 대표적인 SAST 도구

<!-- TODO: 무료/상용 구분, Java 프로젝트로 실행해 보기 -->

| 도구 | 구분 | 특징 |
| --- | --- | --- |
| Semgrep | 무료 (상용 플랜 있음) | |
| CodeQL | 공개 저장소 무료 | |
| SonarQube | 무료 (Community) / 상용 | |
| SpotBugs + FindSecBugs | 무료 | Java 바이트코드 분석 |

## 4. 시크릿 유출 방지

---

> 키, 비밀번호 같은 값이 저장소에 커밋되는 것을 막는다.

### 유출되면 안 되는 것

<!-- TODO: 항목별로 유출 시 영향 정리 -->

* 클라우드 액세스 키 (AWS `AKIA...` 등)
* DB 접속 정보 (계정, 비밀번호, 접속 URL)
* 외부 API 키, OAuth 클라이언트 시크릿
* 개인 키, 인증서 (`*.pem`, `*.key`, keystore)
* 토큰 (GitHub PAT, Slack 웹훅 URL, JWT 서명 키)
* `.env`, `application-prod.yml` 처럼 위 값을 담은 설정 파일

### 점검 시점

* **커밋 전** : pre-commit 훅으로 로컬에서 막는다.
* **push 시** : 원격 저장소에서 차단한다 (GitHub push protection 등).
* **히스토리 전체** : 도입 시점에 한 번, 과거 커밋까지 스캔한다. 지금 파일에서 지웠어도 히스토리에는 남아 있다.

### 이미 올라갔다면

* 커밋을 지우는 것보다 **키를 폐기하고 새로 발급**하는 게 우선이다. 저장소를 받아 간 사람, 포크, 캐시에 이미 복사돼 있을 수 있다.

### 대표 도구

<!-- TODO: gitleaks로 테스트 저장소 스캔해 보기 -->

| 도구 | 구분 | 특징 |
| --- | --- | --- |
| gitleaks | 무료 | |
| TruffleHog | 무료 / 상용 | |
| GitHub secret scanning | 공개 저장소 무료 | |

## 5. 컨테이너 이미지 스캔

---

> 애플리케이션 의존성과 별개로, 이미지에 깔린 OS 패키지(베이스 이미지)에도 취약점이 있다.

<!-- TODO: 같은 앱을 베이스 이미지만 바꿔(예: 풀 이미지 vs slim vs distroless) Trivy로 스캔해 개수 비교 -->

* 점검 시점 : 이미지 빌드 시, 레지스트리 정기 스캔
* 베이스 이미지를 작게 가져가면 스캔 대상 자체가 줄어든다.

## 6. 인프라 구조가 바뀔 때

---

> 내부 전용이던 서비스를 외부에 여는 것처럼 구조가 바뀌면, 같은 취약점이라도 위험도가 달라진다.

### IaC 스캔

<!-- TODO: Terraform 보안그룹 0.0.0.0/0, 퍼블릭 S3 예시를 Checkov 또는 Trivy config로 잡아 보기 -->

* Terraform, Kubernetes 매니페스트 변경 PR에서 과한 노출이나 권한을 검사한다.

### 기존 판단 재검토

* 7절처럼 "외부에서 접근 불가라 괜찮다"고 넘긴 항목은 외부 오픈 시점에 근거가 사라진다. 구조 변경 때 예외 처리 목록을 다시 본다.

## 7. 실제로 우리 상황에서 뚫리는가

---

> 스캐너가 찾은 취약점이 모두 실제 위험은 아니다. 해당 코드를 쓰지 않거나 외부에서 닿지 않으면 공격이 성립하지 않는다.

<!-- TODO: CVE 하나 골라 "영향 없음" 판단 과정 예시 (CVE 글의 Spring4Shell 공격 조건 활용 가능) -->

### 판단 기준

* 취약한 코드를 실제로 호출하는가 (도달 가능성)
* 공격자가 입력을 넣을 수 있는 경로가 있는가 (외부 노출 여부)
* 실제로 악용되고 있는가 (EPSS, CISA KEV)

| 지표 | 운영 주체 | 내용 |
| --- | --- | --- |
| [EPSS](https://www.first.org/epss/) (Exploit Prediction Scoring System) | FIRST (보안 사고 대응팀 국제 협의체) | 앞으로 30일 안에 해당 CVE가 실제 공격에 쓰일 확률(0~1). 관측된 공격 데이터를 바탕으로 매일 갱신된다. |
| [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) (Known Exploited Vulnerabilities) | 미국 CISA (사이버보안 및 인프라 보안청) | 실제 공격에 쓰인 것이 확인된 CVE 목록. 미국 연방기관은 등재된 취약점을 정해진 기한 안에 조치해야 한다. |

* CVSS 점수가 취약점 자체의 심각도라면, EPSS는 악용될 가능성, KEV는 악용된 사실을 나타낸다.
* CVSS가 높아도 EPSS가 낮고 KEV에 없으면 우선순위를 낮출 근거가 된다.

### 예외 처리 기록

* "영향 없음"으로 넘길 땐 사유와 만료일을 같이 남긴다. 만료일이 없으면 예외 목록이 쌓이기만 한다.
* 이 판단을 표준 형식으로 남기는 [VEX](https://www.cisa.gov/resources-tools/resources/minimum-requirements-vulnerability-exploitability-exchange-vex)가 있다.

<!-- TODO: Dependency-Check suppression until 속성, Trivy VEX 적용 실제로 확인 -->

## 8. 실무 적용 흐름 예시

---

![GitHub 기준 보안 점검 흐름: 로컬 PC, push, PR, 머지 게이트, 배포로 이어지는 변경 시점 점검과 상시 감시, 주기 점검, Security 탭, 취약점 선별로 이어지는 머지 이후 점검](../../../../assets/img/security-in-sw-dev-img1.png)

<!-- TODO: 비공개 저장소는 CodeQL, Dependency Review, push protection, SARIF 업로드에 GitHub Advanced Security(Code Security, Secret Protection)가 필요한지 확인 후 명시 -->

## 참고 자료

---

* [CycloneDX 명세 (cyclonedx.org/specification/overview)](https://cyclonedx.org/specification/overview/)
* [SPDX (spdx.dev)](https://spdx.dev/)
* [CycloneDX Maven Plugin (github.com/CycloneDX/cyclonedx-maven-plugin)](https://github.com/CycloneDX/cyclonedx-maven-plugin)
* [Trivy SBOM 스캔 (trivy.dev/latest/docs/target/sbom)](https://trivy.dev/latest/docs/target/sbom/)
* [Dependency-Track (dependencytrack.org)](https://dependencytrack.org/)
* [Trivy 취약점 DB (trivy.dev/v0.58/docs/configuration/db)](https://trivy.dev/v0.58/docs/configuration/db/)
* [Trivy Java 지원 범위 (trivy.dev/v0.58/docs/coverage/language/java)](https://trivy.dev/v0.58/docs/coverage/language/java/)
* [Gradle Dependency Locking (docs.gradle.org)](https://docs.gradle.org/current/userguide/dependency_locking.html)
* [Syft (github.com/anchore/syft)](https://github.com/anchore/syft)
* [저장소 SBOM 내보내기 (docs.github.com)](https://docs.github.com/en/code-security/supply-chain-security/understanding-your-software-supply-chain/exporting-a-software-bill-of-materials-for-your-repository)
* [CWE (cwe.mitre.org)](https://cwe.mitre.org/)
* [OWASP Top 10 (owasp.org/Top10)](https://owasp.org/Top10/)
* [EPSS (first.org/epss)](https://www.first.org/epss/)
* [Known Exploited Vulnerabilities Catalog (cisa.gov)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
* [Minimum Requirements for VEX (cisa.gov)](https://www.cisa.gov/resources-tools/resources/minimum-requirements-vulnerability-exploitability-exchange-vex)
