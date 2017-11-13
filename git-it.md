## Get Git
### [Tip] 터미널 사용하기
git-it의 모든 예제는 Unix 환경 터미널이다.
Linux, Mac 사용자는 터미널 열고 바로 사용 가능하지만, Windows 사용자는 명령어가 다르다.
따라서, Windows에 맞는 명령어를 알려주기 보다 Windows 해당 명령어들을 사용할 수 있는 방벙을 알려준다.

`git`을 설치하면 `git bash`, `git gui`라는 응용 프로그램이 같이 설치된다.
이 프로그램을 이용하면 아래의 명령어를 사용할 수 있다.

Windows 환경에서 프로그램 검색에 `git`을 치면 나오고 작업하려는 폴더에서 오른쪽 마우스 클릭하면 리스트에 나온다.
Windows 환경에선 앞으로 `cmd`말고 `git bash` 사용한다.

## Commit To It

### 새 파일 만들기
```bash
$ vi readme.txt
```

1. `i` 입력
    1. -- INSERT --
    1. `hello-world` 타이핑
1. `esc` 입력
    1. `:` 입력
    1. `wq` 입력
    1. 최종적으로 아래와 같이 타이핑 후 `enter`
    ```
    :wq 
    ```

**Tips**
- `i`: insert, 입력모드 진입
- `wq`: write and quit


## Remote Control

### 로컬(local)을 리모트(remote)에 연결하기
![image](https://user-images.githubusercontent.com/9030565/32728100-6a02c52c-c8c2-11e7-82d2-2b722fa166fd.png)
: 빨간색 테두리로 버튼 클리하면 자동으로 url 복사

```bash
$ git remote add origin https://github.com/SangHakLee/hello-world.git
```

## Forks and Clones

### 로컬(local)에서 포크(fork) 클론(clone)하기

> 이제 다른 Git 저장소 안에 있지 않으므로 당신의 포크를 클론하세요:

**원본 저장소가 아닌 `fork` 해온 자신의 저장소를 `clone`!!**

**Bad**
```bash
$ git clone https://github.com/jlord/patchwork.git
```

**Good**
```bash
$ git clone https://github.com/SangHakLee/patchwork.git
```

## Branched Aren't Just For Birds

### 브랜치(branch) 생성하기

브랜치 이름은 `add-SangHakLee`로 한다.
```bash
$ git branch add-SangHakLee
```

**Tips**
> 이전에 브랜치 생성은 `git checkout -b new-branch`로 했었다.
> 이 경우는 -b 뒤에 나온 브랜치를 생성하고 해당 브랜치로 이동하는 명령이다.
> 즉  `git branch new-branch && git chechout new-branch`와 같다

**브랜치 삭제 명령**
```bash
$ git branch -d <branch-name>
```

### 새 파일 생성하기

**Create file:**
```bash
$ vi add-SangHakLee.txt
```

**Create folder `contributors`:**
```bash
$ mkdir contributors
```

**Move `add-SangHakLee.txt` to `contributors/add-SangHakLee.txt`:**
```bash
$ mv add-SangHakLee.txt contributors/add-SangHakLee.txt
```

## It's A Small World

### 안녕, Repo Robot!
![image](https://user-images.githubusercontent.com/9030565/32730186-9a8d390a-c8c9-11e7-90ce-b45fbaeb7c53.png)

## Pull Never Out Of Date

### Reporobot 이 무엇을 했을까요?
```bash
$ git pull origin add-SangHakLee
```

**Output:**
```bash
From https://github.com/SangHakLee/patchwork
 * branch            add-SangHakLee -> FETCH_HEAD
   3c2ae05..e2e4574  add-SangHakLee -> origin/add-SangHakLee
Updating 3c2ae05..e2e4574
Fast-forward
 contributors/add-SangHakLee.txt | 12 +++++++++++-
 1 file changed, 11 insertions(+), 1 deletion(-)
```

## Requesting Yoi Pull Please

### 풀 리퀘스트(pull request) 생성

**PR:**

![image](https://user-images.githubusercontent.com/9030565/32730650-215e94e6-c8cb-11e7-9658-6bbd5f863fc5.png)

**Checking Commits:**

![image](https://user-images.githubusercontent.com/9030565/32730772-71c28456-c8cb-11e7-9b7a-327f1c0a17c1.png)

**Accepted:**

![image](https://user-images.githubusercontent.com/9030565/32730809-8f5eb19c-c8cb-11e7-9270-21a475b0186a.png)

## Merge Tada

### 로컬(local)에서 머지(merge) 하기

#### git merge <브랜치이름>
```bash
$ git merge add-SangHakLee
```

**Output:**
```bash
Updating ee6bf0c..e2e4574
Fast-forward
 contributors/add-SangHakLee.txt | 11 +++++++++++
 1 file changed, 11 insertions(+)
 create mode 100644 contributors/add-SangHakLee.txt
```

#### git branch -d <브랜치이름>
```bash
$ git branch -d add-SangHakLee
```

**Output:**
```bash
Deleted branch add-SangHakLee (was e2e4574).
```

#### git push <리모트이름> --delete <브랜치이름>
```bash
$ git push origin  --delete add-SangHakLee
```

**Output:**
```bash
To https://github.com/SangHakLee/patchwork.git
 - [deleted]         add-SangHakLee
```

### 업스트림(upstream)으로부터 풀(pull)해오기

#### git pull upstream gh-pages
```bash
$ git pull upstream gh-pages
```

**Output:**
```bash
remote: Counting objects: 24, done.
remote: Compressing objects: 100% (19/19), done.
remote: Total 24 (delta 11), reused 6 (delta 2), pack-reused 0
Unpacking objects: 100% (24/24), done.
From https://github.com/jlord/patchwork
 * branch            gh-pages   -> FETCH_HEAD
 * [new branch]      gh-pages   -> upstream/gh-pages
Updating e2e4574..8d6cf8c
Fast-forward
 contributors/add-SangHakLee.txt | 11 -----------
 index.html                      | 26 +++++++++++++-------------
 2 files changed, 13 insertions(+), 24 deletions(-)
 delete mode 100644 contributors/add-SangHakLee.txt
```

**[Done!](http://jlord.us/patchwork/)**
