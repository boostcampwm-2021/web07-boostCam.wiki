# 주간 스프린트 계획 회의 - 2021.11.01

## 진행내용
- 한 주에 하나씩 마일스톤을 이용해서 스프린트 계획을 수립하기로 함
- webRTC를 이용해 화상, 음성 채팅을 구현 하는 것을 이번 주의 마일스톤으로 정함
- 만약 시간이 남으면 소켓을 이용해 텍스트 채팅도 구현
- 일단은 디자인 부분은 정해지지 않아서 기능만 우선적으로 만들기!
- 백로그를 토대로 github issue, milestone을 설정함
- issue를 토대로 project kanban을 생성함
- 로컬 브랜치 네이밍 컨벤션: feature/some-feature
- 데모 시나리오 작성
- 구현할 컴포넌트들 네이밍 통일
- 변경된 네이밍을 백로그, issue에 반영
- webRTC 기능이 모두 생소한 만큼, 각자 공부를 해온 다음에 도입부는 페어 프로그래밍을 하는 것으로 결정함

## 데모 시나리오

프로젝트 중 'Cam' 파트에서 요구되는 화상채팅, 음성채팅 및 기타 편의 기능을 구현한다.

### 입장
- 해당 페이지에 접속하면 입장할 방의 번호를 입력하는 Input 이 등장한다.
- Input 에 원하는 번호를 적고 입장할 수 있다.
- 방을 생성할 시 방에 접속할 수 있는 랜덤 생성된 URL 을 제공한다(원활한 테스트를 위해 임시로 방 번호를 입력하는 방법으로 구현)

### 음성채팅
- 접속한 다른 사용자의 음성을 들을 수 있다.
- MicToggleButton을 클릭하여 자신의 목소리를 음소거 할 수 있다. 
- 현재 말하고 있는 사람은 UserScreen 테두리가 하이라이팅 된다.

### 화상채팅
- 접속한 다른 사용자의 화면을 오른쪽 UserListTab에서 확인할 수 있다.
- MainScreen에는 본인을 제외한 가장 최근에 말한 사람의 화면이 보인다. 혹은 UserListTab에서 UserScreen을 더블클릭해서 다른 사람을 고정시킬 수 있다.

### Button Bar
- MicToggleButton으로 자신의 마이크를 토글할 수 있다.
- VicdeoToggleButton으로 자신의 화상화면을 토글할 수 있다.
- NicknameChangeButton으로 자신의 닉네임을 변경할 수 있다.
- BackgroundSettingButton으로 자신의 가상배경화면을 변경할 수 있다.
- ScreenShareButton으로 자신의 컴퓨터 화면을 공유할 수 있다.
- UserListToggleButton으로 UserListTab의 출력 여부를 토글할 수 있다.
- ChattingToggleButton으로 ChattingTab의 출력 여부를 토글할 수 있다.
- ExitButton으로 방에서 나갈 수 있다.
- UserListToggleButton으로 UserListTab을 토글할 수 있다.
- ChattingToggleButton으로 ChattingTab을 토글할 수 있다.

### 화면 분할
- 기본적으로 가장 최근에 말한 사람 1명의 모습을 MainScreen에 출력한다.
- ScreenSplitButton을 통해 2x2, 3x3 의 형태로 여러 사람들의 모습을 MainScreen에 출력할 수 있다.

### 화면 공유
- ButtonBar의 ScreenShareButton을 눌러 자신의 화면을 공유할지를 선택할 수 있다.
- 다른 사람들은 MainScreen에서 공유된 화면을 같이 볼 수 있다.
- 화면 공유는 최대 한 명만 할 수 있도록 구현한다(줌 방식).

### STT
- 사용자가 음성채팅으로 말하는 내용이 텍스트화되어 ChattingTab에도 출력된다.
- 일반 채팅과 STT로 생성된 텍스트는 시각적으로 구분된다.

### 퇴장
- 사용자가 ExitButton을 누르거나 웹 페이지를 종료하면 채팅에서 퇴장할 수 있다.
- 다른 사용자가 퇴장하면 이는 모든 사용자들의 방에 반영된다.


## 용어정리
![](https://i.imgur.com/fqgYseu.png)
