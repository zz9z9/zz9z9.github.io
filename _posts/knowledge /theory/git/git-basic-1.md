---
title: Git 기초 (1) - 형상관리와 Git의 탄생
date: 2026-12-09 22:00:00 +0900
categories: [지식 더하기, Git & Github]
tags: [Git]
---

## 형상관리와 버전 관리

---

> 형상관리(SCM, Software Configuration Management) : 소프트웨어를 이루는 **산출물의 변경**을 식별하고 통제하고 기록하는 관리 활동 <br>
> 버전 관리 : 그중 파일 변경 이력을 다루는 부분

- 형상(configuration)은 **특정 시점**에 소프트웨어를 이루는 산출물 전체를 말한다.
- 소스 코드뿐 아니라 설정 파일, 빌드 스크립트, 문서도 포함된다.

> 형상관리가 다루는 활동은 보통 네 가지로 나눈다.

| 활동 | 내용 | 예시 |
| --- | --- | --- |
| 형상 식별 (identification) | 관리 대상(형상 항목)과 기준선(baseline)을 정한다. | 릴리스 v1.0에 포함된 소스와 설정 |
| 형상 통제 (control) | 기준선에 대한 변경을 정해진 절차로 승인하거나 거부한다. | PR 리뷰 후 merge |
| 형상 상태 기록 (status accounting) | 무엇이 언제 누구에 의해 왜 바뀌었는지 기록하고 보고한다. | 커밋 이력, 릴리스 노트 |
| 형상 감사 (audit) | 산출물이 요구사항, 명세와 일치하는지 확인한다. | 릴리스 전 검수 |

### 목적

[SWEBOK V3(IEEE Computer Society의 소프트웨어공학 지식체계) 6장](https://ieeecs-media.computer.org/media/education/swebok/swebok-v3.pdf)은 형상관리의 목적을 이렇게 서술한다.

> 형상관리는 시스템의 형상을 서로 다른 시점마다 식별하는 분야로, 형상에 대한 **변경을 체계적으로 통제**하고 시스템 생명주기 전체에 걸쳐 형상의 **무결성과 추적성**을 유지하는 것을 목적으로 한다.

| 목적 | 의미 |
| --- | --- |
| 변경의 체계적 통제 | 형상에 대한 변경을 정해진 절차에 따라서만 반영한다. |
| 무결성(integrity) 유지 | 구성 요소를 식별하고, 변경을 관리하고, 형상 정보를 검증하고 기록하고 보고해서 제품이 의도한 상태를 유지하게 한다. |
| 추적성(traceability) 유지 | 생명주기 전체에서 어떤 변경이 언제 어떤 이유로 들어왔는지 거슬러 올라갈 수 있게 한다. 결함이 생기면 원인이 된 변경까지 추적할 수 있다. |


### 버전 관리 시스템(VCS, Version Control System)
- 형상관리는 절차와 조직까지 포함하는 넓은 개념이다.
- 이 중 "파일이 시간에 따라 어떻게 바뀌었는지 기록해 두고, 필요하면 특정 시점의 상태를 다시 꺼내는 일"을 맡는 도구가 버전 관리 시스템이다.
- Git은 VCS이고, 실무에서 "형상관리 도구"라고 부르는 것도 대개 Git이나 SVN 같은 VCS를 가리킨다.

- VCS가 없으면 `report_final.doc`, `report_final2.doc`, `report_진짜최종.doc` 처럼 파일을 복사해 가며 버전을 남기게 된다.
  - 이 방식으로는 두 버전의 차이, 바꾼 사람과 이유를 알 수 없고, 여러 명이 같은 파일을 고치면 서로의 변경을 덮어쓴다.

- VCS는 이 문제를 다음 기능으로 해결한다.
  - 변경 이력 기록: 누가, 언제, 무엇을, 왜 바꿨는지 남는다.
  - 되돌리기: 파일이나 프로젝트 전체를 과거 특정 시점으로 되돌린다.
  - 비교: 두 시점 사이에 바뀐 내용을 확인한다.
  - 협업: 여러 사람의 변경을 합치고, 같은 부분을 다르게 고쳤으면 충돌로 알려 준다.
  - 브랜치: 본선에 영향 없이 별도 흐름에서 작업한다.

## 버전 관리 시스템의 종류

---

> VCS는 이력을 어디에 두느냐에 따라 중앙집중식(CVCS)과 분산(DVCS)으로 나뉜다.

![중앙집중식 VCS와 분산 VCS의 구조 비교](../../../../assets/img/git-basic-img1.png)

| 구분 | 중앙집중식 VCS (CVCS) | 분산 VCS (DVCS) |
| --- | --- | --- |
| 예 | Subversion(SVN), CVS, Perforce | Git, Mercurial |
| 이력 위치 | 중앙 서버 하나 | 원격 저장소와 모든 클라이언트 |
| 클라이언트가 받는 것 | 특정 리비전의 작업본 | 저장소와 전체 이력 (`clone`) |
| 커밋 | 서버에 바로 기록되고 바로 공유된다. 서버가 리비전 번호를 매긴다. | 로컬 저장소에 기록되고, `push` 해야 공유된다. |
| 오프라인 작업 | 변경 확인과 되돌리기만 가능. 이력 조회, 커밋 불가 | 이력 조회, 비교, 커밋, 브랜치 생성 모두 가능 |
| 서버 장애 | 서버가 멈추면 아무도 커밋하지 못하고, 서버 디스크가 망가지면 이력 전체를 잃는다. | 아무 클라이언트의 복제본으로 복구할 수 있다. |
| 부담 | 클라이언트 저장 공간이 적게 든다. | 처음 `clone` 할 때 전체 이력을 받는다. |


## Git의 탄생

---

> Git은 2005년 Linux 커널 개발에 쓰던 상용 DVCS BitKeeper를 더 이상 무료로 쓸 수 없게 되자, Linus Torvalds가 그 대체재로 만들었다.

| 시기 | 사건 |
| --- | --- |
| 1991 ~ 2002 | Linux 커널 변경을 패치 파일과 압축 파일(tarball)로 주고받으며 관리 |
| 2002 | 상용 DVCS인 BitKeeper 도입 |
| 2005 | 커널 커뮤니티와 BitKeeper 개발사의 관계가 틀어지며 BitKeeper 무료 사용 중단 |
| 2005-04-07 | Linus Torvalds가 Git의 첫 커밋 작성 |

Git 저장소의 첫 커밋은 지금도 GitHub의 [git/git 저장소(github.com)](https://github.com/git/git/commit/e83c5163316f89bfbde7d9ab23ca2e25604af290)에서 볼 수 있다.

```
commit  e83c5163316f89bfbde7d9ab23ca2e25604af290
author  Linus Torvalds, 2005-04-07T22:13:13Z
parent  (없음)
message Initial revision of "git", the information manager from hell
files   Makefile, README, cache.h, cat-file.c, commit-tree.c, init-db.c,
        read-cache.c, read-tree.c, show-diff.c, update-cache.c, write-tree.c
```

첫 커밋이라 부모가 없다. 파일 목록의 `cat-file`, `commit-tree`, `write-tree` 는 지금도 같은 이름의 저수준 명령(`git cat-file` 등)으로 남아 있다.

첫 커밋의 README는 Git을 이렇게 소개한다(번역).

> GIT - 멍청한 콘텐츠 추적기
>
> 이건 멍청한(하지만 아주 빠른) 디렉터리 콘텐츠 관리자다. 하는 일은 많지 않지만, 하는 일, 즉 디렉터리 내용을 효율적으로 추적하는 일은 제대로 한다.
>
> 객체 데이터베이스는 말 그대로 내용으로 주소를 매기는(content-addressable) 객체의 모음이다. 모든 객체는 자기 내용으로 이름이 정해지며, 그 이름은 객체의 SHA1 해시다.

같은 README는 "git"이라는 이름을 발음할 수 있으면서 흔한 유닉스 명령과 겹치지 않는 세 글자 조합이라고 설명한다. 속어 사전의 "멍청한", "단순한" 같은 뜻으로 읽어도 되고, 잘 동작할 땐 "global information tracker"로 읽으라고 덧붙인다.

## Git의 설계 목표와 특징

---

> Git은 빠른 속도, 단순한 구조, 수천 개의 동시 브랜치를 감당하는 비선형 개발, 완전한 분산, Linux 커널 규모의 대형 프로젝트 지원을 목표로 만들어졌다.

### 목표와 배경

- 각 목표는 Linux 커널을 BitKeeper 없이 계속 개발해야 했던 사정에서 나왔다.
- Linus Torvalds가 [2007년 Google Tech Talk](https://www.youtube.com/watch?v=4XpnKHJAok8)와 [2025년 Git 20주년 인터뷰](https://github.blog/open-source/git/git-turns-20-a-qa-with-linus-torvalds/)에서 밝힌 이유를 목표별로 묶으면 이렇다.

| 목표 | 배경 | Git에서 구현된 방식 |
| --- | --- | --- |
| 빠른 속도 | 당시 Linus는 패치를 직접 많이 적용했다. 패치 50~100개 묶음을 30초 정도에 적용하는 게 목표였는데, 검토한 다른 도구들은 패치 하나에 30초씩 걸렸다 | 대부분의 작업을 네트워크 없이 로컬에서 처리 |
| 단순한 구조 | 근본 설계 아이디어 두세 개만 두고, 복잡함은 구현 쪽에 둔다 | 내용 해시로 이름 붙인 blob, tree, commit 객체 |
| 비선형 개발 | CVS에서는 브랜치 merge가 고통스러웠다. 커널은 메인테이너마다 자기 트리에서 작업한 뒤 합친다 | 브랜치는 커밋 해시 한 줄짜리 파일, merge 지원 |
| 완전한 분산 | 중앙 저장소가 있으면 누구에게 커밋 권한을 줄지가 끝없는 정치 문제가 된다 | 모든 clone이 이력 전체를 가진 동등한 저장소 |
| 대형 프로젝트 지원 | 커널은 매우 큰 프로젝트인데, 기존 SCM 다수는 그 규모를 고려하지 않았다 | 스냅샷과 객체 재사용, packfile 압축 |
| 데이터 무결성 | 넣은 데이터가 정확히 그대로 나온다고 보장하지 못하면 쓸 가치가 없다 | 모든 객체를 SHA-1 해시로 식별 |

마지막 무결성은 Pro Git의 목표 목록에는 없지만, Linus가 두 자리 모두에서 속도와 함께 꼽은 요구 사항이다.

같은 자리에서 한 말 일부를 옮기면 이렇다(번역).

> 성능이 나쁘면 쓸 가치가 없다. 그만큼 간단하다. 0.1초에 익숙해지면 30초는 정말 길게 느껴진다.

> 분산의 요점은 내가 당신을 신뢰하지 않아도 되고, 당신에게 커밋 권한을 주지 않아도 된다는 것이다.

> 내게 SHA-1 해시는 보안을 위한 것이 아니었다. 손상을 찾아내기 위한 것이었다.

BitKeeper를 둘러싼 문제는 2004년 말부터 시작됐고, Git으로 커널을 관리할 수 있게 되기까지는 약 10일, 첫 merge까지는 그 뒤로 일주일쯤 더 걸렸다. Linus는 Git을 서너 달 직접 유지보수한 뒤 2005년 8월 무렵 공개 첫 주부터 참여한 Junio Hamano에게 넘겼다.

### 변경분이 아니라 스냅샷을 저장한다

- CVS, SVN 같은 시스템은 파일마다 "이전 버전과의 차이(델타)"를 쌓는다.
- Git은 커밋할 때마다 프로젝트 전체의 **스냅샷**을 저장한다.
- 바뀌지 않은 파일은 새로 저장하지 않고 이전에 저장한 객체를 그대로 가리킨다.

```
델타 방식 (CVS, SVN)          스냅샷 방식 (Git)
버전1  버전2  버전3            커밋1  커밋2  커밋3
A      Δ1     Δ2              A1     A1     A2
B             Δ1              B1     B2     B2
```

- `A.txt`, `B.txt`, `C.txt` 를 하나씩 추가하며 커밋 세 개를 만들고 첫 커밋과 세 번째 커밋의 tree를 비교하면, 바뀌지 않은 `A.txt` 는 같은 blob 해시를 가리킨다.

```
$ git ls-tree HEAD~2      # 첫 커밋
100644 blob f70f10e4db19068f79bc43844b49f3eece45c4e8	A.txt

$ git ls-tree HEAD        # 세 번째 커밋
100644 blob f70f10e4db19068f79bc43844b49f3eece45c4e8	A.txt
100644 blob 223b7836fb19fdf64ba2d3cd6173c6a283141f78	B.txt
100644 blob 3cc58df83752123644fef39faab2393af643b1d2	C.txt
```

- 커밋 3개를 만든 뒤 `.git/objects` 에 있는 객체는 blob 3개(`A`, `B`, `C` 파일 내용), tree 3개, commit 3개로 모두 9개다.
- `A.txt` 내용은 세 커밋이 공유하므로 한 번만 저장됐다.

### 거의 모든 작업이 로컬에서 끝난다

- 전체 이력이 로컬 `.git` 디렉터리에 있으므로 `log`, `diff`, `commit`, `branch`, `merge` 는 네트워크를 쓰지 않는다.
- 서버와 통신하는 명령은 `clone`, `fetch`, `pull`, `push` 정도다.
- 원격 서버를 거치지 않으니 빠르고, 오프라인에서도 커밋할 수 있다.
- 구조상 모든 저장소는 동등하다. GitHub 같은 원격 저장소를 중앙처럼 쓰는 것은 운영상 정한 관례이고, Git에게는 커밋을 주고받는 상대 저장소 중 하나다.

### 모든 데이터를 해시로 식별한다

- Git은 파일 내용(blob), 디렉터리 구조(tree), 커밋을 모두 내용의 해시(기본 SHA-1, 40자 16진수)로 이름 붙여 저장한다.
- 내용이 1바이트라도 바뀌면 이름이 바뀌므로, 저장된 데이터가 전송 중이나 디스크에서 손상되면 해시가 맞지 않아 바로 드러난다.
- SHA-1을 쓴 목적도 보안보다 이런 손상 탐지에 있었다. BitKeeper는 CRC와 MD5를 일부에만 썼는데, Git은 처음부터 모든 객체를 해시로 보호하도록 설계했다.
- Git이 하는 작업은 대부분 새 객체를 추가하는 방식이라, 커밋해 둔 데이터는 잃어버리기 어렵다.

### 브랜치가 가볍다

- 브랜치는 커밋 해시 한 줄을 담은 파일이라, 만들고 지우고 전환하는 비용이 거의 없다.
- 수천 개의 동시 브랜치를 감당한다는 설계 목표가 이 구조에서 나온다.

## 참고 자료

---

- [Git turns 20: A Q&A with Linus Torvalds (github.blog)](https://github.blog/open-source/git/git-turns-20-a-qa-with-linus-torvalds/)
- [Tech Talk: Linus Torvalds on git (youtube.com)](https://www.youtube.com/watch?v=4XpnKHJAok8)
- [Linus Torvalds Google Tech Talk 2007 녹취록 (archive.kernel.org)](https://archive.kernel.org/oldwiki/git.wiki.kernel.org/index.php/LinusTalk200705Transcript.html)
- [시작하기 - 버전 관리란? (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-%EB%B2%84%EC%A0%84-%EA%B4%80%EB%A6%AC%EB%9E%80%3F)
- [시작하기 - 짧게 보는 Git의 역사 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-%EC%A7%A7%EA%B2%8C-%EB%B3%B4%EB%8A%94-Git%EC%9D%98-%EC%97%AD%EC%82%AC)
- [시작하기 - Git 기초 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EA%B8%B0%EC%B4%88)
- [Software configuration management (en.wikipedia.org)](https://en.wikipedia.org/wiki/Software_configuration_management)
- [SWEBOK V3.0 6장 Software Configuration Management (ieeecs-media.computer.org)](https://ieeecs-media.computer.org/media/education/swebok/swebok-v3.pdf)
- [Configuration management (en.wikipedia.org)](https://en.wikipedia.org/wiki/Configuration_management)
- [Git 첫 커밋 e83c516 (github.com/git/git)](https://github.com/git/git/commit/e83c5163316f89bfbde7d9ab23ca2e25604af290)
