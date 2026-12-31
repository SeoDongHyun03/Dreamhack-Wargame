# ex-reg-ex

| 항목 | 내용 |
| --- | --- |
| 플랫폼 | Dreamhack |
| 문제 링크 | [ex-reg-ex](https://dreamhack.io/wargame/challenges/834) |
| 난이도 | B4 |

## 문제

문제에서 요구하는 형식의 문자열을 입력하여 플래그를 획득하세요. 플래그는 flag.txt 파일과 FLAG 변수에 있습니다.

플래그 형식은 DH{...} 입니다.

## 초기 분석

app.py 는 다음과 같다.

```python
#!/usr/bin/python3
from flask import Flask, request, render_template
import re

app = Flask(__name__)

try:
    FLAG = open("./flag.txt", "r").read()       # flag is here!
except:
    FLAG = "[**FLAG**]"

@app.route("/", methods = ["GET", "POST"])
def index():
    input_val = ""
    if request.method == "POST":
        input_val = request.form.get("input_val", "")
        m = re.match(r'dr\w{5,7}e\d+am@[a-z]{3,7}\.\w+', input_val)
        if m:
            return render_template("index.html", pre_txt=input_val, flag=FLAG)
    return render_template("index.html", pre_txt=input_val, flag='?')

app.run(host="0.0.0.0", port=8000)
```

VM에 접속하면 아래와 같은 페이지가 나온다.

<img src="1.png">

아무 문자열을 입력하면, 아래에 내용이 반영된다.

<img src="2.png">

# 풀이 과정

아래의 코드에서 정규표현식을 만족하는 입력값을 통해 플래그를 얻을 수 있다.

```python
        m = re.match(r'dr\w{5,7}e\d+am@[a-z]{3,7}\.\w+', input_val)
        if m:
            return render_template("index.html", pre_txt=input_val, flag=FLAG)
```

`dr\w{5,7}e\d+am@[a-z]{3,7}\.\w+` 를 하나식 분해하면 다음과 같다 (아래 이미지는 https://regexper.com/ 에서 확인).

- `dr` : dr로 시작
- `\w{5,7}` : 알파벳/숫자/_ 가 5 ~ 7개 존재
- `e` : 문자 e 존재
- `\d+` : 숫자 1개 이상 존재
- `am@` : 문자열 am@ 존재
- `[a-z]{3,7}` : 알파벳 소문자가 3 ~ 7개 존재
- `\.` : 마침표 준재
- `\w+` : 알파벳/숫자/_ 존재

<img src="3.png">

위의 조건들을 만족하는 문자열을 입력하면 플래그를 얻을 수 있다 (여기서는 dreamhacke1am@mail.com 사용).

<img src="4.png">

따라서 정답은 **DH{e64a267ab73ae3cea7ff1255b5f08f3e5761defbfa6b99f71cbda74b7a717db3}** 이다.
