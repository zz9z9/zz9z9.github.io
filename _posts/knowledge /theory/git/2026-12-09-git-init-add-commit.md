---
title: Git - init, add, commit 흐름 및 스냅샷 살펴보기
date: 2026-12-09 23:00:00 +0900
categories: [지식 더하기, Git & Github]
tags: [Git]
---

버전 관리 도구로서 Git이 하는 일 중 하나는 **이력을 남기는 일**이다. <br> 파일을 언제 어떻게 바꿨는지 스냅샷으로 기록해 두고, 이전 상태와 비교하거나 그 상태로 되돌린다. <br> `init`, `add`, `commit` 이 여기에 속하고, 원격 저장소 없이 내 컴퓨터 안에서 완결된다.

> 글의 명령 출력은 Alpine 3.20 컨테이너의 Git 2.45.4에서 직접 실행한 결과다. <br>
> 커밋 시각을 `GIT_AUTHOR_DATE`, `GIT_COMMITTER_DATE` 로 고정해서 같은 스크립트를 돌리면 같은 해시가 나온다.

## Main.java 프로젝트 만들기

---

```
$ tree
.
├── README.md
└── src
    └── Main.java
```

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

`README.md` 에는 `# demo` 한 줄만 있다. 이 상태의 디렉터리는 Git과 아무 관계가 없는 평범한 폴더라서 `git status` 가 실패한다.

```
$ git status
fatal: not a git repository (or any of the parent directories): .git
```

Git은 현재 디렉터리부터 상위로 올라가며 `.git` 디렉터리를 찾고, 없으면 저장소가 아니라고 판단한다.

## git init

---

> `git init` 은 이 디렉터리를 버전 관리 대상으로 삼겠다는 선언이다. <br>
> 실제로는 현재 디렉터리에 빈 Git 저장소, 즉 `.git` 디렉터리를 만드는 명령이다.

```
$ git init
Initialized empty Git repository in /tmp/hello/.git/
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint:
hint: 	git config --global init.defaultBranch <name>
...
```

- 출력의 "empty"대로 저장소는 비어 있다.
  - `src/Main.java` 와 `README.md` 는 그대로이고, `.git` 안으로 복사되지도 않는다.
- 첫 브랜치 이름은 `init.defaultBranch` 설정을 따르고, 설정이 없으면 `master` 를 쓰면서 위 hint를 출력한다.
  - 이 글에서는 `git init -b main` 으로 `main` 을 지정했다.
- 이미 저장소인 디렉터리에서 다시 실행해도 기존 이력을 지우지 않는다(reinitialize).

`ls -a` 로 보면 `.git` 하나가 늘었다. 이름이 `.` 으로 시작하는 숨김 디렉터리라 `-a` 없이는 보이지 않는다.

```
$ ls -a
.  ..  .git  README.md  src
```

`.git` 이 곧 **로컬 저장소**다.

## git init이 만든 .git

---

> `git init` 직후의 `.git` 에는 저장소의 뼈대만 있고, 파일 내용을 담는 `objects` 디렉터리는 비어 있다.


```
$ tree -a .git
.git
├── HEAD              # 현재 브랜치. "ref: refs/heads/main" 한 줄
├── branches          # 옛 방식의 원격 저장소 단축 이름. 지금은 거의 쓰이지 않는다
├── config            # 이 저장소의 설정 (git config --local 이 쓰는 파일)
├── description       # GitWeb에서 쓰는 저장소 설명
├── hooks             # 커밋, push 등의 시점에 실행할 스크립트
│   └── *.sample      #   pre-commit.sample 같은 예시 파일 13개만 있다
├── info
│   └── exclude       # .gitignore 와 같은 역할이지만 저장소에 올리지 않는 로컬 파일
├── objects           # 파일 내용, 디렉터리 구조, 커밋이 객체로 저장되는 곳. 지금은 비어 있다
│   ├── info
│   └── pack          # 객체를 묶은 packfile이 들어갈 자리
└── refs
    ├── heads         # 브랜치. 브랜치마다 커밋 해시 한 줄짜리 파일이 생긴다
    └── tags          # 태그
```

- `HEAD` 는 `refs/heads/main` 을 가리키지만, 그 파일은 아직 없다.
  - 커밋이 하나도 없어서 브랜치가 가리킬 대상이 없기 때문이다.
  - 그래서 `git log` 는 실패하고, `git status` 는 두 파일을 아직 추적하지 않는 파일(untracked)로 보여 준다.

```
$ git log
fatal: your current branch 'main' does not have any commits yet

$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.md
	src/
```

- `objects` 가 비어 있다는 것은 `Main.java` 의 내용이 아직 Git 어디에도 없다는 뜻이다.
- 내용은 `git add` 와 `git commit` 을 거치며 `objects` 에 객체로 쌓이고, 그 객체 묶음이 스냅샷이 된다.

![git init 직후: .git/HEAD는 refs/heads/main을 가리키지만 refs/heads/main 파일은 아직 없고, .git/objects는 비어 있는 상태](../../../../assets/img/git-basic-img5.png)

## git add

---

> `git add` 는 다음 버전에 넣을 파일과 그 시점의 내용을 고르는 단계다. <br>
> 실제로는 파일의 현재 내용을 blob 객체로 `objects` 에 저장하고, `.git/index` 에 그 경로와 blob 해시를 적는다.

blob은 파일 내용만 담는 Git 객체다. 파일 이름과 경로는 들어 있지 않다.

```
$ git add src/Main.java README.md

$ ls .git
HEAD  branches  config  description  hooks  index  info  objects  refs
                                             # index: git init 직후엔 없던 파일. 이때 생긴다

$ find .git/objects -type f                  # 커밋 전인데 blob 2개가 이미 저장됐다
.git/objects/fc/72a5c1094e203eefcd1c710f060957ebbbaac4    # README.md 내용
.git/objects/0f/a206413efce9b8fc5fd3eee5708ceddd4d937f    # Main.java 내용

$ git ls-files -s                            # index 읽기. 한 줄이 파일 하나
100644 fc72a5c1094e203eefcd1c710f060957ebbbaac4 0	README.md
100644 0fa206413efce9b8fc5fd3eee5708ceddd4d937f 0	src/Main.java
# 모드   blob 해시                                stage 번호(평소 0, merge 충돌 때만 1~3)  경로

$ git status                                 # index에 경로가 생겨 Untracked → Tracked
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   README.md
	new file:   src/Main.java
```

![git add 직후: .git/index가 생겨 README.md와 src/Main.java 경로가 각각 blob fc72a5c와 0fa2064를 가리키고, .git/objects에는 blob 2개만 있다. refs/heads/main은 아직 없다](../../../../assets/img/git-basic-img6.png)

## git commit

---

> `git commit` 은 고른 내용을 하나의 버전으로 확정해 이력에 남긴다. <br>
> 실제로는 index의 목록으로 tree와 commit 객체를 만들어 스냅샷(commit → tree → blob)을 완성하고, 브랜치(`refs/heads/main`)가 그 commit을 가리키게 한다. <br>
> 즉, 작업 디렉터리의 파일을 다시 읽지 않고 index에 적힌 "경로 → blob 해시" 목록만 가지고 만든다.

```
$ git commit -m "Hello World"
[main (root-commit) 26a3b9a] Hello World     # root-commit: 부모가 없는 첫 커밋
 2 files changed, 6 insertions(+)
 create mode 100644 README.md
 create mode 100644 src/Main.java

$ find .git/objects -type f                  # blob 2개에 tree 2개, commit 1개가 더해졌다
.git/objects/44/dfdde3665a5379a972dd3547589478f3263656    # tree (최상위 디렉터리)
.git/objects/fc/72a5c1094e203eefcd1c710f060957ebbbaac4    # blob (README.md, git add 때 생김)
.git/objects/26/a3b9afa61091460972ddfd2897973866bfde04    # commit
.git/objects/ba/66b0146bd1c3172c5c8a87ffa8571bdb1eb6ad    # tree (src 디렉터리)
.git/objects/0f/a206413efce9b8fc5fd3eee5708ceddd4d937f    # blob (Main.java, git add 때 생김)

$ cat .git/refs/heads/main                   # git init 직후 없던 브랜치 파일. 새 commit 해시가 적혔다
26a3b9afa61091460972ddfd2897973866bfde04

$ git ls-files -s                            # index는 git add 때와 그대로다
100644 fc72a5c1094e203eefcd1c710f060957ebbbaac4 0	README.md
100644 0fa206413efce9b8fc5fd3eee5708ceddd4d937f 0	src/Main.java

$ git status                                 # HEAD = index = 작업 디렉터리
On branch main
nothing to commit, working tree clean
```

- blob은 새로 만들지 않는다. index에 적힌 blob 해시를 tree에 옮겨 적는다.
- 디렉터리마다 tree가 하나씩 생기고, 파일 이름은 tree에 들어간다.
- `HEAD` → `refs/heads/main` → commit → tree → blob 순서로 따라가면 커밋 시점의 파일 내용 전체가 나온다. commit 하나에서 따라 내려가는 이 객체 묶음이 스냅샷이다.

![git commit 직후: refs/heads/main이 생겨 commit 26a3b9a를 가리키고, commit이 tree 44dfdde, tree가 README.md blob과 src tree, src tree가 Main.java blob을 가리킨다. index 목록은 그대로다](../../../../assets/img/git-basic-img7.png)

## Main.java 수정, Sub.java 추가 후 다시 커밋

---

> `Main.java` 를 고치고 `Sub.java` 를 추가해 커밋하면 바뀌거나 새로 생긴 파일의 blob과, 그 파일까지 이어지는 tree들, 새 commit이 생긴다. 바뀌지 않은 파일은 기존 blob을 그대로 가리킨다.

`src/Sub.java` 는 두 줄짜리 파일이다.

```java
public class Sub {
}
```

```
$ sed -i 's/Hello World/Goodbye World/' src/Main.java   # 작업 디렉터리만 바뀐다. objects는 5개 그대로
$ git status --short
 M src/Main.java                             # Tracked 파일 수정 → Modified
?? src/Sub.java                              # index에 없는 새 파일 → Untracked

$ git add src/Main.java src/Sub.java         # blob 2개(47067df, a9a29ea) 생성. objects 7개
$ git ls-files -s                            # Main.java 줄의 해시가 바뀌고 Sub.java 줄이 생겼다
100644 fc72a5c1094e203eefcd1c710f060957ebbbaac4 0	README.md
100644 47067dfd347705d9a3af48d631a4e085cdefed16 0	src/Main.java
100644 a9a29ea27b3ad2d0f50fe0de2dacb6d535287d4d 0	src/Sub.java

$ git commit -m "Goodbye World, Sub 추가"     # tree 2개, commit 1개 생성. objects 10개
[main cf7b65c] Goodbye World, Sub 추가
 2 files changed, 3 insertions(+), 1 deletion(-)
 create mode 100644 src/Sub.java

$ cat .git/refs/heads/main                   # 브랜치가 새 commit으로 옮겨졌다
cf7b65c87f971caaf9268160f06c568daea93c16

$ git cat-file -p HEAD                       # 두 번째 커밋부터는 parent 줄이 생긴다
tree e153e0fc28846351862a8d3016f743b902a39b29
parent 26a3b9afa61091460972ddfd2897973866bfde04
author me <me@example.com> 1796821800 +0900
committer me <me@example.com> 1796821800 +0900

Goodbye World, Sub 추가

$ git log --oneline                          # parent를 따라 이전 커밋으로 이어진다
cf7b65c Goodbye World, Sub 추가
26a3b9a Hello World
```

![Main.java를 고치고 Sub.java를 추가해 다시 커밋한 뒤: 새 스냅샷은 commit cf7b65c에서 tree e153e0f, src tree 119cbc3, blob 47067df와 a9a29ea, README.md blob fc72a5c로 이어지는 객체 6개이고, 이전 스냅샷 commit 26a3b9a의 객체 5개도 그대로 남는다. 두 스냅샷은 README.md blob fc72a5c를 함께 가리키고, 새 commit은 parent로 26a3b9a를 가리킨다. refs/heads/main은 cf7b65c로 바뀌고 index에는 Main.java 줄이 47067df로 바뀌고 Sub.java 줄이 생긴다](../../../../assets/img/git-basic-img8.png)

객체는 5개에서 10개가 됐다. 늘어난 5개는 이렇다.

| 객체 | 해시 | 생긴 이유 |
| --- | --- | --- |
| blob | `47067df` | `Main.java` 의 새 내용 |
| blob | `a9a29ea` | 새 파일 `Sub.java` 의 내용 |
| tree | `119cbc3` | `src` 의 항목이 바뀜 (`Main.java` 의 blob 해시 변경, `Sub.java` 항목 추가) |
| tree | `e153e0f` | 최상위의 항목(`src` 의 tree 해시)이 바뀜 |
| commit | `cf7b65c` | 새 커밋 |

해시는 내용으로 정해지므로, 파일이 바뀌거나 추가되면 그 파일부터 최상위까지 경로에 있는 tree가 모두 새 해시를 갖는다. `README.md` 는 그대로라서 새 최상위 tree도 기존 blob `fc72a5c` 를 가리킨다.

```
$ git cat-file -p HEAD~1^{tree}              # 이전 최상위 tree
100644 blob fc72a5c1094e203eefcd1c710f060957ebbbaac4	README.md
040000 tree ba66b0146bd1c3172c5c8a87ffa8571bdb1eb6ad	src

$ git cat-file -p HEAD^{tree}                # 새 최상위 tree. README.md는 같은 blob, src만 새 tree
100644 blob fc72a5c1094e203eefcd1c710f060957ebbbaac4	README.md
040000 tree 119cbc32dbd5a3fd3afeb90b743e79547989d34a	src

$ git cat-file -p HEAD~1:src                 # 이전 src tree
100644 blob 0fa206413efce9b8fc5fd3eee5708ceddd4d937f	Main.java

$ git cat-file -p HEAD:src                   # 새 src tree. Main.java 해시가 바뀌고 Sub.java 항목이 늘었다
100644 blob 47067dfd347705d9a3af48d631a4e085cdefed16	Main.java
100644 blob a9a29ea27b3ad2d0f50fe0de2dacb6d535287d4d	Sub.java
```

## 객체의 종류

---

> Git 객체는 blob, tree, commit, tag 네 종류이고, 모두 같은 과정으로 저장된다.

내용 앞에 `타입 크기\0` 머리말을 붙이고, 그 바이트의 SHA-1 값을 이름으로, zlib으로 압축한 바이트를 파일 내용으로 삼는다.

![Main.java가 blob 객체로 저장되는 과정: 파일 내용 116바이트에 머리말 blob 116\0을 붙인 125바이트를 SHA-1로 해싱해 객체 이름 0fa2064...를 얻고, zlib으로 압축한 113바이트를 .git/objects/0f/a206413e... 파일에 저장](../../../../assets/img/git-basic-img4.png)


- "머리말을 붙인 바이트"는 파일을 따로 변환한 것이 아니다.
- 파일은 원래 디스크에 바이트의 나열로 있고, 그 앞에 머리말 바이트를 이어 붙였을 뿐이다.
- `xxd` 로 보면 왼쪽이 각 바이트의 16진수 값, 오른쪽이 같은 바이트를 글자로 보여 준 것이다.

```
$ (printf 'blob 116\0'; cat src/Main.java) | xxd | head -3
00000000: 626c 6f62 2031 3136 0070 7562 6c69 6320  blob 116.public
00000010: 636c 6173 7320 4d61 696e 207b 0a20 2020  class Main {.
00000020: 2070 7562 6c69 6320 7374 6174 6963 2076   public static v
```

| 바이트 (16진수) | 글자 | 부분 |
| --- | --- | --- |
| `62 6c 6f 62` | `blob` | 타입 |
| `20` | 공백 | 타입과 크기 사이 구분 |
| `31 31 36` | `116` | 크기 (숫자를 글자로 적음) |
| `00` | `\0` | 머리말 끝을 표시하는 0바이트 |
| `70 75 62 ...` | `public class Main {...` | `Main.java` 의 바이트 그대로 |

- 머리말 9바이트와 파일 116바이트를 합친 125바이트가 SHA-1의 입력이다.
- `{` 뒤의 `0a` 는 줄바꿈 문자다. 공백이나 줄바꿈 하나만 바뀌어도 바이트가 달라지므로 해시도 달라진다.

- SHA-1은 같은 입력이면 늘 같은 값을, 1바이트만 달라도 전혀 다른 값을 낸다.
  - 그래서 내용이 같은 객체는 이름도 같고, 타입이 다르면 내용이 같아도 이름이 다르다.

> 객체 파일(`.git/objects/..`)은 zlib으로 압축돼 있다. 압축을 풀면 해싱에 쓰인 "머리말 + 내용" 바이트가 그대로 나온다. 타입별로 풀어 본 앞부분은 이렇다.

| 타입 | 객체 파일의 압축을 푼 바이트 (앞부분) | 담는 것 |
| --- | --- | --- |
| blob | `blob 116\0public class Main {...` | 파일 내용 그대로. 파일 이름은 없다 |
| tree | `tree 67\0100644 README.md\0<20바이트 해시>40000 src\0<20바이트 해시>` | 디렉터리 하나. 항목마다 모드, 이름, 가리키는 blob 또는 tree의 해시 |
| commit | `commit 150\0tree 44dfdde...\nauthor me ...\n\nHello World\n` | 최상위 tree 해시, 부모 커밋 해시, 작성자, 시각, 메시지 |
| tag | `tag 126\0object 26a3b9a...\ntype commit\ntag v1\n...` | 대상 객체 해시와 타입, 태그 이름, 메시지 |

tag 객체는 `git tag -a` 로 만든 annotated tag일 때만 생긴다. `-a` 없이 만든 lightweight tag는 `refs/tags/` 아래에 커밋 해시 한 줄짜리 파일만 남긴다(문서 기준).

## 참고 자료

---

- [Git의 내부 - Git 개체 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EB%82%B4%EB%B6%80-Git-%EA%B0%9C%EC%B2%B4)
- [Git의 내부 - Plumbing 명령과 Porcelain 명령 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EB%82%B4%EB%B6%80-Plumbing-%EB%AA%85%EB%A0%B9%EA%B3%BC-Porcelain-%EB%AA%85%EB%A0%B9)
- [git-init (git-scm.com/docs)](https://git-scm.com/docs/git-init)
- [gitrepository-layout (git-scm.com/docs)](https://git-scm.com/docs/gitrepository-layout)
- [git-cat-file (git-scm.com/docs)](https://git-scm.com/docs/git-cat-file)
