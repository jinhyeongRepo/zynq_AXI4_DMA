# AXI4 관련 공부 사항 기록 (백지 작성 방식)

- AXI4 간단 설명
    
    - 칩 내부에서 IP들 간의 통신에 사용되는 point-to-point 방식의 프로토콜로, 범용적으로 사용 가능한 IP 설계를 위해 ARM에서 만들어졌다.
    - AXI를 사용하면 설계 비용 절감, 빠른 개발, IP 재사용, 넓은 bandwidth, 낮은 latency 구현이 가능하다.
    - Handshake 방식으로 통신이 이뤄진다.
    - Lite, Standard, Stream 방식이 있다.
    - write, read 2개의 채널로 구성되어 있다. write 채널은 3개의 transaction(AW, W, B), read 채널은 2개의 transaction(AR, R)으로 구성되어 있다.
    - HS가 1번 이뤄지는 단위를 transfer, transfer가 모여 data 전송 단위를 transaction이라 한다.
    - multiple outstanding을 지원한다.
    - HS 과정에서 ready 신호는 valid 신호를 트리거로 동작시킬 수도, 독립적으로 동작시킬 수도 있지만, valid 신호는 반드시 ready 신호와 독립적으로 움직이게 설계하여야 한다. (AXI의 규칙)
    - HS과정은 먼저 source ip에서 data 전송을 위해 data와 valid신호를 설정하면 destination ip에서 data 수신과 같이 ready를 설정한다. 이때 양쪽 ip에서는 valid와 ready 신호가 동시에 high가 될 때 정상적인 통신이 발생한 것으로 간주한다. 이를 통해 데이터 손실 없는 통신을 수행할 수 있는 기반이 된다.
    
ready 신호의 경우 valid 상태와 무관하게 destination ip에서 수신할 준비가 된 상황이라면 항상 high로 만들어 주는 것이 bandwidth측면에서 유리함

