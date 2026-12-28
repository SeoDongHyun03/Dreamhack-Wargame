# Exercise: Welcome-Beginners

| 항목 | 내용 |
| --- | --- |
| 플랫폼 | Dreamhack |
| 문제 링크 | [Exercise: Welcome-Beginners](https://dreamhack.io/wargame/challenges/812) |
| 난이도 | Sprout |

## 문제

Wargame 실습을 위한 문제입니다. "Dreamhack"을 입력하여 플래그를 획득하세요!

플래그의 형식은 DH{...} 입니다.

## 초기 분석

chall.c 는 다음과 같다.

```c
// Name: chall.c
// Compile Option: gcc chall.c -o chall -fno-stack-protector

#include <stdio.h>
#include <stdlib.h>
#include <fcntl.h>
#include <unistd.h>
#include <string.h>

#define FLAG_SIZE 0x45

void init() {
	setvbuf(stdin, 0, 2, 0);
	setvbuf(stdout, 0, 2, 0);
}

int main(void) {
    int fd;
    char *flag;

    init();

    // read flag
    flag = (char *)malloc(FLAG_SIZE);
    fd = open("./flag", O_RDONLY);
    read(fd, flag, FLAG_SIZE);

    char cmp_str[10] = "Dreamhack";
    char inp_str[10];   
    printf("Enter \"Dreamhack\" : ");
    scanf("%9s", inp_str);

    if(strcmp(cmp_str, inp_str) == 0){
        puts("Welcome Beginners!");
        // print flag
        puts(flag);
    }
    
    return 0;
}
```

VM에 접속하면 아래와 같은 메시지가 나온다.

```bash
$ nc host3.dreamhack.games 22642
Enter "Dreamhack" : 
```

## 풀이 과정

`Dreamhack` 을 입력하면 플래그를 얻을 수 있다.

```bash
$ nc host3.dreamhack.games 22642
Enter "Dreamhack" : Dreamhack
Welcome Beginners!
DH{1cec9fdf0e22a426a032cbdf424c839120b46b7ddf1b9dd66f74e196883ed535}
```

따라서 정답은 **DH{1cec9fdf0e22a426a032cbdf424c839120b46b7ddf1b9dd66f74e196883ed535}** 이다.
