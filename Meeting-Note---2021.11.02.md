
## Cam Frontend & Backend 작업
- Styled-Components 모듈을 설치하였습니다.
- body 에 GlobalStyle 적용하였습니다.
- Cam 컴포넌트 및 하위 컴포넌트를 작성하였습니다.
    + MainScreen 컴포넌트
    + UserListTab 컴포넌트
    + ButtonBar 컴포넌트
    + ChattingTab 컴포넌트
- ButtonBar의 버튼들을 통하여 ChattingTab과 UserListTab을 열고 닫을 수 있도록 하였습니다.
    + 각 Tab이 등장하고 사라질 때 다른 MainScreen이 상황에 맞는 크기를 가지도록 수정하였습니다.
- 작성한 컴포넌트들에 대해 Styled-Component를 사용하여 css 를 적용하였습니다.
- ChattingTab에서 socket의 room에 접속하는 input을 제거하였습니다.
    + 이 부분은 추후 Cam을 생성하는 동작이 구현되면 별도로 room에 접속하는 코드 수정이 필요합니다.
- ChattingTab의 ChatLogs 부분에 css를 적용하고, 채팅이 보내지면 가장 하단으로 스크롤을 이동시키도록 하였습니다.


## peerjs를 이용해 p2p 화상 연결 기능 
- frontend에 peerjs 의존성 추가 및 p2p mesh 구조를 구현하였습니다.
- backend에 peer 의존성 추가 및 시그널 서버 기능을 구현하였습니다.
- 접속 시 p2p 연결을 통해 비디오 스트림 교환 기능을 구현하였습니다.
- [참고 링크](https://www.youtube.com/watch?v=DvlyzDZDEq4)