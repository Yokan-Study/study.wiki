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