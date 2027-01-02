# dreamhack-tools-cyberchef

| 항목 | 내용 |
| --- | --- |
| 플랫폼 | Dreamhack |
| 문제 링크 | [dreamhack-tools-cyberchef](https://dreamhack.io/wargame/challenges/270) |
| 난이도 | B4 |

## 문제

드림이가 만든 https://tools.dreamhack.games/cyberchef를 아무도 몰라줘서 드림이가 매우 슬퍼해요. 우리 함께 사용해볼까요?

## 초기 분석

`index.html`는 다음과 같다.

```html
<h1>EUg5MJAyYJ9fYJ5iMKqio29iVK1VL2WlnTM0o3AyL2Elq3q3qlRu</h1>
<h2>Rail Fence → Base64 → ROT13</h2>
<h3>Have Fun</h3>
```

`index.html`을 열면 아래와 같은 페이지가 나온다.

<img src="1.png">

## 풀이 과정

아래의 문자열이 `Rail Fence → Base64 → ROT13` 순서로 적용되었다는 뜻이므로, 반대로 적용하면 된다.

```plaintext
EUg5MJAyYJ9fYJ5iMKqio29iVK1VL2WlnTM0o3AyL2Elq3q3qlRu
```

즉, `ROT13 → Base64 Decode → Rail Fence`를 적용하면 플래그를 얻을 수 있다.

<img src="2.png">

따라서 정답은 **DH{cyberchef-tools-encoderwwowowowo!!!}** 이다.
