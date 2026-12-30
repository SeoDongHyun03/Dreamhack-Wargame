# Exercise: Docker

| 항목 | 내용 |
| --- | --- |
| 플랫폼 | Dreamhack |
| 문제 링크 | [Exercise: Docker](https://dreamhack.io/wargame/challenges/876) |
| 난이도 | B3 |

## 문제

Docker 실습을 위한 문제입니다. 주어진 Dockerfile을 빌드하여 이미지를 생성하고 컨테이너를 실행해 보세요!

플래그의 형식은 DH{...} 입니다.

## 초기 분석

문제 파일을 압축 해제하면 다음과 같이 Dockerfile 이 나온다.

```bash
$ ls -l
합계 8
-rw-rw-r-- 1 seodonghyun seodonghyun  501 12월  6 22:59 Dockerfile
drwxrwxr-x 2 seodonghyun seodonghyun 4096 12월  6 22:59 deploy
```

## 풀이 과정

`docker build`를 통해 이미지를 빌드한다.

```bash
$ sudo docker build .
[+] Building 99.6s (17/17) FINISHED                                                                                                                                                 docker:default
 => [internal] load build definition from Dockerfile                                                                                                                                          0.1s
 => => transferring dockerfile: 540B                                                                                                                                                          0.1s
 => [internal] load metadata for docker.io/library/ubuntu:22.04                                                                                                                               2.5s
 => [internal] load .dockerignore                                                                                                                                                             0.0s
 => => transferring context: 2B                                                                                                                                                               0.0s
 => [ 1/12] FROM docker.io/library/ubuntu:22.04@sha256:b000e69a50ff940390233025e7a337fb8469b509e2334fa4d018ac30f3e18cdb                                                                       9.9s
 => => resolve docker.io/library/ubuntu:22.04@sha256:b000e69a50ff940390233025e7a337fb8469b509e2334fa4d018ac30f3e18cdb                                                                         0.1s
 => => sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028 30.07MB / 30.07MB                                                                                              1.8s
 => => extracting sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028                                                                                                     7.8s
 => [internal] load build context                                                                                                                                                             0.1s
 => => transferring context: 16.09kB                                                                                                                                                          0.0s
 => [ 2/12] RUN apt-get update                                                                                                                                                               29.7s
 => [ 3/12] RUN apt-get install -y socat                                                                                                                                                     20.9s 
 => [ 4/12] RUN adduser chall                                                                                                                                                                 2.3s 
 => [ 5/12] ADD ./deploy/flag /home/chall/flag                                                                                                                                                0.3s 
 => [ 6/12] ADD ./deploy/chall /home/chall/chall                                                                                                                                              0.2s 
 => [ 7/12] RUN chown -R root:chall /home/chall                                                                                                                                               2.5s 
 => [ 8/12] RUN chown root:chall /home/chall/flag                                                                                                                                             2.2s 
 => [ 9/12] RUN chown root:chall /home/chall/chall                                                                                                                                            2.2s 
 => [10/12] RUN chmod 755 /home/chall/chall                                                                                                                                                   1.4s 
 => [11/12] RUN chmod 440 /home/chall/flag                                                                                                                                                    1.3s
 => [12/12] WORKDIR /home/chall                                                                                                                                                               0.2s
 => exporting to image                                                                                                                                                                       23.0s
 => => exporting layers                                                                                                                                                                      18.9s
 => => exporting manifest sha256:40db50557b47758c04c6647e31bfae0350896df1855647eac22734a047c7b3a0                                                                                             0.0s
 => => exporting config sha256:26ac35a629d6b9549e34f09f82e81f8181fb5541a1dad2d2e74d147dae36143c                                                                                               0.0s
 => => exporting attestation manifest sha256:7740b79c0d1cbe6635d46cc22b55693d14d476116abc647810af3c00d8c9df5f                                                                                 0.1s
 => => exporting manifest list sha256:f3bf9fd1cbcc6b5d97e140d461c71007c91e2adbd0f8946bf2df8f368230a9dc                                                                                        0.0s
 => => naming to moby-dangling@sha256:f3bf9fd1cbcc6b5d97e140d461c71007c91e2adbd0f8946bf2df8f368230a9dc                                                                                        0.0s
 => => unpacking to moby-dangling@sha256:f3bf9fd1cbcc6b5d97e140d461c71007c91e2adbd0f8946bf2df8f368230a9dc                                                                                     3.7s

 3 warnings found (use docker --debug to expand):
 - LegacyKeyValueFormat: "ENV key=value" should be used instead of legacy "ENV key value" format (line 3)
 - LegacyKeyValueFormat: "ENV key=value" should be used instead of legacy "ENV key value" format (line 4)
 - JSONArgsRecommended: JSON arguments recommended for CMD to prevent unintended behavior related to OS signals (line 24)
```

`docker images`로 생성한 이미지를 확인한다.

```bash
$ sudo docker images -a
                                                                                                                                                                              i Info →   U  In Use
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-world:latest   1e4c05b897a7       25.9kB         9.49kB    U   
<untagged>           f3bf9fd1cbcc        259MB         86.3MB        
```

빌드한 이미지로부터 컨테이너를 생성하고 `/bin/bash`를 실행한다.

```bash
$ sudo docker run -it f3bf9fd1cbcc /bin/bash
chall@71b738be8474:~$ 
```

flag를 열어서 플래그를 확인한다.

```bash
chall@71b738be8474:~$ ls
chall  flag
chall@71b738be8474:~$ cat flag
DH{docker_exercise}chall@71b738be8474:~$ 
```

따라서 정답은 **DH{docker_exercise}** 이다.
