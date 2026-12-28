---
title: Git - remote, push 내가 이해한 내용
date: 2026-12-14 22:00:00 +0900
categories: [지식 더하기, Git & Github]
tags: [Git]
published: false
---

- 로컬에서 작업한 내용을 공유하려면 결국 **원격 저장소**에 반영하고, 그 내용을 여러 사람들이 가져갈 수 있어야한다.
  - 근데 결국 이것도 중앙 서버에 저장하는거니까 CVCS 아닌가 ??
  - CVCS과 DVCS 차이는 코드 저장을 중앙에 하는지 여부가 아니라 코드 전체가 중앙에만 있나 분산되어 있나의 차이 ?
    - 중앙 서버에 저장한다고 해서 CVCS인 것은 아니다. CVCS와 DVCS의 차이는 중앙 서버의 유무가 아니라, 이력 전체가 중앙에만 있는지 각자의 로컬에도 있는지다.
    - 그래서 Git은 `commit`, `log`, `branch` 같은 작업을 서버 없이 할 수 있다.

- 원격 저장소도 로컬 저장소와 동일하게 `.git` 디렉토리 내의 파일들을 관리하는 것

## remote add
> 이력을 주고받을 원격 저장소를 로컬에 등록
> `git remote add <원격 저장소 이름> <URL>` <br>
> ex : `git remote add origin https://github.com/user/repo.git`


- 이 명령어는 원격 저장소에 작업 이력을 남기기 위해 반드시 필요한건 아님

- 다만, 이렇게해두면 원격 저장소 브랜치가 가리키는 커밋을 `origin/ref/main` 이런식으로 저장해두고 원격 브랜치 상태를 추적(?)할, 알 ?수 있다.
  - 저장되는 정확한 경로는 `refs/remotes/origin/main`(줄여서 `origin/main`)이다.
  - `origin/main`은 원격과 마지막으로 통신했을 때(fetch, push 등) 확인한 원격 `main`의 위치다. 원격의 현재 상태와는 다를 수 있다.
  - 원격 브랜치 상태?? 를 아는게 어떤점에서 필요한거지 ??
    - `origin/main`이 있으면 fetch 후에 내 브랜치가 원격보다 얼마나 앞서고 뒤처졌는지(`ahead`, `behind`)를 로컬에서 비교할 수 있다.

    | 할 수 있는 것 | 명령 |
    | --- | --- |
    | push 전에 fast-forward가 되는지 확인 (`behind`가 있으면 안 됨) | `git status -sb` |
    | 합치기 전에 다른 사람의 작업을 먼저 확인 | `git log main..origin/main` |
    | 원할 때 내 브랜치에 합치기 | `git merge origin/main` 또는 `git rebase origin/main` |

- `git push <URL>` 대신 `git push`만 하면 알아서 해당 저장소로 이력 반영됨 ??
  - `remote add`만 한 상태에서는 기본 설정(`push.default=simple`)으로 `git push`만 하면 `no upstream branch` 에러로 실패한다.
  - `git push -u origin main`으로 upstream을 한 번 지정하면 그 다음부터 `git push`만 해도 된다.
  - `push.default=current`로 설정하면 upstream 없이도 같은 이름의 원격 브랜치로 push한다.

- 원격 저장소를 로컬에 등록 ?
  - .git/config에 다음과 같이 추가된다.

```
[remote "origin"]
url = https://github.com/user/repo.git
fetch = +refs/heads/*:refs/remotes/origin/*  # fetch 때 원격 브랜치를 origin/<브랜치> 로 기록하라는 규칙(refspec)
```
=> push는 따로 안생기는건가 ?

- push 항목은 따로 생기지 않는다. push 대상은 명령 인자, upstream, `push.default` 설정으로 정해진다. `git push -u origin main`을 하면 upstream 정보가 추가된다.

```
[branch "main"]
remote = origin
merge = refs/heads/main
```


## push
> 해당 브랜치의 ref(가장 최근 커밋을 가리키는 해시가 담겨있는 파일)의 해시를 바꾸는 일

- 기본적으로 fast-forward인 경우에만 원격 저장소에서 push를 허용한다
  - fast-forward (빨리감기) : 원격 ref의 현재 커밋이 push할 커밋의 조상인 경우, 이 갱신을 fast-forward라고 지칭
    - ex :
      - refs/remote/origin/main : 커밋a <- 커밋b <- 커밋c (최신 커밋)
      - 커밋d push : origin/ref/main : 커밋a <- 커밋b <- 커밋c <- 커밋d (최신 커밋)
    - 이렇게되려면, 무조건 커밋c에서 파생된 브랜치여야 하는건가 ??
      - 꼭 커밋c에서 파생된 브랜치일 필요는 없다. push할 커밋에서 부모를 따라 거슬러 올라갔을 때 원격 브랜치의 현재 커밋(커밋c)이 나오면 된다.
      - 커밋b에서 파생된 브랜치라도 커밋c를 merge하면 조건을 만족한다.

두 명이 커밋b까지 같은 상태에서, A가 커밋c를 먼저 push하고 B가 커밋d를 만든 경우의 커밋 모양

- fast-forward가 아닐 때 : 커밋d의 조상에 커밋c가 없어서 push가 거부된다.

```
a <- b <- c        (origin/main)
      \
       <- d        (B의 main)
```

- fast-forward일 때 (1) merge : 커밋d는 그대로 있고, 부모가 둘인 커밋M이 추가된다.

```
a <- b <- c <- M
      \       /
       <- d <-
```

- fast-forward일 때 (2) rebase : 커밋d의 변경 내용을 커밋c 위에 다시 적용한 새 커밋d'가 생긴다. 변경 내용은 같지만 부모가 달라져 해시도 다르다.

```
a <- b <- c <- d'
```


### force push

## merge

## pull

## rebase
