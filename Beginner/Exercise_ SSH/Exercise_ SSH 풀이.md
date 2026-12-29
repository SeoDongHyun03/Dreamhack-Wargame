# Exercise: SSH

| 항목 | 내용 |
| --- | --- |
| 플랫폼 | Dreamhack |
| 문제 링크 | [Exercise: SSH](https://dreamhack.io/wargame/challenges/875) |
| 난이도 | Sprout |

## 문제

SSH 실습을 위한 문제입니다. 문제 서버에 SSH로 접속하세요!

플래그의 형식은 DH{...} 입니다.

---

**📜 문제 접속 가이드**

### SSH 접속

이번 문제에서는 다음과 같은 ID와 비밀번호를 사용합니다.

```plaintext
ID: chall
password: dhbgssh
```

확인한 Host, Port, ID를 이용하여 터미널에서 `ssh -p [Port] [ID]@[Host]` 명령어를 실행합니다.

```bash
ssh -p 1337 chall@host1.dreamhack.games
```

최초 접속 시 `Are you sure you want to continue connecting (yes/no/[fingerprint])?` 메시지가 출력되면 `yes`를 입력합니다.

## 초기 분석

ssh로 접속하면 디렉터리가 다음과 같이 구성되어있다.

```bash
chall@localhost:~$ ls -al
total 36
drwxr-x--- 1 chall chall    4096 Dec  6 11:35 .
drwxr-xr-x 1 root  root     4096 Sep  4 07:28 ..
-rw-r--r-- 1 chall chall     220 Sep  4 07:28 .bash_logout
-rw-r--r-- 1 chall chall    3771 Sep  4 07:28 .bashrc
drwx------ 2 chall chall    4096 Dec  6 11:35 .cache
-rw-r--r-- 1 chall chall     851 Sep  4 07:28 .profile
drwxr-xr-x 2 root  root     4096 Sep  4 07:28 bin
-rwxr-xr-x 1 root  beginner   21 Sep  4 07:27 flag
```

## 풀이 과정

flag를 열어서 플래그를 얻을 수 있다.

```bash
chall@localhost:~$ cat flag
DH{h3110_6e9inn3rs!}
```

따라서 정답은 **DH{h3110_6e9inn3rs!}** 이다.
