# 데일리 스크럼 - 2021.11.30

### J011_권재호
비가 와서 날씨도 어둡고 몸도 무겁고 이래저래 컨디션이 별로인 것 같습니다. 어서 낮잠자고 하루를 시작하고 싶네요. (7/10) 오늘은 정말 cam관련 기능을 꼭 마무리하고 리팩토링에 돌입해야겠습니다.

### J037_김신혁
server가 없을 경우의 화면 렌더링을 구현했습니다. 저도 이력서때문에 신경이 좀 쓰이네요. (7/10)

### J092_박준석 
피곤하지만 몸의 피곤함보다도 이력서에 신경을 쓰느라 스트레스가 많이 느껴집니다. (7/10)

### J103_성기혁
Thread 소켓 연결을 구성했습니다. 이력서 쓰는 게 너무 어렵네요. (7/10)

### 어제 한 일
- 이력서 쓰기
- cam video 크기 고정
- cam 기본 닉네임 기능 구현
- Channel 삭제 기능 구현
- 현재 참여중인 Channel이 없다면 표시하는 컴포넌트 추가
- 참여했던 Channel이 삭제되었을 때의 에러 컴포넌트 추가
- server가 없을 경우 화면 렌더링
- 말썽부리던 socket session 문제를 해결

### 오늘 할 일
- cam 삭제 로직 변경
- styled-component 중에서 중복되는 부분 정리
- Store 분리하기
- fetch 하는 부분들을 `fetchData` 메서드로 분리하기
- Backend Controller, Service 에서 누락된 예외처리
- MessageSection
    - MessageSection 헤더의 채널명을 눌렀을 때 채널 정보 모달 출력
    - MessageSection 헤더의 유저 버튼을 눌렀을 때 참여중인 유저 리스트 출력
    - MessageSection의 채팅 자동스크롤 구현
    - MessageSection의 MessageItem에 Comment가 존재할 시, 이를 시각적으로 출력