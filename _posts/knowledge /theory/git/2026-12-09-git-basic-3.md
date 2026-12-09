---
title: Git 기초 (3) - .git 안의 객체와 스냅샷
date: 2026-12-09 23:00:00 +0900
categories: [지식 더하기, Git & Github]
tags: [Git]
---

> 글의 명령 출력은 Alpine 3.20 컨테이너의 Git 2.45.4에서 직접 실행한 결과다. 커밋 시각을 `GIT_AUTHOR_DATE`, `GIT_COMMITTER_DATE` 로 고정해서 같은 스크립트를 돌리면 같은 해시가 나온다.

## Main.java 프로젝트 만들기

---

> 실험에 쓸 프로젝트는 `src/Main.java` 와 `README.md` 두 파일뿐이다.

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

> `git init` 은 현재 디렉터리에 빈 Git 저장소, 즉 `.git` 디렉터리를 만드는 명령이다.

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

## 파일의 상태

---

> Pro Git은 작업 디렉터리의 파일을 Tracked와 Untracked로 나누고, Tracked 파일을 다시 Unmodified, Modified, Staged로 나눈다.

![Git 파일 상태 변화 흐름: Untracked, Unmodified, Modified, Staged 사이를 git add, git commit, 파일 수정, git rm --cached로 오가는 그림](../../../../assets/img/git-basic-img2.png)

| 상태 | 기준 | `git status --short` |
| --- | --- | --- |
| Untracked | index에 경로가 없다 | `??` |
| Unmodified | Tracked. HEAD, index, 작업 디렉터리 내용이 같다 | 표시 안 됨 |
| Modified | Tracked. 작업 디렉터리 내용이 index와 다르다 | ` M` |
| Staged | Tracked. index 내용이 HEAD와 다르다 | `M `, 새 파일은 `A ` |

- 이 다섯 이름은 [Pro Git](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-%EC%88%98%EC%A0%95%ED%95%98%EA%B3%A0-%EC%A0%80%EC%9E%A5%EC%86%8C%EC%97%90-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0)의 분류다.
  - Git 공식 문서의 [`git status`(git-scm.com/docs)](https://git-scm.com/docs/git-status) 는 상태 이름 대신 HEAD, index, 작업 디렉터리 중 어디가 서로 다른지로 결과를 나눈다.
- Tracked와 Untracked를 가르는 기준은 커밋 이력이 아니라 `.git/index` 에 경로가 있느냐다.
  - **`git init` 직후에는 `index` 파일 자체가 없으므로 모든 파일이 Untracked다.**
  - `git add` 하면 커밋 전이라도 바로 Tracked가 되고, 커밋한 파일도 `git rm --cached` 로 index에서 빼면 다시 Untracked가 된다.
- ignored는 별도 상태가 아니라 Untracked의 한 종류다.
  - [gitignore 문서](https://git-scm.com/docs/gitignore)는 ignore 대상을 "의도적으로 untracked로 두는 파일"이라고 설명한다.
  - `git status --ignored` 를 줄 때만 `!!` 로 표시된다.

### git status --short의 두 칸

첫 번째 칸(X)은 index의 상태, 두 번째 칸(Y)이 작업 디렉터리의 상태다. 공백은 unmodified, `M` 은 modified, `A` 는 added, `D` 는 deleted를 뜻한다. Untracked 파일은 index에 없으므로 두 칸이 똑같이 `??` 다.

`Main.java` 를 커밋한 뒤 고치고, `git add` 하고, 다시 고치면 표시가 이렇게 바뀐다.

```
$ git status --short
 M src/Main.java          # 작업 디렉터리 ≠ index        → Modified
$ git add src/Main.java
$ git status --short
M  src/Main.java          # index ≠ HEAD                 → Staged
$ vi src/Main.java
$ git status --short
MM src/Main.java          # 둘 다 다름                    → Staged이면서 Modified
```

`MM` 상태에서 `git commit` 하면 작업 디렉터리의 최신 내용이 아니라 index에 올라간 내용이 커밋된다.

긴 형식 출력의 제목도 같은 비교에서 나온다.

```
HEAD의 tree  <-- 비교 -->  index  <-- 비교 -->  작업 디렉터리
   "Changes to be committed"    "Changes not staged for commit"
                                (index에 아예 없는 파일 → "Untracked files")
```

## Main.java가 스냅샷으로 저장되는 과정

---

> `Main.java` 와 `README.md` 를 커밋하면 `objects` 에 blob 2개, tree 2개, commit 1개가 생긴다. 스냅샷이라는 객체가 따로 있는 것이 아니라, commit 하나에서 따라 내려가는 이 다섯 객체를 통틀어 그 시점의 스냅샷이라 부른다.

![Main.java 첫 커밋의 스냅샷: HEAD와 refs/heads/main, 그리고 refs/tags/v1과 tag 객체가 commit 26a3b9a를 가리키고, commit이 tree 44dfdde, tree가 README.md blob과 src tree, src tree가 Main.java blob을 가리키는 구조. 각 객체를 만든 명령 번호 표시](../../../../assets/img/git-basic-img3.png)

### 객체의 종류

- Git 객체는 blob, tree, commit, tag 네 종류뿐이다.
- 네 종류 모두 같은 과정으로 저장된다.
  - 내용 앞에 `타입 크기\0` 머리말을 붙이고, 그 바이트의 SHA-1 값을 이름으로, zlib으로 압축한 바이트를 파일 내용으로 삼는다.

![Main.java가 blob 객체로 저장되는 과정: 파일 내용 116바이트에 머리말 blob 116\0을 붙인 125바이트를 SHA-1로 해싱해 객체 이름 0fa2064...를 얻고, zlib으로 압축한 113바이트를 .git/objects/0f/a206413e... 파일에 저장](../../../../assets/img/git-basic-img4.png)

"머리말을 붙인 바이트"는 파일을 따로 변환한 것이 아니다. 파일은 원래 디스크에 바이트의 나열로 있고, 그 앞에 머리말 바이트를 이어 붙였을 뿐이다. `xxd` 로 보면 왼쪽이 각 바이트의 16진수 값, 오른쪽이 같은 바이트를 글자로 보여 준 것이다.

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

### 내용과 타입이 해시를 정한다

`hello` 한 줄짜리 파일 두 개와 `hello!` 파일 하나로 확인하면 이렇다. 내용이 같은 `a.txt`, `b.txt` 는 같은 해시, 1바이트 다른 `c.txt` 는 전혀 다른 해시가 나온다.

```
$ git hash-object a.txt b.txt c.txt
ce013625030ba8dba906f756967f9e9ca394464a    # a.txt: hello
ce013625030ba8dba906f756967f9e9ca394464a    # b.txt: hello
4effa19f4f75f846c3229b9dbdbad14eff362f32    # c.txt: hello!
```

같은 `hello\n` 내용에 머리말의 타입만 바꿔 해싱하면 네 값이 모두 다르다.

```
$ for t in blob tree commit tag; do (printf "$t 6\0"; cat a.txt) | sha1sum; done
ce013625030ba8dba906f756967f9e9ca394464a  -    # blob 6\0hello\n
149e5b19a5281f340f976d2ba38d4f02d8a6e967  -    # tree 6\0hello\n
656d88de433ec9f9c5d4ed9b2c643844127a0fb4  -    # commit 6\0hello\n
57f49ce8d3d3f00202b6d7e56edbb69bc94b7aa8  -    # tag 6\0hello\n
```

첫 줄의 blob 해시가 `git hash-object a.txt` 결과와 같다. `git hash-object` 는 이 머리말 붙이기와 SHA-1 계산을 대신 해 주는 명령이다.



### git add 시점: blob 생성

`git init` 직후 객체는 0개다. `git add` 를 하면 그 순간 파일 내용이 blob으로 저장된다.

```
$ git add src/Main.java README.md
$ find .git/objects -type f
.git/objects/0f/a206413efce9b8fc5fd3eee5708ceddd4d937f
.git/objects/fc/72a5c1094e203eefcd1c710f060957ebbbaac4
```

`index` 파일도 이때 처음 생긴다. `git ls-files -s` 로 보면 index에는 경로와 blob 해시가 짝지어 있다.

```
$ git ls-files -s
100644 fc72a5c1094e203eefcd1c710f060957ebbbaac4 0	README.md
100644 0fa206413efce9b8fc5fd3eee5708ceddd4d937f 0	src/Main.java
```

커밋 전에 이미 내용은 객체로 들어가 있고, 커밋은 index의 목록으로 tree를 만드는 단계다.

### blob의 내용

`git cat-file` 로 객체를 열어 보면 파일 내용 그대로다.

```
$ git cat-file -t 0fa2064
blob
$ git cat-file -s 0fa2064
116
$ git cat-file -p 0fa2064
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

디스크의 객체 파일은 zlib으로 압축돼 있다. 압축을 풀면 `blob <바이트 수>\0` 헤더 뒤에 파일 내용이 붙어 있다.

```
$ ls -l .git/objects/0f/a206413efce9b8fc5fd3eee5708ceddd4d937f
-r--r--r--    1 root     root           113 ...
$ python3 -c "import zlib,sys;print(repr(zlib.decompress(open(sys.argv[1],'rb').read())))" .git/objects/0f/a206...
b'blob 116\x00public class Main {\n    public static void main(String[] args) {\n        System.out.println("Hello World");\n    }\n}\n'
```

객체 해시는 이 압축 전 바이트(헤더 + 내용)의 SHA-1이다. 헤더를 직접 붙여 `sha1sum` 을 돌려도, `git hash-object` 를 돌려도 같은 값이 나온다.

```
$ (printf 'blob %d\0' $(wc -c < src/Main.java); cat src/Main.java) | sha1sum
0fa206413efce9b8fc5fd3eee5708ceddd4d937f  -
$ git hash-object src/Main.java
0fa206413efce9b8fc5fd3eee5708ceddd4d937f
```

blob에는 파일 이름도 경로도 없다. 그래서 내용이 같으면 이름이 달라도 같은 blob이다. `Main.java` 를 `Copy.java` 로 복사해서 `git add` 해도 객체 수는 1개 그대로이고, 두 경로가 같은 blob을 가리킨다.

```
$ cp src/Main.java src/Copy.java && git add src/Copy.java
$ git ls-files -s
100644 0fa206413efce9b8fc5fd3eee5708ceddd4d937f 0	src/Copy.java
100644 0fa206413efce9b8fc5fd3eee5708ceddd4d937f 0	src/Main.java
```

### git commit 시점: tree와 commit 생성

커밋하면 객체가 5개가 된다. `git add` 때 만든 blob 2개에 tree 2개와 commit 1개가 더해진다.

```
26a3b9afa61091460972ddfd2897973866bfde04 commit
44dfdde3665a5379a972dd3547589478f3263656 tree     (최상위 디렉터리)
ba66b0146bd1c3172c5c8a87ffa8571bdb1eb6ad tree     (src 디렉터리)
fc72a5c1094e203eefcd1c710f060957ebbbaac4 blob     (README.md 내용)
0fa206413efce9b8fc5fd3eee5708ceddd4d937f blob     (Main.java 내용)
```

디렉터리마다 tree가 하나씩 생기고, 파일 이름은 tree에 들어간다.

```
$ git cat-file -p HEAD
tree 44dfdde3665a5379a972dd3547589478f3263656
author me <me@example.com> 1796821200 +0900
committer me <me@example.com> 1796821200 +0900

Hello World

$ git cat-file -p HEAD^{tree}
100644 blob fc72a5c1094e203eefcd1c710f060957ebbbaac4	README.md
040000 tree ba66b0146bd1c3172c5c8a87ffa8571bdb1eb6ad	src

$ git cat-file -p HEAD:src
100644 blob 0fa206413efce9b8fc5fd3eee5708ceddd4d937f	Main.java
```

첫 커밋이라 commit 객체에 `parent` 줄이 없다. tree 항목의 `100644` 는 일반 파일, `040000` 은 하위 디렉터리(tree)다. 실행 파일이면 `100755` 가 된다.

tree 객체도 압축을 풀어 보면 `cat-file -p` 출력과 모양이 다르다. 항목마다 `모드 이름\0` 뒤에 해시가 16진수 문자열이 아니라 20바이트 이진값으로 들어 있다.

```
b'tree 67\x00100644 README.md\x00\xfcr\xa5\xc1\tN >\xef...40000 src\x00\xbaf\xb0\x14k...'
```

`\xfc\x72\xa5\xc1...` 가 `fc72a5c1...`(README.md blob)이고, 디렉터리 모드는 원본에 앞의 0 없이 `40000` 으로 저장된다.

`git init` 직후에는 없던 `refs/heads/main` 이 이때 생긴다. 브랜치는 이 commit 해시를 적어 둔 파일이다.

```
$ cat .git/HEAD
ref: refs/heads/main
$ cat .git/refs/heads/main
26a3b9afa61091460972ddfd2897973866bfde04
```

`objects` 밖에서 `git init` 직후와 달라진 파일은 이렇다(`hooks` 제외).

| 파일 | 생긴 시점 | 내용 |
| --- | --- | --- |
| `index` | `git add` | staging area. 경로와 blob 해시 목록 |
| `refs/heads/main` | `git commit` | `main` 이 가리키는 커밋 해시 |
| `logs/HEAD`, `logs/refs/heads/main` | `git commit` | reflog. HEAD와 브랜치가 가리켜 온 커밋 기록 |
| `COMMIT_EDITMSG` | `git commit` | 마지막 커밋 메시지 |

`HEAD` → `refs/heads/main` → commit → tree → blob 순서로 따라가면 커밋 시점의 파일 내용 전체가 나온다. commit이 입구가 되어 따라 내려갈 수 있는 tree와 blob 전체가 스냅샷이다. 절 맨 위 그림이 이 구조다.

## Goodbye World로 바꾸면

---

> `Main.java` 한 줄을 고쳐 커밋하면 바뀐 파일의 새 blob과, 그 파일까지 이어지는 tree들, 새 commit이 생긴다. 바뀌지 않은 파일은 기존 blob을 그대로 가리킨다.

`"Hello World"` 를 `"Goodbye World"` 로 바꾸고 커밋하면 객체가 5개에서 9개가 된다. 늘어난 4개는 이렇다.

| 객체 | 해시 | 생긴 이유 |
| --- | --- | --- |
| blob | `47067df` | `Main.java` 의 새 내용 |
| tree | `9b981e0` | `src` 의 항목(`Main.java` 의 blob 해시)이 바뀜 |
| tree | `74e9a91` | 최상위의 항목(`src` 의 tree 해시)이 바뀜 |
| commit | `935afe2` | 새 커밋 |

해시는 내용으로 정해지므로, 파일 하나가 바뀌면 그 파일부터 최상위까지 경로에 있는 tree가 모두 새 해시를 갖는다. `README.md` 는 그대로라서 새 최상위 tree도 기존 blob `fc72a5c` 를 가리킨다.

```
$ git cat-file -p HEAD~1^{tree}
100644 blob fc72a5c1094e203eefcd1c710f060957ebbbaac4	README.md
040000 tree ba66b0146bd1c3172c5c8a87ffa8571bdb1eb6ad	src

$ git cat-file -p HEAD^{tree}
100644 blob fc72a5c1094e203eefcd1c710f060957ebbbaac4	README.md
040000 tree 9b981e004e6e965e563f253a04f7773dbe69e81d	src
```

```
commit 935afe2 "Goodbye World"          commit 26a3b9a "Hello World"
  parent ------------------------------>  (parent 없음)
  tree 74e9a91 (/)                        tree 44dfdde (/)
    ├── README.md  blob fc72a5c  <--같은 객체-->  ├── README.md  blob fc72a5c
    └── src  tree 9b981e0                   └── src  tree ba66b01
          └── Main.java  blob 47067df             └── Main.java  blob 0fa2064
```

### 변경 내용은 따로 저장되지 않는다

새 blob `47067df` 에는 바뀐 한 줄이 아니라 `Main.java` 내용 전체가 들어 있다. 이전 blob `0fa2064` 도 그대로 남아 있다.

```
$ git cat-file -p HEAD~1:src/Main.java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
$ git cat-file -p HEAD:src/Main.java
public class Main {
    public static void main(String[] args) {
        System.out.println("Goodbye World");
    }
}
```

"Hello를 Goodbye로 바꿨다"는 정보는 어느 객체에도 없다. `git diff` 는 두 커밋의 tree를 비교해 해시가 다른 항목을 찾고, 그 두 blob의 내용을 그때 비교해서 출력한다.

```
$ git diff-tree -r HEAD~1 HEAD
:100644 100644 0fa206413efce9b8fc5fd3eee5708ceddd4d937f 47067dfd347705d9a3af48d631a4e085cdefed16 M	src/Main.java

$ git diff HEAD~1 HEAD
diff --git a/src/Main.java b/src/Main.java
index 0fa2064..47067df 100644
--- a/src/Main.java
+++ b/src/Main.java
@@ -1,5 +1,5 @@
 public class Main {
     public static void main(String[] args) {
-        System.out.println("Hello World");
+        System.out.println("Goodbye World");
     }
 }
```

`index 0fa2064..47067df` 줄이 비교한 두 blob의 해시다. tree에서 해시가 같은 `README.md` 는 내용을 열어 보지 않고 건너뛴다.

## 매번 파일 전체를 저장하는가

---

> 객체 하나하나는 파일 전체를 담지만, packfile로 묶일 때 비슷한 객체끼리는 델타로 압축된다.

지금까지 본 객체는 loose object다. 객체 하나가 파일 하나이고, 각자 zlib으로만 압축돼 있다. 한 줄만 바꿔도 파일 전체가 새로 저장된다.

`git gc` 를 돌리면 loose object가 packfile 하나로 묶인다.

```
$ git gc -q
$ find .git/objects -type f
.git/objects/info/commit-graph
.git/objects/info/packs
.git/objects/pack/pack-e6aa4487....idx
.git/objects/pack/pack-e6aa4487....pack
.git/objects/pack/pack-e6aa4487....rev
```

`git verify-pack -v` 로 pack 안의 객체를 보면 이렇다.

```
$ git verify-pack -v .git/objects/pack/*.idx
935afe2... commit 200 145 12
26a3b9a... commit 150 114 157
fc72a5c... blob   7 16 271
47067df... blob   118 108 287
74e9a91... tree   67 77 395
9b981e0... tree   37 48 472
44dfdde... tree   67 77 520
ba66b01... tree   37 48 597
0fa2064... blob   28 38 645 1 47067dfd347705d9a3af48d631a4e085cdefed16
non delta: 8 objects
chain length = 1: 1 object
```

| 열 | 의미 |
| --- | --- |
| 3번째 | 객체 크기 (델타면 델타 데이터 크기) |
| 4번째 | pack 안에서 압축된 크기 |
| 5번째 | pack 안의 위치(offset) |
| 6, 7번째 | 델타 체인 깊이, 기준(base) 객체 해시 |

마지막 줄이 델타다. 이전 내용인 `Hello World` blob(`0fa2064`)이 116바이트 전체가 아니라 새 blob `47067df` 기준의 28바이트 델타로 저장됐다. 새 내용인 `Goodbye World` blob은 118바이트 전체가 그대로 들어 있다.

SVN 같은 델타 방식 VCS가 이전 버전에 변경분을 쌓는 것과 방향이 반대다. 이 실험에서는 최신 버전이 온전한 형태로 있고 옛 버전이 그걸 기준으로 복원된다. 어떤 객체를 기준으로 삼을지는 커밋 순서가 아니라 pack을 만들 때 Git이 비슷한 객체를 골라 정한다.

packfile은 다음 때 만들어진다.

- `git gc` 를 직접 실행할 때
- loose object가 `gc.auto`(기본 6700개)를 넘어 커밋 등의 끝에 `git gc --auto` 가 실제로 돌 때
- `push`, `fetch`, `clone` 으로 객체를 주고받을 때 (전송 자체가 packfile 형식)

그래서 Git의 스냅샷은 데이터 모델이고, 델타는 저장 공간을 줄이는 압축 방식이다. 델타로 저장된 객체도 `git cat-file -p 0fa2064` 로 열면 전체 내용이 나오고, 해시도 전체 내용 기준 그대로다.

## 정리

---

> 커밋은 "무엇이 바뀌었나"가 아니라 "그 시점에 모든 파일이 어떤 내용이었나"를 객체로 저장한다.

| 질문 | 답 |
| --- | --- |
| 스냅샷에 저장되는 것 | commit → 최상위 tree → 하위 tree → blob으로 이어지는 객체 묶음 |
| 파일 내용 | blob에 전체 내용. 이름은 없음 |
| 파일 이름과 디렉터리 구조 | tree |
| 변경 내용(diff) | 저장하지 않음. 두 tree와 blob을 비교해 그때 계산 |
| 안 바뀐 파일 | 같은 blob을 다시 가리킴. 새로 저장하지 않음 |
| 저장 공간 | loose object는 zlib 압축, packfile에서는 비슷한 객체끼리 델타 압축 |

## 참고 자료

---

- [Git의 내부 - Git 개체 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EB%82%B4%EB%B6%80-Git-%EA%B0%9C%EC%B2%B4)
- [Git의 내부 - Packfile (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EB%82%B4%EB%B6%80-Packfile)
- [Git의 내부 - Plumbing 명령과 Porcelain 명령 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EB%82%B4%EB%B6%80-Plumbing-%EB%AA%85%EB%A0%B9%EA%B3%BC-Porcelain-%EB%AA%85%EB%A0%B9)
- [git-init (git-scm.com/docs)](https://git-scm.com/docs/git-init)
- [gitrepository-layout (git-scm.com/docs)](https://git-scm.com/docs/gitrepository-layout)
- [Git의 기초 - 수정하고 저장소에 저장하기 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-%EC%88%98%EC%A0%95%ED%95%98%EA%B3%A0-%EC%A0%80%EC%9E%A5%EC%86%8C%EC%97%90-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0)
- [git-status (git-scm.com/docs)](https://git-scm.com/docs/git-status)
- [gitignore (git-scm.com/docs)](https://git-scm.com/docs/gitignore)
- [git-cat-file (git-scm.com/docs)](https://git-scm.com/docs/git-cat-file)
- [git-verify-pack (git-scm.com/docs)](https://git-scm.com/docs/git-verify-pack)
- [git-gc (git-scm.com/docs)](https://git-scm.com/docs/git-gc)
- [gitformat-pack (git-scm.com/docs)](https://git-scm.com/docs/gitformat-pack)
