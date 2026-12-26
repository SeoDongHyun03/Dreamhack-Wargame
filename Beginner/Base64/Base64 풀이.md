# Base64

| 항목 | 내용 |
| --- | --- |
| 플랫폼 | Dreamhack |
| 문제 링크 | [Base64](https://dreamhack.io/wargame/challenges/3137) |
| 난이도 | Sprout |

## 문제

주어진 flag.txt 파일에는 Base64로 인코딩된 문자열이 담겨 있습니다. 해당 문자열을 디코딩하여 플래그를 찾아보세요.

## 초기 분석

flag.txt 에 다음과 같은 문자열이 있다.

```plaintext
REh7NDRkZjQzYjhkOWY1NDdkNjIxMTA5MzM5OTRhNmJjMjZ9
```

즉, 문제 설명에 따라 위의 문자열을 Base64로 디코딩하면 된다.

## 풀이 과정

Base64로 디코딩하면 아래와 같이 플래그가 나온다.

```plaintext
DH{44df43b8d9f547d62110933994a6bc26}
```

따라서 정답은 **DH{44df43b8d9f547d62110933994a6bc26}** 이다.
