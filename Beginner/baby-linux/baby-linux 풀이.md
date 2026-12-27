# baby-linux

| 항목 | 내용 |
| --- | --- |
| 플랫폼 | Dreamhack |
| 문제 링크 | [baby-linux](https://dreamhack.io/wargame/challenges/837) |
| 난이도 | B3 |

## 문제

리눅스 명령어를 실행하는 웹 서비스가 작동하고 있습니다.
해당 웹 서비스의 코드가 첨부파일로 주어집니다.

flag.txt 파일을 찾아 출력하여 플래그를 획득하세요!

플래그 형식은 DH{...} 입니다.

## 초기 분석

app.py 는 다음과 같다.

```python
#!/usr/bin/env python3
import subprocess
from flask import Flask, request, render_template

APP = Flask(__name__)

@APP.route('/', methods=['GET', 'POST'])
def index():
    if request.method == 'POST':
        user_input = request.form.get('user_input')
        cmd = f'echo $({user_input})'
        if 'flag' in cmd:
            return render_template('index.html', result='No!')

        try:
            output = subprocess.check_output(['/bin/sh', '-c', cmd], timeout=5)
            return render_template('index.html', result=output.decode('utf-8'))
        except subprocess.TimeoutExpired:
            return render_template('index.html', result='Timeout')
        except subprocess.CalledProcessError:
            return render_template('index.html', result='Error')

    return render_template('index.html')

if __name__ == '__main__':
    APP.run(host='0.0.0.0', port=8000)
```

VM에 접속하면 아래와 같은 페이지가 나온다.

<img src="1.png">

리눅스 명령을 입력하면, Result 에 결과가 나온다.

<img src="2.png">

그리고 입력값에 "flag" 가 포함되어있으면 Result 에 No! 가 나온다.

<img src="3.png">

## 풀이 과정

현재 디렉터리에 있는 hint.txt 를 열면 flag의 위치를 알 수 있다.

<img src="4.png">

`./dream/hack/hello` 에 flag.txt 가 있는 것을 알 수 있다.

<img src="5.png">

코드에서 "flag"를 예외처리하고 있기 때문애 와일드카드를 이용해 우회하였다.

```bash
cat dream/hack/hello/f*
```

<img src="6.png">

따라서 정답은 **DH{671ce26c70829e716fae26c7c71a33823feb479f2562891f64605bf68f60ae54}** 이다.
