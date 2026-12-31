# blue-whale

| 항목 | 내용 |
| --- | --- |
| 플랫폼 | Dreamhack |
| 문제 링크 | [blue-whale](https://dreamhack.io/wargame/challenges/853) |
| 난이도 | B1 |

## 문제

보코가 여러분에게 도움을 요청합니다. "분명 플래그 파일이 있었는데요... 없어졌어요."

Docker hub의 dreamhackofficial/blue-whale 레포지토리 (TAG:1) 에서 도커 이미지를 다운받을 수 있습니다. 도커 이미지를 분석하여 플래그를 획득하세요.
주어진 Dockerfile은 이미지를 빌드할 때 사용한 파일로, 풀이자가 사용할 수 없습니다.

플래그 형식은 DH{...} 입니다.

---

Hint: https://github.com/wagoodman/dive

## 초기 분석

문제 파일을 압축 해제하면 다음과 같이 Dockerfile이 나온다 (다만 풀이에서는 사용하지 않는 듯).

```bash
$ ls -l
합계 8
-rw-rw-r-- 1 seodonghyun seodonghyun  501 12월  6 22:59 Dockerfile
drwxrwxr-x 2 seodonghyun seodonghyun 4096 12월  6 22:59 deploy
```

## 풀이 과정

https://hub.docker.com/r/dreamhackofficial/blue-whale/tags 에서 docker pull 명령을 통해 이미지를 다운로드 한다.

```bash
$ sudo docker pull dreamhackofficial/blue-whale:1
1: Pulling from dreamhackofficial/blue-whale
a3ed95caeb02: Pull complete 
cfff9de3e1e7: Pull complete 
27795aba362d: Pull complete 
fb90d72728f2: Pull complete 
e0c144699be7: Pull complete 
6e3729cf69e0: Pull complete 
382b42bad09d: Pull complete 
957e6ff40500: Pull complete 
72d2dc9f485f: Pull complete 
Digest: sha256:6bcfd56d243ab37ede113aa8a6243eb3f274ae8971ff1eefc67796329c252fee
Status: Downloaded newer image for dreamhackofficial/blue-whale:1
docker.io/dreamhackofficial/blue-whale:1
$ sudo docker images -a
                                                                                                                                                                              i Info →   U  In Use
IMAGE                            ID             DISK USAGE   CONTENT SIZE   EXTRA
dreamhackofficial/blue-whale:1   6bcfd56d243a        237MB         71.7MB        
hello-world:latest               1e4c05b897a7       25.9kB         9.49kB    U   
<untagged>                       f3bf9fd1cbcc        259MB         86.3MB    U   
```

저 이미지를 확인하면 아무 파일이 없다.

```bash
$ sudo docker run -it --name chall 6bcfd56d243a
chall@23c9961e9e32:/home$ ls
chall
chall@23c9961e9e32:/home$ ls chall
cha
ll@23c9961e9e32:/home$ 
```

Image layer를 보면, `RUN rm *` 을 통해 파일을 전부 삭제하는 것을 알 수 있다.

<img src="1.png">

그래서 힌트로 제공한 dive라는 도구를 사용한다(Docker 이미지 분석 도구).

```bash
$ sudo dive 6bcfd56d243a
Image Source: docker://6bcfd56d243a
Extracting image from docker-engine... (this can take a while for large images)
Analyzing image...
Building cache...
```

<img src="2.png">

RUN touch `python3 -c "print(open('./flag', 'r').read())"`까지 화살표로 내려오고, Tab으로 Current Layer Contents로 이동한다. 그리고 디렉터리가 펼쳐져있어서 불편하면 space로 접고, flag를 찾는다.

<img src="3.png">

따라서 정답은 **DH{b06cb27a502a831822f927562258c6f69b5996a9916206cdb8755cc90ebf3b9f}** 이다.
