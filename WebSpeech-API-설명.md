# WebSpeech API

## 설명

- 웹 상에서 Voice 정보를 가지고 Speech-To-Text, Text-To-Speech의 기능을 제공하는 API
- 기본적으로 OS에 내장된 음성인식, 음성합성 기능을 활용하지만 Chrome 같은 경우는 음성인식에 자체 서버를 사용하므로 인터넷 연결이 필수적임

## SpeechRecognition(Speech-To-Text)

### 사용법

```jsx
const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
const recognition = new SpeechRecognition();
recognition.start();
```

### methods

- start()
    - recognition을 시작함
    - 이미 시작된 상태에서 또 발생할경우 오류가 발생하므로 체크 필요
- stop()
    - recognition을 중지함
    - 현재 진행중이던 recognition 결과를 모두 버림
- abort()
    - recognition을 중지함
    - 현재 진행중이던 recognition 결과를 `SpeechRecognitionResultList`로 반환함

### events

- start, end
    - recognition이 시작되면 발생
- audiostart, audioend
    - recognition 시작 후, 사용자의 media에서 소리를 받기 시작하면 발생
- soundstart, soundend
    - 사용자의 media에서 소리가 인식되기 시작하면 발생
- speechstart, speechend
    - 사용자의 media에서 들어온 소리를 음성으로 인식되기 시작하면 발생
- result
    - 소리를 분석해서 text 결과가 도출 되면 발생
    - `SpeechRecognitionResultList`를 발생시킴

### results

- `SpeechRocognitionResultList` 에 여러개의 {`SpeechRecognitionAlternative` , `isFinal`} 객체가 담긴 형태
- `SpeechRecognitionAlternative` : confidence와 transcript로 구성
    - confidence: 이 결과의 신뢰도가 어느정도인지?
    - transcript: 결과를 string type으로 저장함

![final-result](https://i.imgur.com/LAfwLiY.png)

### 작동과정

- 앞쪽에서부터 인식을 시작함
- 적당히 인식을 완료했으면(confidence가 충분히 크면), 그 부분을 저장하고 다음 부분을 인식하기 시작함
- 다음 부분도 충분한 confidence를 확보했으면, 앞의 Result와 합쳐진 결과를 생성함
- 인식이 모두 끝났으면 하나의 `isFinal = true`인 Result를 가진 List를 반환함

![result-1](https://i.imgur.com/AE7jjNF.png)

![result-2](https://i.imgur.com/PevJIqZ.png)

![final-result](https://i.imgur.com/LAfwLiY.png)

### options

- lang
    - `recognition.lang = 'en-US'` `recognition.lang = 'ko-KR'` 등으로 주요 언어 설정 가능
    - 크롬 같은 경우 브라우저 기본 설정이 자동으로 적용됨
- continuous
    - 기본값인 false의 경우 final result가 하나 도출되면 바로 종료됨
    - true인 경우 final result가 나온 뒤에도 계속해서 입력을 받긴 함
    - 근데 한 20초 정도 지나면 크롬에서 자동으로 꺼버림. 이때 수동 재시작을 해야함!
- interimResults
    - 기본값인 false의 경우 final result만 result 이벤트를 발생시킴
    - true인 경우 중간 result까지 result 이벤트를 통해 발생됨

### Issues

- `recognition.continuous = true`
    - 기본적으로 SpeechRecognition은 짧게 끊어서 작동하는 것을 목표로 했는지 이 옵션을 줄 경우 문제가 생김
    - 일단, onstart, onaudiostart, onspeechstart 등의 이벤트 들이 최초 한 번 밖에 발생하지 않음!
    - 그리고 오랜 시간 입력이 없으면 자동으로 recognition을 중단해버림
    - 그렇다고 `recognition.onend = ()⇒{ recognition.start(); }` 같은 방식을 사용하면? 요청이 무한으로 발생해 브라우저 터짐. 일종의 버그라는 듯
    - 그렇다면 어떻게 무한 인식을 하나요? ㅠㅠ ⇒ boostCam useSTT 커스텀 훅을 참고하세요

## SpeechSynthesis(Text-To-Speech)

### 사용법

```jsx
const utterance = new SpeechSynthesisUtterance(some_text);
speechSynthesis.speak(utterance);
```

### SpeechSynthesisUtterance Option

- text
- voice
- rate
- pitch

### methods

- getVoices()
    - 현재 지원되는 모든 SpeechSynthesisVoice을 반환함
    - 근데 가끔 빈 배열을 가져오는 버그가 있는듯?
- speak(utterance)

## 브라우저 지원

![can-i-use](https://i.imgur.com/ZqYI1SV.png)

## 참고

[https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)