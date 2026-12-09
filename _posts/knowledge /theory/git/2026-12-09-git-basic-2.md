---
title: Git 기초 (2) - 커밋, 브랜치, merge와 rebase
date: 2026-12-09 22:30:00 +0900
categories: [지식 더하기, Git & Github]
tags: [Git]
---

> 글의 명령 출력은 Alpine 3.20 컨테이너의 Git 2.45.4에서 직접 실행한 결과다. 커밋 시각을 `GIT_AUTHOR_DATE`, `GIT_COMMITTER_DATE` 로 고정해서 같은 스크립트를 돌리면 같은 해시가 나온다.

## 저장소와 세 영역

---

> 저장소(repository)는 코드와 그 코드의 전체 변경 이력을 담는 공간이다.

저장소는 두 곳에 있다.

| 구분 | 위치 |
| --- | --- |
| 로컬 저장소 | 내 컴퓨터의 `.git` 디렉터리 |
| 원격 저장소(remote) | GitHub, 사내 Git 서버 등 |

`git clone` 으로 받은 저장소에는 원격 저장소가 `origin` 이라는 별칭으로 등록된다. `origin/main` 은 "마지막으로 받아 온 시점의 원격 `main` 브랜치"를 로컬에 기록해 둔 참조다.

로컬 안에서는 파일이 세 영역을 거쳐 커밋된다.

```
working tree  --git add-->  staging area(index)  --git commit-->  로컬 저장소
(작업 중인 파일)              (다음 커밋에 넣을 변경)                 (커밋 이력)
```

staging area는 변경 사항 중 이번 커밋에 넣을 것만 골라 두는 중간 단계다. `A.txt`, `B.txt` 를 둘 다 고친 뒤 `A.txt` 만 `git add` 하면 `git status -s` 가 두 파일을 다르게 표시한다.

```
$ git add A.txt
$ git status -s
M  A.txt
 M B.txt
```

왼쪽 칸은 staging area, 오른쪽 칸은 working tree 상태다. 이 상태에서 `git commit` 하면 `A.txt` 의 변경만 커밋된다.

## 커밋

---

> 커밋은 특정 시점의 프로젝트 전체를 저장한 스냅샷이고, 자기 바로 앞 커밋(부모)을 가리킨다.

### 커밋 객체의 내용

`git cat-file -p` 로 커밋 객체를 그대로 열어 볼 수 있다. `A`, `B`, `C` 세 커밋을 차례로 만든 뒤 마지막 커밋 `C` 를 열면 이렇다.

```
$ git cat-file -p HEAD
tree 8e81324ec3b9ce788d28b32692a07acc41e22cb1
parent c546b6b4c0b54740a5dbde52c2bf13d259416e6e
author me <me@example.com> 1796778000 +0900
committer me <me@example.com> 1796778000 +0900

C
```

| 필드 | 의미 |
| --- | --- |
| `tree` | 이 시점의 전체 파일 구조(스냅샷)를 가리키는 해시 |
| `parent` | 부모 커밋의 해시 (`B`) |
| `author`, `committer` | 작성자와 커밋한 사람, 시각 |
| 마지막 줄 | 커밋 메시지 |

커밋에 저장되는 것은 "이전 커밋과의 차이(diff)"가 아니라 `tree` 가 가리키는 전체 스냅샷이다. diff는 `git show` 같은 명령이 부모의 tree와 비교해서 그때그때 계산한다.

### 커밋 해시

커밋 해시는 위 객체 내용 전체를 해싱한 값이다(기본은 SHA-1). 객체 내용을 다시 해싱하면 같은 값이 나온다.

```
$ git rev-parse HEAD
1ec79514dae3613f2b8ecc9345ed93ff4685e22e
$ git cat-file commit HEAD | git hash-object -t commit --stdin
1ec79514dae3613f2b8ecc9345ed93ff4685e22e
```

그래서 `tree`, `parent`, 작성자, 시각, 메시지 중 하나라도 바뀌면 해시가 바뀐다. 해시가 다르면 Git에게는 다른 커밋이다.

### 부모를 가리키는 구조

커밋은 부모만 알고 자식은 모른다.

```
A <- B <- C
```

`C` 는 "내 부모는 `B`"라는 정보를 갖고 있고, `B` 는 "내 부모는 `A`"를 갖고 있다. `A` 에는 `B`, `C` 에 대한 정보가 없다. 최신 커밋 하나만 알면 부모를 따라가며 전체 이력을 복원할 수 있다.

## 브랜치와 HEAD

---

> 브랜치는 커밋 하나의 해시를 담은 포인터이고, HEAD는 지금 체크아웃한 브랜치를 가리키는 포인터다.

둘 다 `.git` 아래의 평범한 텍스트 파일이다.

```
$ cat .git/HEAD
ref: refs/heads/main
$ cat .git/refs/heads/main
1ec79514dae3613f2b8ecc9345ed93ff4685e22e
```

`main` 브랜치 파일에는 커밋 `C` 의 해시 한 줄만 들어 있다. `main` 의 이력이라는 것은 `C` 에서 부모를 따라 `B`, `A` 로 거슬러 올라간 결과다.

```
HEAD -> main -> C -> B -> A
```

새 커밋을 만들면 HEAD가 가리키는 브랜치 파일의 해시가 새 커밋으로 바뀐다. 브랜치를 새로 만드는 것도 해시 한 줄짜리 파일을 하나 더 만드는 일이라서, 같은 커밋에서 출발해 서로 독립적으로 커밋을 쌓을 수 있다.

## fetch, pull, push

---

> 로컬과 원격 저장소 사이에서 커밋을 주고받는 명령은 세 가지다.

| 명령 | 동작 |
| --- | --- |
| `fetch` | 원격의 새 커밋을 받아 `origin/main` 같은 원격 추적 브랜치만 갱신한다. 로컬 브랜치는 그대로다. |
| `pull` | `fetch` 후 받아 온 커밋을 현재 브랜치에 합친다(merge 또는 rebase). |
| `push` | 로컬 커밋을 원격으로 올리고 원격 브랜치를 갱신한다. |

원격 `main` 에 커밋 `R1` 이 추가된 상태에서 `fetch` 만 하면 `origin/main` 만 앞으로 간다.

```
$ git fetch
$ git log --oneline -1 main
42a070e E
$ git log --oneline -1 origin/main
268e4a4 R1
$ git status -sb
## main...origin/main [behind 1]

$ git pull
$ git log --oneline -1 main
268e4a4 R1
```

로컬과 원격 양쪽에 서로 다른 커밋이 쌓인 상태(아래 diverge)에서 `pull` 할 때는 버전에 따라 동작이 다르다.

| 버전 | 합치는 방식을 설정하지 않았을 때 |
| --- | --- |
| 2.29.2 | 경고(`Pulling without specifying how to reconcile divergent branches is discouraged`)만 출력하고 merge 커밋을 만든다. |
| 2.45.4 | `fatal: Need to specify how to reconcile divergent branches.` 로 거부한다. |

`git config pull.rebase false`(merge), `git config pull.rebase true`(rebase), `git config pull.ff only`(fast-forward만 허용) 중 하나를 설정하거나, 실행할 때 `--rebase`, `--no-rebase`, `--ff-only` 를 붙이면 된다.

## 두 브랜치 합치기

---

> 두 브랜치를 합치는 방법은 fast-forward, merge, squash merge, rebase가 있고, 방법마다 남는 커밋 그래프가 다르다.

### diverge

`C` 에서 `feature` 브랜치를 만들어 `D`, `E` 를 커밋하고, `main` 에는 `F`, `G` 를 커밋했다. 공통 조상 `C` 이후 양쪽에 각자 커밋이 쌓인 이 상태를 diverge라고 한다.

```
$ git log --oneline --graph --all
* 9eae1ab E
* 85a61ee D
| * 3f5c942 G
| * b0c4137 F
|/
* 1ec7951 C
* c546b6b B
* b07e5d3 A

$ git merge-base main feature
1ec7951 C
```

이후 예시는 모두 이 상태에서 출발한다.

### merge

```
$ git merge feature
$ git log --oneline --graph
*   2935946 Merge branch 'feature' into m-test
|\
| * 9eae1ab E
| * 85a61ee D
* | 3f5c942 G
* | b0c4137 F
|/
* 1ec7951 C

$ git cat-file -p HEAD
tree 90dde669909a6085055d711973101515954e1a59
parent 3f5c942dcd40051043c5ab2843016740f1207ea2
parent 9eae1ab2b6e3cb4565b694b08d1da6904a3b5f73
...
```

양쪽을 합친 머지 커밋(`2935946`)이 새로 생기고, 이 커밋은 `parent` 가 `G`, `E` 두 개다. 두 갈래의 이력이 그대로 남는다.

### squash merge

`git merge --squash` 는 `feature` 의 변경을 working tree와 staging area에만 반영하고 커밋은 만들지 않는다.

```
$ git merge --squash feature
Squash commit -- not updating HEAD
Automatic merge went well; stopped before committing as requested
$ git commit -m "S (D+E)"
$ git log --oneline --graph
* a6fa4ae S (D+E)
* 3f5c942 G
* b0c4137 F
* 1ec7951 C
$ git cat-file -p HEAD | grep parent
parent 3f5c942dcd40051043c5ab2843016740f1207ea2
```

`D`, `E` 의 변경이 커밋 `S` 하나로 합쳐지고, `S` 의 부모는 `G` 하나뿐이다. `S` 는 `feature` 브랜치와 연결 정보가 없어서, 그래프만 봐서는 `D`, `E` 에서 왔다는 것을 알 수 없다. GitHub PR의 "Squash and merge"가 이 방식이다.

### rebase

`feature` 에서 `git rebase main` 을 실행하면 `D`, `E` 를 `G` 뒤에 다시 쌓는다.

```
before:                     after:
9eae1ab E                   * 42a070e E
85a61ee D                   * 46346da D
                            * 3f5c942 G
                            * b0c4137 F
                            * 1ec7951 C
```

메시지는 그대로 `D`, `E` 인데 해시가 `85a61ee` → `46346da`, `9eae1ab` → `42a070e` 로 바뀌었다. 원래 `D` 와 새 `D'` 의 객체를 비교하면 이유가 보인다.

```
D (원래)
tree 3ae97ef9eece248729b072e2b9ad91e76a3f310f
parent 1ec79514dae3613f2b8ecc9345ed93ff4685e22e   <- C

D' (rebase 후)
tree df22e841e23e89d61874d6a932bcc525c381cd31
parent 3f5c942dcd40051043c5ab2843016740f1207ea2   <- G
```

`parent` 가 `C` 에서 `G` 로 바뀌었고, `tree` 도 바뀌었다. 커밋은 전체 스냅샷이라 `D'` 의 tree에는 `D` 의 변경에 더해 `F`, `G` 가 추가한 파일까지 들어 있기 때문이다. rebase는 커밋을 옮기는 것이 아니라, 각 커밋의 변경(diff)을 새 부모 위에 다시 적용해서 **새 커밋을 만드는** 작업이다. 관례적으로 이렇게 만들어진 커밋을 `D'`, `E'` 로 표기한다.

원래 `D`, `E` 는 바로 지워지지 않는다. reflog에 남아 있어서 해시로 되돌아갈 수 있다.

```
$ git reflog -4 feature
42a070e feature@{0}: rebase (finish): refs/heads/feature onto 3f5c942dcd40051043c5ab2843016740f1207ea2
9eae1ab feature@{1}: commit: E
85a61ee feature@{2}: commit: D
1ec7951 feature@{3}: branch: Created from HEAD
```

어떤 브랜치도 가리키지 않는 커밋의 reflog 항목은 기본 30일(`gc.reflogExpireUnreachable`)이 지나면 만료되고, 이후 `git gc` 가 객체를 정리한다.

### fast-forward

rebase 후의 `feature` 는 `main` 의 최신 커밋 `G` 를 조상으로 갖는다. 이렇게 한쪽이 다른 쪽의 조상이면 merge할 때 합칠 게 없으므로 브랜치 포인터만 앞으로 옮긴다.

```
$ git switch main
$ git merge feature
Updating 3f5c942..42a070e
Fast-forward
$ git log --oneline -1 main
42a070e E
```

머지 커밋 없이 `main` 이 `E'` 를 가리키게 되고, 이력은 일직선이 된다.

```
main: A -> B -> C -> F -> G -> D' -> E'
```

### 세 방식 비교

| 방식 | 새로 생기는 커밋 | 원래 커밋 | 이력 모양 |
| --- | --- | --- | --- |
| merge | 부모가 2개인 머지 커밋 1개 | 그대로 남음 | 갈래가 남음 |
| squash merge | 부모가 1개인 커밋 1개 | 대상 브랜치와 연결 없음 | 일직선, 커밋 1개 |
| rebase (+ fast-forward) | 커밋마다 복사본 (`D'`, `E'`) | reflog에만 남음 | 일직선, 커밋 단위 유지 |

## rebase -i

---

> `git rebase -i` 는 rebase 대상 커밋 목록을 에디터로 열어, 커밋마다 유지, 합치기, 메시지 수정, 삭제를 지정하게 한다.

```bash
git rebase -i HEAD~4    # 최근 4개 커밋
git rebase -i develop   # develop에서 분기한 이후의 커밋 전부
git rebase -i abc1234   # abc1234 다음 커밋부터
```

에디터에는 오래된 커밋이 위에 나오고, 위에서부터 순서대로 실행된다.

```
pick a1 로그인 기능 추가
pick b2 오타 수정
pick c3 다시 롤백
pick d4 진짜 최종
```

각 줄 맨 앞의 `pick` 을 다른 명령으로 바꾼다.

| 명령 | 동작 |
| --- | --- |
| `pick` | 그대로 유지 |
| `reword` | 커밋은 유지하고 메시지만 수정 |
| `edit` | 해당 커밋에서 멈춰 내용 수정(`--amend`) 가능 |
| `squash` | 바로 위 커밋과 합치고 두 메시지를 합쳐 편집 |
| `fixup` | 바로 위 커밋과 합치고 이 커밋의 메시지는 버림 |
| `drop` | 커밋 삭제 |

줄을 지우면 그 커밋은 버려지고, 모든 줄을 지우면 rebase가 취소된다.

### fixup으로 커밋 합치기

`W1`, `W2`, `W3` 세 커밋을 하나로 합쳤다. 에디터에서 2, 3번째 줄을 `fixup` 으로 바꾼 것과 같다.

```
pick   dfccc9c W1
fixup  6eb6dc6 W2
fixup  e24d17b W3
```

```
$ git log --oneline -2
76347ef W1
42a070e E
$ git show --stat --format='%s' HEAD
W1
 W1.txt | 1 +
 W2.txt | 1 +
 W3.txt | 1 +
 3 files changed, 3 insertions(+)
```

세 커밋의 변경이 메시지 `W1` 인 새 커밋 `76347ef` 하나로 합쳐졌다. 브랜치 위에 다시 쌓든(`git rebase main`), 자기 커밋끼리 합치든(`rebase -i`), 커밋을 새로 만든다는 점은 같아서 둘 다 rebase다.

에디터가 vi라면 다음만 알면 된다.

| 키 | 동작 |
| --- | --- |
| `i` | 입력 모드 진입 (`pick` 수정) |
| `ESC` | 입력 모드 종료 |
| `:wq` | 저장 후 종료, rebase 진행 |
| `:q!` | 저장하지 않고 종료, rebase 취소 |

## merge 방식 고르기

---

> 이미 push해서 다른 사람이 받아 간 커밋은 rebase하지 않는다.

rebase는 커밋 해시를 바꾸기 때문에, push한 브랜치를 rebase하면 `git push --force` 로 원격 이력을 덮어써야 한다. 같은 브랜치를 받아 둔 사람의 로컬에는 원래 커밋이 남아 있어서, 그 상태로 pull하면 같은 변경이 해시만 다른 커밋으로 두 번 들어온다. [Pro Git의 Rebase 절(git-scm.com)](https://git-scm.com/book/ko/v2/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-Rebase-%ED%95%98%EA%B8%B0)도 로컬에서 정리할 때는 rebase를 써도 되지만 리모트에 push한 커밋은 rebase하지 말라고 정리한다.

세 방식은 남기고 싶은 정보에 따라 고른다.

| 방식 | 남는 정보 | 적합한 경우 | 주의할 점 |
| --- | --- | --- | --- |
| merge | 언제 어떤 브랜치가 합쳐졌는지, 원래 커밋 전부 | 장기 브랜치 간 합류 (release → main, develop → main) | 브랜치가 많으면 그래프가 얽혀 `git log` 를 읽기 어렵다 |
| squash merge | 기능 단위 변경 하나 | feature → develop, "WIP", "오타 수정" 같은 커밋이 섞인 PR | PR이 크면 커밋 하나가 거대해져 원인 추적이 어렵다 |
| rebase | 일직선 이력 + 커밋 단위 | push 전 자기 커밋 정리 | push 후에는 force push가 필요하다 |

세 방식을 단계별로 섞어 쓰는 조합의 예는 이렇다.

```
1) 로컬: push 전에 rebase -i 로 정리
   feature/foo:  a -> b -> c -> d   ==(rebase -i)==>   a' -> b'

2) feature -> develop: squash merge
   develop:  D1 -> D2 -> D3 -> S1 -> S2
                               |     |
                      feature/foo   feature/bar
                      (a'+b')       (x'+y')
   S1, S2는 부모가 하나인 일반 커밋. develop은 일직선.

3) develop -> main: 일반 merge
   main:     M1 ------------------------ M2 ----------- M3
                                        /              /
   develop:  D1 -> D2 -> D3 -> S1 -> S2 -> S3 -> S4 --+
   M2(v1.1), M3(v1.2)는 부모가 두 개인 머지 커밋. 릴리스 시점이 남는다.
```

## 참고 자료

---

- [시작하기 - Git 기초 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-Git-%EA%B8%B0%EC%B4%88)
- [Git 브랜치 - Rebase 하기 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-Rebase-%ED%95%98%EA%B8%B0)
- [Git의 내부 - Git 개체 (git-scm.com/book/ko/v2)](https://git-scm.com/book/ko/v2/Git%EC%9D%98-%EB%82%B4%EB%B6%80-Git-%EA%B0%9C%EC%B2%B4)
- [git-rebase (git-scm.com/docs)](https://git-scm.com/docs/git-rebase)
- [git-pull (git-scm.com/docs)](https://git-scm.com/docs/git-pull)
- [git-gc (git-scm.com/docs)](https://git-scm.com/docs/git-gc)
