# webRTC 스터디 2021.11.09

<img src="https://i.imgur.com/mn5X4BP.jpg" width="400" height="300">

## 예제
https://codelabs.developers.google.com/codelabs/webrtc-web/#


## MediaStream
video track, audio track 을 0개 이상 가질 수 있다. p2p 연결 실시간 데이터 교환에 핵심적인 구조.
`navigator.mediaDevices.getUserMedia(contraints)`
위 코드를 통해 local device로부터 mediastream을 얻을 수 있음

## iceCandidate
클라이언트들은 본인들의 iceCandidate를 통해 "본인이 누구인지"를 알아야한다.

- Relayed Address : TURN 서버가 패킷 릴레이를 위해 할당하는 주소
    - TURN Relay Connection : Relay Candidate를 이용한 미디어 송수신
- Server Reflexive Address : NAT 가 매핑한 클라이언트의 공인망(Public IP, Port)
    - Server Reflexive Connection : Server Reflexive - Candidate를 이용한 미디어 송수신
- Local Address : 클라이언트의 사설주소(Private IP, Port)
    - Direct Connection : Host 같의 직접적인 미디어 송수신

- 참고사이트
    - https://medium.com/@hyun.sang/webrtc-webrtc%EB%9E%80-43df68cbe511
    - https://andonekwon.tistory.com/59

1. localStream 설정
2. localPeerConnection 에 localStream 추가
3. localPeerConnection 이 createOffer 로 자신의 description을 생성. description 에는 sdp 가 담겨있음
4. local 의 description으로 다음 과정이 진행된다.
    1. localPeerConnection 은 setLocalDescription 으로 local 의 description 을 설정
        - 이 때 localPeerConnection 의 icecandidate 이벤트가 발생
        - icecandidate를 remote로 전송해야 한다.
    2. remotePeerConnection 은 setRemoteDescription 으로 local 의 description 을 설정
        - 이때 임의의 방식으로 local의 sdp를 remote로 전송해야 한다. (socket 통신 등)
    4. remotePeerConnection 이 createAnswer 수행
5. remotePeerConnection 이 createAnswer 로 생성한 remote 의 description 으로 다음 과정이 진행된다.
    1. remotePeerConnection 은 setLocalDescription 으로 remote 의 description 을 설정
         - 이 때 remotePeerConnection 의 icecandidate 이벤트가 발생
         - icecandidate를 local로 전송해야 한다.
    3. localPeerConnection 은 setRemoteDescription 으로 remote 의 description 을 설정
        - 임의의 방식으로 remote의 sdp를 local로 전송해야 한다.

6. sdp와 icecandidate가 연결되면 이후 stream을 주고 받는다.


