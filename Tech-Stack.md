## 기술 스택

### 기술 스택 표
| division        | stack                             |
| --------------- | --------------------------------- |
| Web             | ![Babel](https://img.shields.io/badge/babel-v7.12.3-yellow?logo=babel) ![Webpack](https://img.shields.io/badge/webpack-v5.6.0-skyblue?logo=webpack)  ![socket.io](https://img.shields.io/badge/socket.io-v3.0.3-white?logo=socket.io)                  |
| Front-end       | ![TypeScript](https://img.shields.io/badge/TypeScript-v4.1.2-blue?logo=TypeScript) ![React](https://img.shields.io/badge/React-v4.1.2-lightblue?logo=React) ![styled-components](https://img.shields.io/badge/%F0%9F%92%85%20styled--components-orange.svg?colorB=daa357&colorA=db748e)|
| Back-end        | ![NodeJS](https://img.shields.io/badge/node.js-v12.18-green?logo=node.js) ![Express](https://img.shields.io/badge/Express-v4.16.1-9cf?logo=express) ![TypeScript](https://img.shields.io/badge/TypeScript-v4.1.2-blue?logo=TypeScript) ![Nestjs](https://img.shields.io/badge/NestJS-v4.1.2-red?logo=NestJS)|
| Production      | ![NginX](https://img.shields.io/badge/NginX-v1.18.0-green?logo=NginX) ![Naver Cloud Platform](https://img.shields.io/badge/NCP-compact_server-9cf&color=brightgreen) ![Git](https://img.shields.io/badge/GitHub_Actions-purple?logo=github)              |
| Code Management | ![Git](https://img.shields.io/badge/Git-v2.27.0-red?logo=Git) ![github](https://img.shields.io/badge/GitHub-gray?logo=github)                      |
| Formatting      | ![eslint](https://img.shields.io/badge/eslint-v7.2.0-purple?logo=eslint)  ![prettier](https://img.shields.io/badge/prettier-v2.1.2-yellow?logo=prettier)       |
| DB | 

## 기술 선택 이유

## yarn vs npm

### 속도
- 속도 부분에서는 yarn이 확실히 이점을 가진다
- npm은 package들을 순차적으로 설치하고, yarn은 병렬적으로 설치함

### workspaces
- frontend, backend를 나눠서 작업을 하기 때문에 monorepo를 유지하려면 workspace로 나눠서 package트리를 구성하는 기능이 필요함
- yarn의 workspace 기능이 대표적이지만, npm에도 있긴 함

### yarn Zero install
- 의존성들을 버전관리에 추가하는 기능
- https://toss.tech/article/node-modules-and-yarn-berry
- cache를 git에 바로 올려서 모듈을 설치하지 않아도 바로 사용 가능

### 의존성
- npm은 환경에 따라 동작이 변할 수 있다. 상위 디렉토리의 node_modules을 순차적으로 검색하기 때문
- yarn은 기본적으로 의존성에 관한 consistency를 보장함

### PnP
- 기존 node_modules 폴더를 활용한 의존성 트리 관리 방법은 문제점이 많았음(ex. phantom dependency)
- 그래서 zip 파일의 형태로 모듈을 저장하는 방법을 사용함
- 따라서 cache를 제외하면 npm에 비해 훨씬 적은 용량을 차지하게 됨

=> 결론 : 버전관리 및 Zero Inst

### 버전
    - v1.0 : 2021.10.25 17:34 작성됨
    - v1.1 : 2021.10.28 14:52 작성됨