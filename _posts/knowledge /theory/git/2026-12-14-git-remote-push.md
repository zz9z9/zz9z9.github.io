---
title: Git - remote, push 흐름 살펴보기
date: 2026-12-14 22:00:00 +0900
categories: [지식 더하기, Git & Github]
tags: [Git]
published: false
---

버전 관리 도구로서 Git이 하는 일 중 하나는 **이력을 주고받는 일**이다. <br>내 이력을 다른 저장소에 보내 백업하고, 다른 사람과 같은 이력을 공유해 함께 작업한다. <br>`remote`, `push`, `fetch` 가 여기에 속한다.

> 글의 명령 출력은 Alpine 3.20 컨테이너의 Git 2.45.4에서 직접 실행한 결과다. <br>
> [init, add, commit 흐름 글](/posts/git-init-add-commit/)에서 커밋 두 개(`26a3b9a`, `cf7b65c`)를 만든 저장소에서 이어 간다. 커밋 시각을 고정해서 해시가 그 글과 같다. <br>
> 원격 저장소는 GitHub 대신 같은 컨테이너 안의 bare 저장소(`/tmp/remote.git`)를 쓴다.

## 원격 저장소 준비

---

> 원격 저장소도 `.git` 과 같은 구조의 Git 저장소다. <br>
> 서버 쪽 저장소는 보통 작업 디렉터리 없이 `.git` 내용만 있는 bare 저장소로 만든다.

```
$ git init --bare -b main /tmp/remote.git
Initialized empty Git repository in /tmp/remote.git/

$ tree /tmp/remote.git                       # 작업 디렉터리 없이 .git 안의 내용이 바로 있다
/tmp/remote.git
├── HEAD
├── branches
├── config
├── description
├── hooks
│   └── *.sample
├── info
│   └── exclude
├── objects                                  # 비어 있다
│   ├── info
│   └── pack
└── refs
    ├── heads                                # 비어 있다. 브랜치가 없다
    └── tags

$ cat /tmp/remote.git/config
[core]
repositoryformatversion = 0
filemode = true
bare = true                              # 작업 디렉터리가 없는 저장소
```

- bare 저장소에는 파일을 고치고 커밋할 작업 디렉터리와 index가 없다.
- 누군가 push한 객체와 브랜치를 받아 두고, clone이나 fetch 요청에 내어 주는 용도다.
- GitHub에 새 저장소를 만들면 서버에 이런 빈 저장소가 하나 생긴다.

## ref와 fast-forward

---

> push는 결국 **원격의 브랜치가 가리키는 커밋을 바꾸는 일**이고, Git은 그 변경이 fast-forward인지를 보고 허용 여부를 정한다.

### ref

> [init, add, commit 흐름 글](/posts/git-init-add-commit/)에서 본 것처럼 브랜치 `main` 은 `.git/refs/heads/main` 이라는 파일이고, 안에는 커밋 해시 한 줄만 있다. <br>
> **`refs/` 아래에 있는 이런 "이름 → 해시" 파일을 통틀어 ref**라고 한다.

| ref | 위치 | 예 |
| --- | --- | --- |
| 브랜치 | `refs/heads/` | `refs/heads/main` |
| 태그 | `refs/tags/` | `refs/tags/v1` |
| 원격 추적 브랜치 | `refs/remotes/<원격 이름>/` | `refs/remotes/origin/main` (줄여서 `origin/main`) |

- `git log main`, `git push origin main`, `git merge origin/main` 처럼 브랜치나 커밋을 인자로 받는 명령에는 `refs/` 를 뺀 짧은 이름을 써도 된다.
- Git이 `refs/`, `refs/tags/`, `refs/heads/`, `refs/remotes/` 를 차례로 앞에 붙여 보며 있는 ref를 찾는다.
  - `git rev-parse --symbolic-full-name` 으로 짧은 이름이 어떤 ref로 해석되는지 볼 수 있다.

```
$ git rev-parse --symbolic-full-name main
refs/heads/main

$ git rev-parse --symbolic-full-name origin/main
refs/remotes/origin/main

$ git log --oneline -1 main                  # 아래 두 명령과 같은 커밋
cf7b65c Goodbye World, Sub 추가

$ git log --oneline -1 heads/main
cf7b65c Goodbye World, Sub 추가

$ git log --oneline -1 refs/heads/main
cf7b65c Goodbye World, Sub 추가
```

### 조상

> 커밋 객체 안에는 **직전 커밋의 해시**가 `parent <해시>` 형식으로 적혀 있다. <br>
> 이 값을 그 커밋의 parent라고 한다.

```
$ git cat-file -p cf7b65c
tree e153e0fc28846351862a8d3016f743b902a39b29
parent 26a3b9afa61091460972ddfd2897973866bfde04    # 직전 커밋 26a3b9a 를 가리킨다
author me <me@example.com> 1796821800 +0900
committer me <me@example.com> 1796821800 +0900

Goodbye World, Sub 추가
```

```
A ← B ← C
```

- `C` 에서 parent를 따라가면 `B`, `A` 에 닿는다.
- 이렇게 거슬러 올라가 닿는 커밋을 `C` 의 조상이라고 한다.
  - `A`, `B` 는 `C` 의 조상이다.

### fast-forward

> 브랜치가 가리키는 커밋을 바꿀 때, **지금 가리키는 커밋이 새 커밋의 조상이면** 그 갱신을 fast-forward라고 한다. <br>
> 이름은 비디오의 빨리 감기(fast-forward)에서 왔다. **이어진 커밋들 위에서 브랜치를 앞으로 옮기기만** 한다.

```
fast-forward: main 을 B 에서 C 로 옮긴다

갱신 전   A ← B          ← main
갱신 후   A ← B ← C      ← main
```

- `main` 을 `B` 에서 `C` 로 옮긴다.
- `B` 는 `C` 의 조상이므로 `C` 에서 여전히 `B`, `A` 에 닿는다. 잃는 커밋이 없다.

```
non-fast-forward: main 을 D 에서 C 로 옮긴다 (D 와 C 의 parent 는 모두 B)

            D   ← main (지금)
           /
   A ← B
           \
            C   ← 새로 가리키려는 커밋
```

- `main` 을 `D` 에서 `C` 로 옮긴다.
- `D` 는 `C` 의 조상이 아니다.
  - 다른 브랜치가 `D` 를 가리키지 않는다면 `D` 에는 더 이상 닿을 방법이 없다. 커밋을 잃는다.
- push는 원격 브랜치를 옮길 때 이 규칙을 따진다.
  - fast-forward면 받아들이고, non-fast-forward면 다른 사람의 커밋을 지울 수 있으므로 거부한다.

## git remote add

---

> Git 저장소는 저마다 완전한 이력을 가진 독립된 저장소라서, 내 저장소는 다른 저장소의 존재를 모른다. <br>
> `git remote add origin <URL>` 는 **이력을 주고받을 상대 저장소를 내 저장소에 등록**한다.

등록하면 두 가지가 생긴다.
- 상대를 부르는 이름: URL 대신 `origin` 으로 가리킨다.
- 상대의 상태를 적어 둘 자리: 상대 브랜치가 가리키는 커밋을 `origin/main` 같은 ref로 기록해 두고, **내 브랜치와 비교**하는 데 쓴다.

```
$ git remote add origin /tmp/remote.git       # 일반적으로는 https://github.com/... 이나 git@github.com:... 형식

$ cat .git/config
[core]
repositoryformatversion = 0
filemode = true
bare = false
logallrefupdates = true

[remote "origin"]                            # git remote add 가 추가한 부분
url = /tmp/remote.git
fetch = +refs/heads/*:refs/remotes/origin/*  # fetch 때 원격 브랜치를 origin/<브랜치> 로 기록하라는 규칙(refspec)

$ git remote -v
origin	/tmp/remote.git (fetch)
origin	/tmp/remote.git (push)

$ find .git/refs                             # refs/remotes 는 아직 없다
.git/refs
.git/refs/heads
.git/refs/heads/main
.git/refs/tags
```

- `origin` 은 관례적인 이름이다.
  - `git clone` 이 원격을 이 이름으로 등록하기 때문에 굳어졌다.

### remote 등록 없이 URL로 push하면

> `git push` 와 `git fetch` 는 원격 이름 대신 URL을 직접 받을 수도 있다. <br>
> `git remote add` 를 하지 않은 저장소에서 URL로 push와 fetch를 해 보면 통신은 되지만 원격 상태가 로컬에 남지 않는다.

```
$ git push /tmp/remote.git main              # 이름 대신 URL
To /tmp/remote.git
 * [new branch]      main -> main            # push 는 된다

$ find .git/refs -type f
.git/refs/heads/main                         # refs/remotes/origin/main 이 생기지 않는다

$ git status
On branch main
nothing to commit, working tree clean        # 원격 브랜치와 비교한 줄이 없다

$ git fetch /tmp/remote.git main
From /tmp/remote
 * branch            main       -> FETCH_HEAD   # 받은 커밋은 FETCH_HEAD 에만 적힌다

$ cat .git/FETCH_HEAD                        # .git 바로 아래 파일
624b50a62f88d39af5545cdf02c48bb4bbbae54f		branch 'main' of /tmp/remote
```

- `.git/FETCH_HEAD` 는 마지막 fetch에서 받은 커밋 해시와 그 출처를 적어 두는 파일이라 다음 fetch 때 덮어써진다.
- `git remote add` 가 하는 일과, 그것이 없을 때 생기는 차이는 이렇다.

| `git remote add` 가 하는 일 | 없으면 |
| --- | --- |
| URL에 `origin` 이라는 이름을 붙인다 | 매번 URL 전체를 입력한다 |
| fetch refspec을 적는다 | 원격 브랜치의 값이 `origin/main` 같은 ref로 남지 않는다 |
| upstream 설정(`[branch "main"] remote = origin`)이 가리킬 이름이 생긴다 | `ahead 1`, `behind 1` 같은 비교와, 인자 없는 `git push`, `git pull` 이 동작할 근거가 없다 |

- `git clone` 은 받아 온 저장소를 `origin` 으로 자동 등록한다.
- `git remote add` 를 직접 실행하는 것은 이 글처럼 `git init` 으로 시작한 저장소를 원격에 연결할 때다.


### refspec

> `fetch = +refs/heads/*:refs/remotes/origin/*` 의 값을 refspec이라고 한다. <br>
> refspec은 **"어느 ref의 값을 어느 ref로 옮길지"** 적는 규칙이고, 형식은 이렇다.

```
[+]<src>:<dst>
```

| 부분 | 뜻 | fetch에서 | push에서 |
| --- | --- | --- | --- |
| `<src>` | 값을 읽어 올 ref | 원격의 ref | 로컬의 ref |
| `<dst>` | 값을 써 넣을 ref | 로컬의 ref | 원격의 ref |
| `+` (선택) | `<dst>` 를 바꿀 때 non-fast-forward여도 덮어쓴다 | | |

- `+refs/heads/*:refs/remotes/origin/*` 을 나눠 읽으면 이렇다.

| 부분 | 값 | 뜻 |
| --- | --- | --- |
| `+` | | 원격 브랜치가 non-fast-forward로 바뀌었어도 그대로 받아 적는다 |
| `<src>` | `refs/heads/*` | 원격의 브랜치 전부 |
| `<dst>` | `refs/remotes/origin/*` | 로컬의 `refs/remotes/origin/` 아래, `*` 자리에 같은 이름으로 |

- 그래서 `git fetch` 를 하면 원격의 `refs/heads/main` 은 로컬의 `refs/remotes/origin/main`(`origin/main`)에, 원격의 `refs/heads/feature` 는 `refs/remotes/origin/feature` 에 기록된다.

- `<dst>` 가 `refs/heads/` 가 아니라 `refs/remotes/origin/` 이라서, fetch는 내 브랜치 `main` 을 건드리지 않는다.
  - 원격 상태를 따로 적어 둘 뿐이다.
- `+` 가 붙은 이유:
  - `origin/*` 은 원격이 지금 어떤 상태인지 적어 두는 기록이라, 누가 원격 브랜치를 강제로 바꿔 놓았다면 그 값을 그대로 따라 적어야 한다.


## 첫 push

---

> `git push -u origin main` 은 원격이 가진 브랜치 목록을 받아 보고, 원격에 없는 객체를 packfile 하나로 묶어 보낸 뒤, 원격의 `refs/heads/main` 을 내 커밋으로 바꿔 달라고 요청한다.

packfile은 객체 여러 개를 파일 하나에 묶고 압축한 형식이다. 객체를 하나씩 보내지 않고 이 파일 하나로 보낸다.

```
$ git push --progress -u origin main
Enumerating objects: 10, done.               # 보낼 객체를 고른다: 10개
Counting objects: 100% (10/10), done.
Compressing objects: 100% (7/7), done.
Writing objects: 100% (10/10), 783 bytes | 261.00 KiB/s, done.
Total 10 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
To /tmp/remote.git
 * [new branch]      main -> main            # 원격에 main 브랜치가 새로 생겼다
branch 'main' set up to track 'origin/main'. # -u 의 결과
```

`--progress` 는 출력이 터미널이 아닐 때도 진행 표시를 보이게 하는 옵션이다. 터미널에서 실행하면 붙이지 않아도 나온다.

### 주고받는 메시지

`GIT_TRACE_PACKET=1` 을 붙이면 push 하는 쪽(`push`)과 원격에서 받는 프로세스(`receive-pack`)가 주고받는 메시지가 보인다. 아래는 그 출력에서 시각과 중복 줄을 지우고 정리한 것이다. `>` 는 보내는 쪽, `<` 는 받는 쪽이다.

```
receive-pack> 0000000000000000000000000000000000000000 capabilities^{}\0report-status report-status-v2 delete-refs side-band-64k quiet atomic ofs-delta object-format=sha1 agent=git/2.45.4
receive-pack> 0000                           # (1) 원격이 가진 ref 목록. 브랜치가 없어 기능 목록만 온다

        push> 0000000000000000000000000000000000000000 cf7b65c87f971caaf9268160f06c568daea93c16 refs/heads/main\0 report-status-v2 side-band-64k quiet object-format=sha1 agent=git/2.45.4
        push> 0000                           # (2) "refs/heads/main 을 0000... 에서 cf7b65c 로 바꿔 달라"
                                             # (3) 이어서 packfile 전송 (pkt-line이 아니라 trace에 안 찍힌다)

receive-pack> unpack ok                      # (4) packfile을 문제없이 받았다
receive-pack> ok refs/heads/main             #     refs/heads/main 갱신 성공
receive-pack> 0000
```

```
   push (로컬)                                   receive-pack (원격)
       |                                                |
       |  <---------- (1) 가진 ref 목록 + 기능 목록 ----- |
       |                                                |
       |  보낼 객체 계산 (원격에 없는 것)                    |
       |                                                |
       |  --- (2) "<이전 해시> <새 해시> <ref>" 명령 ----->  |
       |  --- (3) packfile ---------------------------> |  객체 저장
       |                                                |  ref 갱신
       |  <---------- (4) unpack ok / ok <ref> -------- |
       |                                                |
   refs/remotes/origin/main 갱신
```

- (1) 원격은 자기 브랜치와 그 브랜치가 가리키는 해시부터 보낸다. 빈 저장소라 보낼 ref가 없어서, 0으로 채운 해시와 `capabilities^{}` 라는 자리표시 이름에 기능 목록만 실어 보낸다.
- (2) 명령 한 줄은 `<원격의 지금 값> <바꿀 값> <ref 이름>` 이다. 원격에 없던 브랜치라 이전 값이 0으로 채운 해시다.
- (3) 보낼 객체는 "내 `main` 에서 닿는 객체 중 원격 ref에서 닿지 않는 것"이다. 원격 ref가 하나도 없으니 커밋 두 개의 객체 10개가 전부 간다.
  - `Total 10 (delta 1)` 의 delta 1은 10개 중 1개를 통째로 담지 않고, 비슷한 다른 객체와의 차이(delta)만 담았다는 뜻이다.
- (4) 원격은 결과를 ref마다 `ok` 또는 `ng`(거부)로 돌려준다.

`protocol.version` 기본값이 2인 버전이지만 trace에 `version 2` 줄이 없다. 2.45.4에서 fetch는 프로토콜 v2를 쓰지만 push는 이전 방식(v0)으로 주고받는다.

### 원격에 생긴 것

```
$ cd /tmp/remote.git

$ find objects -type f | sort                # 로컬 objects 의 10개와 같은 이름
objects/0f/a206413efce9b8fc5fd3eee5708ceddd4d937f
objects/11/9cbc32dbd5a3fd3afeb90b743e79547989d34a
objects/26/a3b9afa61091460972ddfd2897973866bfde04
objects/44/dfdde3665a5379a972dd3547589478f3263656
objects/47/067dfd347705d9a3af48d631a4e085cdefed16
objects/a9/a29ea27b3ad2d0f50fe0de2dacb6d535287d4d
objects/ba/66b0146bd1c3172c5c8a87ffa8571bdb1eb6ad
objects/cf/7b65c87f971caaf9268160f06c568daea93c16
objects/e1/53e0fc28846351862a8d3016f743b902a39b29
objects/fc/72a5c1094e203eefcd1c710f060957ebbbaac4

$ cat refs/heads/main                        # 원격의 main 브랜치 파일
cf7b65c87f971caaf9268160f06c568daea93c16

$ git log --oneline
cf7b65c Goodbye World, Sub 추가
26a3b9a Hello World
```

- 객체 이름은 내용으로 정해지므로 원격에 저장돼도 해시가 그대로다.
- 원격 저장소도 로컬과 마찬가지로 `refs/heads/main` → commit → tree → blob 순서로 스냅샷을 찾는다.

### 로컬에 생긴 것

```
$ find .git/refs -type f
.git/refs/heads/main
.git/refs/remotes/origin/main                # push 성공 후 생긴 원격 추적 브랜치

$ cat .git/refs/remotes/origin/main
cf7b65c87f971caaf9268160f06c568daea93c16

$ cat .git/config
...
[branch "main"]                              # -u 가 추가한 부분
	remote = origin
	merge = refs/heads/main

$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

$ git log --oneline --decorate
cf7b65c (HEAD -> main, origin/main) Goodbye World, Sub 추가
26a3b9a Hello World
```

- `refs/remotes/origin/main` 은 원격의 `main` 이 마지막으로 확인한 시점에 어디를 가리켰는지 적어 둔 것이다.
  - 원격에서 `ok refs/heads/main` 을 받았으므로 원격 `main` 이 `cf7b65c` 라는 것을 알고, 그 값으로 기록한다.
- `-u`(`--set-upstream`)는 로컬 `main` 의 upstream을 `origin` 의 `main` 으로 지정한다. upstream은 "이 로컬 브랜치와 짝을 이루는 원격 브랜치"다.
  - 이후 `git push`, `git pull` 을 인자 없이 실행하면 이 설정을 보고 대상을 정한다.
  - `git status` 의 "up to date with 'origin/main'" 도 이 설정이 있어야 나온다.

## 커밋 하나 더 push

---

> 두 번째 push부터는 원격이 가진 브랜치 해시를 기준으로, 그 커밋에서 닿지 않는 객체만 보낸다.

`Sub.java` 에 필드를 하나 추가해 커밋한다.

```
$ git commit -am "Sub에 필드 추가"
[main 1618cf2] Sub에 필드 추가
 1 file changed, 1 insertion(+)

$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)
```

`ahead 1` 은 `main` 과 `origin/main` 을 비교한 결과다. 이 비교는 로컬의 두 ref만 보고 계산한다. 원격에 접속하지 않으므로, 그 사이 다른 사람이 원격에 push했어도 `git fetch` 전에는 반영되지 않는다.

### 보낼 객체

원격 `main` 이 `cf7b65c` 이므로 보낼 객체는 "`main` 에서 닿고 `cf7b65c` 에서는 닿지 않는 객체"다. 같은 조건을 `git rev-list --objects` 로 뽑아 볼 수 있다.

```
$ git rev-list --objects main --not origin/main
1618cf235656b3f78e5db740d553efbf683757af               # commit
49f3c33d9a33907d6a2b585cdb55e2395a356b6e               # 최상위 tree
2191f30774d964ae5e2579fa209cf5013166140a src           # src tree
c0b69ce6a2c570096c1a0bf0d4a4dbf2acf10b1b src/Sub.java  # Sub.java 의 새 blob
```

`README.md` 와 `Main.java` 의 blob은 이전 커밋에서도 닿으므로 빠진다. 바뀐 파일의 blob과, 그 파일까지 이어지는 tree들, 새 commit만 남는다.

```
$ GIT_TRACE_PACKET=1 git push --progress
receive-pack> cf7b65c87f971caaf9268160f06c568daea93c16 refs/heads/main\0report-status ...
receive-pack> 0000                           # 원격 main 은 cf7b65c

        push> cf7b65c87f971caaf9268160f06c568daea93c16 1618cf235656b3f78e5db740d553efbf683757af refs/heads/main\0 ...
        push> 0000                           # cf7b65c → 1618cf2 로 바꿔 달라

Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 394 bytes | 394.00 KiB/s, done.   # 4개만 보냈다
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)

receive-pack> unpack ok
receive-pack> ok refs/heads/main
To /tmp/remote.git
   cf7b65c..1618cf2  main -> main            # 이전 값..새 값
```

- 원격이 보낸 ref 목록이 기준이다. 로컬의 `origin/main` 은 참고용이고, 원격이 알려 준 `cf7b65c` 를 기준으로 보낼 객체를 계산한다.
- `Enumerating objects: 7` 은 경계 계산을 위해 함께 살펴본 객체 수이고, 실제로 보낸 것은 `Writing objects` 의 4개다.

### 원격에서 객체를 저장하는 방식

push로 받은 packfile은 객체 수에 따라 다르게 저장된다. `receive.unpackLimit` 보다 적으면 packfile을 풀어 객체마다 `objects/<앞 2자리>/<나머지>` 파일 하나로 저장하고(loose object), 같거나 많으면 받은 packfile을 그대로 `objects/pack` 에 둔다. 값을 따로 정하지 않으면 `transfer.unpackLimit` 을 따르고, 그것도 없으면 100이다.

앞의 두 push는 10개, 4개라 loose object로 풀렸다. 첫 push 직후 상태로 되돌려, 원격의 `receive.unpackLimit` 을 1로 낮추고 같은 `1618cf2` 를 push하면 4개가 packfile로 남는다.

```
$ git -C /tmp/remote.git config receive.unpackLimit 1
$ git push
   cf7b65c..1618cf2  main -> main

$ cd /tmp/remote.git
$ git count-objects -v
count: 10                                    # loose object: 첫 push 때 받은 10개
size: 40
in-pack: 4                                   # packfile 안의 객체: 이번에 받은 4개
packs: 1

$ find objects/pack -type f
objects/pack/pack-e188283401a9ece0dbd56b23af5eed62a2fcbac6.pack
objects/pack/pack-e188283401a9ece0dbd56b23af5eed62a2fcbac6.rev
objects/pack/pack-e188283401a9ece0dbd56b23af5eed62a2fcbac6.idx

$ git verify-pack -v objects/pack/pack-e188283401a9ece0dbd56b23af5eed62a2fcbac6.idx
1618cf235656b3f78e5db740d553efbf683757af commit 207 167 12
49f3c33d9a33907d6a2b585cdb55e2395a356b6e tree   67 77 179
2191f30774d964ae5e2579fa209cf5013166140a tree   73 78 256
c0b69ce6a2c570096c1a0bf0d4a4dbf2acf10b1b blob   32 40 334
non delta: 4 objects
```

## 원격이 push를 받아들이는 순서

---

> 원격은 받은 객체를 임시 디렉터리에 두고 `pre-receive` hook을 실행한 뒤, 통과하면 객체를 옮기고 ref를 바꾼다. hook이 거부하면 ref도 객체도 남지 않는다.

hook은 Git이 정해진 시점에 실행하는 스크립트다. 저장소의 `hooks` 디렉터리에 정해진 이름의 실행 파일을 두면 된다. 서버 쪽 저장소에서는 push를 받을 때 아래 세 hook이 실행된다.

첫 push 직후 상태로 되돌려, 원격 저장소의 `hooks` 에 아래 세 스크립트를 두고 `1618cf2` 를 다시 push했다. 각 hook은 받은 값과 그 시점의 `refs/heads/main` 을 출력하기만 한다.

| hook | 실행 시점 | 받는 값 |
| --- | --- | --- |
| `pre-receive` | 객체를 다 받은 뒤, ref를 바꾸기 전에 한 번 | 표준 입력으로 ref마다 `<이전 해시> <새 해시> <ref>` 한 줄 |
| `update` | ref를 바꾸기 직전, ref마다 한 번 | 인자로 `<ref> <이전 해시> <새 해시>` |
| `post-receive` | ref를 모두 바꾼 뒤 한 번 | `pre-receive` 와 같은 형식 |

```
$ cat /tmp/remote.git/hooks/pre-receive
#!/bin/sh
while read old new ref; do echo "pre-receive: $old $new $ref"; done
echo "pre-receive: GIT_QUARANTINE_PATH=$GIT_QUARANTINE_PATH"
echo "pre-receive: refs/heads/main = $(git rev-parse refs/heads/main)"
# update, post-receive 도 같은 식으로 출력한다

$ git push
...
Writing objects: 100% (4/4), 394 bytes | 394.00 KiB/s, done.
remote: pre-receive: cf7b65c87f971caaf9268160f06c568daea93c16 1618cf235656b3f78e5db740d553efbf683757af refs/heads/main
remote: pre-receive: GIT_QUARANTINE_PATH=/tmp/remote.git/./objects/tmp_objdir-incoming-mlPmIg
remote: pre-receive: refs/heads/main = cf7b65c87f971caaf9268160f06c568daea93c16       # 아직 이전 값
remote: update: refs/heads/main cf7b65c87f971caaf9268160f06c568daea93c16 1618cf235656b3f78e5db740d553efbf683757af
remote: post-receive: cf7b65c87f971caaf9268160f06c568daea93c16 1618cf235656b3f78e5db740d553efbf683757af refs/heads/main
remote: post-receive: refs/heads/main = 1618cf235656b3f78e5db740d553efbf683757af      # 새 값으로 바뀌었다
To /tmp/remote.git
   cf7b65c..1618cf2  main -> main
```

- 원격 hook이 출력한 내용은 push 한 쪽 터미널에 `remote:` 를 붙여 나온다.
- `pre-receive` 가 실행될 때 받은 객체는 `objects/tmp_objdir-incoming-*` 라는 임시 디렉터리(quarantine)에 있다. hook은 이 객체들을 읽어 검사할 수 있다.
- `pre-receive` 시점의 `refs/heads/main` 은 아직 `cf7b65c` 이고, `post-receive` 시점에 `1618cf2` 로 바뀌어 있다.

GitHub의 보호 브랜치 규칙이나 사내 Git 서버의 커밋 메시지 검사처럼 서버가 push를 막는 기능이 이 위치에서 동작한다. GitHub 내부 구현은 공개돼 있지 않아 직접 확인하지는 못했다. `post-receive` 는 ref가 이미 바뀐 뒤라 push를 되돌릴 수 없고, CI 트리거나 알림 같은 후속 작업에 쓴다.

### pre-receive가 거부할 때

`pre-receive` 를 메시지를 출력하고 1로 끝나도록 바꾸고, `Sub.java` 를 한 번 더 고친 커밋(`3ef9da4`)을 push했다.

```
$ cat /tmp/remote.git/hooks/pre-receive
#!/bin/sh
echo "main 직접 push 금지"; exit 1

$ git push
remote: main 직접 push 금지
To /tmp/remote.git
 ! [remote rejected] main -> main (pre-receive hook declined)
error: failed to push some refs to '/tmp/remote.git'

$ cd /tmp/remote.git
$ cat refs/heads/main                        # 그대로
1618cf235656b3f78e5db740d553efbf683757af
$ git count-objects -v | head -1             # push 전과 같은 14개
count: 14
$ git cat-file -t 3ef9da4728e70d1b679cb8fd04285b81097eeb4c
fatal: git cat-file: could not get object info   # 보냈던 commit 이 원격에 없다

$ cd /tmp/hello
$ git status -sb
## main...origin/main [ahead 1]              # origin/main 도 그대로
```

- packfile은 원격까지 전송됐지만 임시 디렉터리째 버려져 원격 `objects` 에는 남지 않는다.
- `[remote rejected]` 는 원격이 거부했다는 표시다. 로컬의 `origin/main` 은 바뀌지 않는다.

## 원격 브랜치가 앞서 있을 때

---

> 원격 브랜치가 내 브랜치의 조상이 아니면 push는 거부된다. 이 판단은 원격의 ref 목록을 받은 직후 push 하는 쪽에서 먼저 하고, 거부되면 packfile을 보내지 않는다.

hook을 지우고 `3ef9da4` 를 버린 뒤(로컬 `main` 은 `1618cf2`), 다른 clone(`/tmp/other`)에서 `README.md` 를 고쳐 먼저 push했다. 원격 `main` 은 `7d1426a` 가 됐다. 그 뒤 로컬에서 `Main.java` 를 고쳐 커밋(`9e05b73`)하고 push했다.

```
$ GIT_TRACE_PACKET=1 git push
receive-pack> 7d1426a9a06fc84e5679164cb06fc6901de77190 refs/heads/main\0report-status ...
receive-pack> 0000                           # 원격 main 은 7d1426a
        push> 0000                           # 명령 없이 바로 끝낸다. packfile도 보내지 않는다
To /tmp/remote.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '/tmp/remote.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
```

`7d1426a` 는 로컬에 없는 커밋이다. 로컬은 이 커밋이 내 `main` 의 조상인지 알 수 없으므로 `fetch first` 로 거부한다.

`git fetch` 로 `7d1426a` 를 받은 뒤 다시 push하면 사유가 바뀐다.

```
$ git fetch
$ git status -sb
## main...origin/main [ahead 1, behind 1]    # 서로 상대에게 없는 커밋이 하나씩 있다

$ git push
To /tmp/remote.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to '/tmp/remote.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
```

```
$ git log --oneline --graph --all
* 9e05b73 Main 주석                          # 로컬 main
| * 7d1426a README 수정                       # origin/main (other 에서 push)
|/
* 1618cf2 Sub에 필드 추가
* cf7b65c Goodbye World, Sub 추가
* 26a3b9a Hello World

$ git merge-base --is-ancestor origin/main main; echo $?
1                                            # 7d1426a 는 9e05b73 의 조상이 아니다
```

- 원격 `main` 을 `7d1426a` 에서 `9e05b73` 으로 옮기는 것은 non-fast-forward다.
- 이번에는 `7d1426a` 가 로컬에 있어서 조상인지 확인할 수 있고, 조상이 아니므로 `non-fast-forward` 로 거부한다.
- 그대로 원격 `main` 을 `9e05b73` 으로 바꾸면 `7d1426a` 는 어느 브랜치에서도 닿지 않게 된다. 다른 사람의 커밋이 사라지는 것을 막는 검사다.

`git pull` 로 `7d1426a` 를 내 브랜치에 합치면 merge 커밋 `68f65b2` 가 생기고, 그 parent 중 하나가 `7d1426a` 다. 이제 `7d1426a` 는 내 `main` 의 조상이므로 push가 fast-forward가 된다.

```
$ git pull --no-rebase
$ git log --oneline --graph -4
*   68f65b2 Merge branch 'main' of /tmp/remote
|\
| * 7d1426a README 수정
* | 9e05b73 Main 주석
|/
* 1618cf2 Sub에 필드 추가

$ git merge-base --is-ancestor origin/main main; echo $?
0

$ git push
   7d1426a..68f65b2  main -> main            # 받아들여졌다
```

| 거부 표시 | 판단한 곳 | 의미 |
| --- | --- | --- |
| `[rejected] (fetch first)` | push 하는 쪽 | 원격 브랜치의 커밋이 로컬에 없다 |
| `[rejected] (non-fast-forward)` | push 하는 쪽 | 원격 브랜치의 커밋이 내 브랜치의 조상이 아니다 |
| `[remote rejected] (... hook declined)` | 원격 | 원격의 hook이 거부했다 |

`--force` 를 붙이면 fast-forward 검사를 건너뛰고 원격 ref를 덮어쓴다. 이렇게 클라이언트 검사를 건너뛴 push를 원격에서도 막으려면 원격에 `receive.denyNonFastForwards` 를 켠다. `git init --bare` 로 만든 저장소에는 이 설정이 없다.

## refspec으로 push 대상 정하기

---

> `git push origin main` 의 `main` 도 refspec이다. `<src>` 는 로컬 ref, `<dst>` 는 원격 ref이고, `:<dst>` 를 생략하면 같은 이름으로 보낸다.

`git push origin main` 은 `git push origin refs/heads/main:refs/heads/main` 으로 해석된다. "로컬 `main` 의 값을 원격 `main` 에 써 달라"는 뜻이다. 아래는 원격과 로컬 `main` 이 모두 `1618cf2` 인 상태에서 실행한 결과다.

| 명령 | refspec | 결과 |
| --- | --- | --- |
| `git push origin main` | `main` | 로컬 `main` → 원격 `main` |
| `git push origin main:release` | `main:release` | 로컬 `main` → 원격 `release` |
| `git push origin :release` | `:release` | 빈 값 → 원격 `release`. 원격 브랜치 삭제 |
| `git push origin +main` | `+main` | 로컬 `main` → 원격 `main`. non-fast-forward여도 덮어씀 |

### 다른 이름으로 보내기

```
$ git push origin main:release
To /tmp/remote.git
 * [new branch]      main -> release         # 로컬 main 을 원격 release 로

$ git ls-remote origin                       # 원격의 ref 목록 조회
1618cf235656b3f78e5db740d553efbf683757af	HEAD
1618cf235656b3f78e5db740d553efbf683757af	refs/heads/main
1618cf235656b3f78e5db740d553efbf683757af	refs/heads/release

$ git branch -r
  origin/main
  origin/release                             # push 하면서 원격 추적 브랜치도 생겼다
```

`origin/release` 가 생긴 것은 fetch refspec(`refs/heads/*:refs/remotes/origin/*`) 때문이다. push가 성공하면 Git은 "원격 `refs/heads/release` 가 이 값이 됐다"는 것을 알게 되고, fetch refspec으로 대응하는 `refs/remotes/origin/release` 를 함께 갱신한다.

### 원격 브랜치 지우기

```
$ git push origin :release
To /tmp/remote.git
 - [deleted]         release

$ git ls-remote origin
1618cf235656b3f78e5db740d553efbf683757af	HEAD
1618cf235656b3f78e5db740d553efbf683757af	refs/heads/main
```

`<src>` 를 비우면 "아무것도 없음을 `release` 에 써 달라", 즉 삭제 요청이 된다. `git push origin --delete release` 와 같다.

### + 로 덮어쓰기

로컬 `main` 을 `cf7b65c` 로 되돌리고 다른 커밋 `3ce3f80` 을 만들었다. 원격 `main` 은 여전히 `1618cf2` 다.

```
      1618cf2   ← 원격 main
     /
cf7b65c
     \
      3ce3f80   ← 로컬 main
```

```
$ git push
 ! [rejected]        main -> main (non-fast-forward)

$ git push origin +main
To /tmp/remote.git
 + 1618cf2...3ce3f80 main -> main (forced update)
```

- fast-forward일 때 결과 줄은 `cf7b65c..1618cf2` 처럼 점 두 개다.
- 덮어쓰면 앞에 `+`, 점 세 개, 끝에 `(forced update)` 가 붙는다. 원격 `main` 에서 `1618cf2` 는 이제 닿지 않는다.
- `+` 는 그 refspec 하나에만 적용되고, `--force` 는 명령의 모든 refspec에 적용된다.

### fetch refspec의 +

원격 `main` 이 이렇게 non-fast-forward로 바뀌면, 받는 쪽의 `origin/main` 갱신도 non-fast-forward가 된다. 미리 clone해 둔 저장소(`origin/main` 이 `3ce3f80`)에서, 원격 `main` 이 다시 강제로 `95ec6ff` 로 바뀐 뒤 fetch했다.

```
$ git fetch origin refs/heads/main:refs/remotes/origin/main     # + 없이
From /tmp/remote
 ! [rejected]        main       -> origin/main  (non-fast-forward)

$ git log --oneline -1 origin/main           # 그대로
3ce3f80 다른 갈래

$ git fetch origin                           # config 의 +refs/heads/*:refs/remotes/origin/* 사용
From /tmp/remote
 + 3ce3f80...95ec6ff main       -> origin/main  (forced update)

$ git log --oneline -1 origin/main
95ec6ff 또 다른 갈래
```

`+` 가 없으면 원격이 바뀌었는데도 `origin/main` 이 옛 값에 머문다. `git remote add` 가 fetch refspec에 `+` 를 붙여 두는 이유다.

## 정리

---

> push는 원격이 가진 ref를 확인하고, 원격에 없는 객체만 packfile로 보낸 뒤, 원격 ref를 "이전 값에서 새 값으로" 바꿔 달라고 요청하는 과정이다.

| 단계 | 로컬 | 원격 |
| --- | --- | --- |
| `git remote add` | `.git/config` 에 `[remote "origin"]` 과 fetch refspec 추가 | 변화 없음 |
| ref 확인 | 원격 ref 목록을 받아 fast-forward 여부 검사 | 가진 ref와 해시를 보낸다 |
| 객체 전송 | 원격 ref에서 닿지 않는 객체만 packfile로 보낸다 | 임시 디렉터리에 받는다 |
| ref 갱신 | | `pre-receive`, `update` 통과 후 객체를 옮기고 ref를 바꾼다. 이후 `post-receive` |
| 결과 반영 | `ok` 를 받으면 `refs/remotes/origin/main` 갱신. `-u` 면 `[branch "main"]` 추가 | |

## 참고 자료

---

- [Git의 내부 - 전송 프로토콜 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EB%82%B4%EB%B6%80-%EC%A0%84%EC%86%A1-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C)
- [Git의 내부 - Refspec (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EB%82%B4%EB%B6%80-Refspec)
- [git-push (git-scm.com/docs)](https://git-scm.com/docs/git-push)
- [gitrevisions: 짧은 ref 이름 해석 순서 (git-scm.com/docs)](https://git-scm.com/docs/gitrevisions)
- [git-receive-pack (git-scm.com/docs)](https://git-scm.com/docs/git-receive-pack)
- [githooks (git-scm.com/docs)](https://git-scm.com/docs/githooks)
- [gitprotocol-pack (git-scm.com/docs)](https://git-scm.com/docs/gitprotocol-pack)
- [git-config: receive.unpackLimit (git-scm.com/docs)](https://git-scm.com/docs/git-config#Documentation/git-config.txt-receiveunpackLimit)
