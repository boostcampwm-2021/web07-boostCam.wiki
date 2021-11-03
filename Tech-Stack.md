## 기술 스택

## 기술 스택표
| division        | stack                             |
| --------------- | --------------------------------- |
| Web             | ![Babel](https://img.shields.io/badge/babel-yellow?logo=babel&colorA=gray) ![Webpack](https://img.shields.io/badge/webpack-skyblue?logo=webpack&colorA=gray)  ![socket.io](https://img.shields.io/badge/socket.io-lightgray?logo=socket.io&colorA=gray)   ![peerjs](https://img.shields.io/badge/peer.js-orange)               |
| Front-end       | ![TypeScript](https://img.shields.io/badge/TypeScript-blue?logo=TypeScript&colorA=gray) ![React](https://img.shields.io/badge/React-lightblue?logo=React&colorA=gray) ![Recoil](https://img.shields.io/badge/Recoil-lightgray) ![styled-components](https://img.shields.io/badge/%F0%9F%92%85%20styled--components-orange.svg?colorB=daa357)|
| Back-end        | ![NodeJS](https://img.shields.io/badge/node.js-green?logo=node.js&colorA=gray) ![Express](https://img.shields.io/badge/Express-9cf?logo=express&colorA=gray) ![TypeScript](https://img.shields.io/badge/TypeScript-blue?logo=TypeScript&colorA=gray) ![Nestjs](https://img.shields.io/badge/NestJS-red?logo=NestJS&colorA=gray)|
| Production      | ![NGINX](https://img.shields.io/badge/NGINX-green?logo=NginX&colorA=gray) ![Naver Cloud Platform](https://img.shields.io/badge/NCP-compact_server-9cf&color=brightgreen) ![Git](https://img.shields.io/badge/GitHub_Actions-purple?logo=github&colorA=gray)              |
| Code Management | ![Git](https://img.shields.io/badge/Git-red?logo=Git&colorA=gray) ![github](https://img.shields.io/badge/GitHub-lightgray?logo=github&colorA=gray)                      |
| Formatting      | ![eslint](https://img.shields.io/badge/eslint-purple?logo=eslint&colorA=gray)  ![prettier](https://img.shields.io/badge/prettier-yellow?logo=prettier&colorA=gray)       |
| DB | ![redis](https://img.shields.io/badge/redis-red?logo=redis&colorA=gray) ![mysql](https://img.shields.io/badge/mysql-blue?logo=mySQL&colorA=gray) |

## 선정 이유
    - NestJS
        - Typescript를 매우 잘 지원
        - 고도로 테스트 가능하고 확장 가능하며 느슨하게 결합되고 유지관리가 쉬운 애플리케이션을 만들 수 있는 즉시 사용가능한 애플리케이션 아키텍처를 제공
        - 비동기 지원
        - vanilla express는 구조화된 아키텍처를 제공하지 않기 때문에, 잘 짜인 아키텍처를 경험하는 것도 좋은 학습 기회라고 판단함
    - TypeScript 
        - 엄격한 타입 체크로 오류 발생을 최소화하고, 협업 시에 일어날 수 있는 타인의 코드 분석을 용이하게 하기 위해
    - redis
        - 세션과 같은 단순하게 관리할 수 있는 데이터의 경우 redis 를 사용하는 것이 더 편할 것이라고 판단
        - 소켓 통신을 할 때, PubSub를 이용하여 확장성을 고려한 설계를 할 수 있음
    - socket.io
        - 프로젝트에서 구상하고 있는 종합 메신저의 기본적인 채팅 및 실시간 통신 기능을 위해 사용
    - recoil
        - socket 같은 global state를 관리하는데 용이한 기능을 가지고 있어서 사용
    - peerjs
        - webRTC 연결을 직접 구현하는데에 어려움을 느껴서 p2p 연결기능을 추상화해서 제공해주는 라이브러리 사용

### 버전
    - v1.0 : 2021.10.25 17:34 작성됨
    - v1.1 : 2021.10.28 14:52 작성됨
    - v1.2 : 2021.10.28 16:51 작성됨
    - v1.3 : 2021.10.29 10:24 작성됨
    - v1.4 : 2021.11.03 15:28 작성됨