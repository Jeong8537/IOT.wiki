#### WI-FI
> MAC service set, Mac Data Frame , CSMA/CA 동작 방식
##### WI-FI Service Set
1) BSS(Basic Service Set)
    - AP가 없으면 ad hoc 모드
    - AP가 있으면 infrastructure모드
2) ESS 
    - 두 개 이상의 BSS들이 모여서 구성

##### MAC 방식
1) PCE(Point coordination function)
    - Option
    - 중앙 집붕식 Polling 방식 사용
2) DCF(Distributed Coordination function)
    - CSMA.CA 사용. Station에서 사용

##### MAC Data Frame
[참고](http://www.ktword.co.kr/test/view/view.php?no=3352)

##### CSMA-CA
> Carrier sense Multiple Access with Collision Avoidance
1) CS(Carrier Sense) : 네트워크가 비어있으면 사용중인지 알아냄
2) MA(Multiple Access) : 네트워크사 비어있으면 누구든 사용 가능
3) CA(Collision Avoidance) :  충돌 회피

###### 채널 접근 방식
1) 충돌 (컬리젼, Collision)
    - 두 개 이상의 노드가 같은 시간대에 같은 노드에세 패킷을 전송
    - 수신 측은 데이터를 제대로 읽을 수 없게 됨
    - 충돌을 방지하고자, 채널이 사용되지 않는 것 같아도 랜덤한 시간 동안 백오프함 (기다림)
    - RTS, CTS를 사용하면, 충돌이 발생할 확률이 줄어듦

2) Hidden Terminal Prioblem (숨겨진 노드 문제)
    - 중간 터미널(A)는 양쪽 터미널(B,C)와 통신이 가능
    - 양쪽 터미널(B,C)는 서로의 통신을 감지하지 못함
        * 신호 전송 범위가 달라서 서로의 존재를 알 수 없음
        * 즉, Carrier Sensing이 힘듦 <- RTS, CTS를 사용하는 이유

3) 일반적인 CSMA-CA 동작 방식(무선 랜 등에서 사용)
    - **경합방식** : 채널을 사용하고자 하는 기기들끼리 경쟁
        * 1. 기기 A는 다른 기기가 데이터를 송신중인지 감지
        * 2. 만약 송신 중이면 대기한다.(이를 백오프(backoff)라 함)
        * 3. 송신 시작까지의 시간은 랜덤 한 시간이 할당된다
        * 4. 기다린 후, 다시 반송파 감지를 해서 다른 반송파가 있는지 확인
        * 5. 데이터 전송을 시작
```
step 1. 송신 단 -> 수신 단: RTS(Request To Send)
step 2. 수신 단 -> 송신 단: CTS(Clear To Send)
step 3. 송신 단 -> 수신 단: Data 전송
step 4. 수신 단 -> 송신 단: ACK(ACKnowledgement)
```
**RTS-CTS-DATA-ACK 방식**
```mermaid
sequenceDiagram
    Sender ->>Receiver: RTS
    Receiver -->>Sender:CTS
    Sender ->>Receiver: DATA
    Receiver -->>Sender: ACK
```
participant[Sender]
participant[Receiver]
4) CSMA-CD (Collision Detection)
    - 이더넷 (Ethernet)에 쓰이는 채널 접근 방식
    - 송신 중 충돌이 갑지 (detection)되면, 전송을 중지하고 랜덤한 시간 동안 기다리고 (backoff), 다시 전송 시도
    - 유선에서는 구현 쉬우나, 무선에서는 어려움
        * **유선에서는 송신 중에, 수신기를 켜 둘 수 있으나, 무선에서는 송신 중, 수신기를 켜두기 어렵다.**

5) CSMA-CA의 CSMA-CD와 비교한 장단점
    - 장점 : 저가로 구현
    - 단점 : 데이터 전송이 많이 지연될 수 있음
        + 전송 빈도가 높아지면, 충돌 방지 신호의 전송 속도가 느려짐

#### ZigBee
> ZigBee 물리 계층, Mac 계층 슈퍼 프레임, 분산 주소 할당 기법(이해 및 응용 연습), 지그비 라우팅 기법(트리, 메쉬)

##### ZigBee 스택
[Zigbee Stack](https://docs.digi.com//resources/documentation/digidocs/90002002/content/reference/r_zb_stack.htm?TocPath=zigbee%20networks%7C_____3)
- 스택 : 프로토콜, 소프트웨어 관한 집합체라 볼 수 있음
- 지그비 스택 : 지그비에서 정의한 프로토콜들의 구현
    * 물리(PHY) 계층
    > DSSS (Direct Sequence Spread Spectrum)  
    - 
        - **무선으로 직접 데이터를 주고 받는 계층**
        - **3개의 밴드에 27개의 채널 사용**
        - **DSSS 사용**
        - 빠른 응답지원
            * 빠른 응답이 필요한 기기도 지원
        - 전력소모를 최소화하는 전력 관리
            * 잠복기(수면기)에서도 잘 동작
    * 매체 접근제어 (MAC) 계층
    > 다수의 기기들이 전송할 때 서로 충돌을 회피
    * 네트워크 (NWK) 계층
    > 다수의 노드들이 네트워크를 형성
    * 응용지원 (APS, Application Support Sub-Layer) 계층
    > 응용(application)이 네트워크를 사용할 수 있도록 지원
    * 응용 (APL, Application)
    > 응용 프로그램 동작
##### MAC 계층
- MAC 계층 특징
    * 세 종류의 기기가 정의됨
        * Network Coordinator (NC) : 
        * Full Function Device (FFD) :
        * Reduced Function Device (RFD) :
    * MAC의 선택 사양
        * Non-Beacon 통신
        * Beacon 통신
###### 지그비 기기
- 지그비의 CSMA-CA
    * RTS, CTS를 사용하지 않음
###### 슈퍼 프레임 (Super Frame)
> 슈퍼 프레임은 비콘(Beacon), CAP(Contention Access Period), CFP(Contention Free Period)로 구성

- 최대 16개의 슬롯으로 구성
- 슈퍼 프레임은 최소 15ms에서 최소 245초 가능
- 항상 비콘으로 시작
    * 비콘은 PAN 코디네이터 (네트워크 코디네이터)가 송신
###### MAC 프레임 형식
> MAC 프레임의 종류 (Type) : 4가지
- 비콘 프레임
- 데이터 프레임
    - 상위 계층에 전달

- 확인 프레임
- MAC 프레임
    - MAC 계층 간에 전달 위해 사용 | 상위 계층에 전달 안됨

###### 데이터 프레임(Data Frame)
> 데이터의 송수신에 사용
1) Frame control field: frame type, 주소 형식 등 Frame에 관한 정보
2) Sequence Number field: Frame의 일렬 번호 -> 전송 확인하기 위해 사용
3) Payload field: 실제 Data가 실리는 곳
4) Frame check Sequence field: Frame의 에러를 체크

**기본 프레임 구조**
| 필드 (Field) | 크기 (Bytes) | 설명 |
| :--- | :--- | :--- |
| Frame Control | 2 | 프레임 제어 (종류, 주소 지정 방식 등) |
| Sequence Number | 1 | 순서 번호 |
| Address Info | 4 또는 20 | 주소 정보 (아래 참고) |
| Data Payload | n | 실제 데이터 |
| Frame Check Sequence | 2 | 오류 검사 |

**Address Info 상세 구조**
| 필드 (Field) | 크기 (Bytes) |
| :--- | :--- |
| Destination PAN ID | 0 / 2 |
| Destination Address | 2 / 8 |
| Source PAN ID | 0 / 2 |
| Source Address | 2 / 8 |
###### 주소
- Extended Address(IEEE Address)
    - 64bits
    - 지그비 장비를 위한 유일한 주소

- Short Address (NWK Address)
    - 16bits
    - 코디네이터 등으로 부터 할당 받은 주소(변경 가능)

- MAC 주소
    - PAN (Personal Area Network) ID + 주소
    - PAN ID: 네트워크 주소, 코디네이터가 할당한 ID
    - Address : 2Byte 또는 8Byte
        - 2 Byte: 코디네이터가 할당해준 주소
        - 8 Byte: 처음 제작될 때 제작사가 할당해준 주소 
        **참고: Byte를 Octet이라고 함**

- MAC 주소 필드
    - 주소 또는 PAN ID + 주소로 목적지(Destination)과 근원지(Source)를 표현

- MAC 주소 표시 방법
    - 0/2는 없을 수도 있고, 2 Byte를 쓸 수도 있다는 의미
    - 대표적인 쓰임
        - 같은 네트워크 내: 목적지 주소(2) + 근원지 주소(2) → 4byte
        - 다른 네트워크 간 : 목적지 PAN ID(2) + 목적지 주소(2)
        근원지 PAN ID(2) + 근원지 주소(2) → 8 byte
        - 다른 네트워크 간에서 코디네이터가 부여한 주소를 사용하지 않을 때:
        : 목적지 PAN ID(2) + 목적지 주소(8)
        근원지 PAN ID(2) + 근원지 주소(8) → 20 byte

| 목적지 PAN ID | 목적지 주소 | 근원지 PAN ID | 근원지 주소 |
| :---: | :---: | :---: | :---: |
| 0/2 Bytes | 2/8 Bytes | 0/2 Bytes | 2/8 Bytes |

- **어떤 주소 형식인지, 어떤 것을 (0)으로 하여 사용하지 않는지는, Frame control 필드에 표시된다.** 

###### ZigBee 주소할당
- 분산 주소 할당 기법 (Distributed Address Assignment Mechanism)
    * 16 비트 어드레스 할당 방법
    * ZigBee장치를 가진 노드가 ZigBee 네트워크에 참여할 때 이 노드의 부모노드가 정해진 식에 따라 부여
    * ZigBee 라우터는 모두 자신의 자식 노드에게 주소 할당을 할 수 있음
    => **분산 방식**

- 중앙 집중 할당 기법과의 비교
    * 중앙 집중 할당 기법 : 하나의 노드가 모든 네트워크의 기기의 주소를 할당 
    => 제어 메세지 (제어 트래픽)이 많이 필요
    * 분산 주소 할당 기법의 장점 : 네트워크 상의 트래픽을 줄일 수 있음

- 분산 할당 식: **깊이에 따른 주소 할당 크기**

$$C_{skip}(d) = (1+C_m -R_m -C_m \cdot R_m^{\quad(L_m-d-1)}) / (1-R_m)$$
* $C_m$: 최대 자식의 개수
* $L_m$: 네트워크 Tree의 최대 깊이
* $R_m$: 자식으로 가질 수 있는 최대 Zigbee 라우터 개수
* $d$: 현재 노드의 깊이
* $C_{skip}(d)$: 깊이 d 노드가 가질 수 있는 주소의 부분블록크기
* $n$: 어떤 부모 노드를 통해 네트워크에 참여한 노드의 순서
* $A_{parent}$: 부모 노드의 주소
* $A_n$: n-번째 엔드 디바이스의 주소

###### 분산 할당의 예

* **입력 변수:** $C_m = 3, R_m = 3, L_m = 3$

#### Cskip(d) 값 테이블

| Network depth (d) | Offset value, Cskip(d) |
| :---: | :---: |
| 0 | 13 |
| 1 | 4 |
| 2 | 1 |
| 3 | 0 |

#### Cskip 계산 공식

아래 공식에서 `(Cm=3, Rm=3, Lm=3)` 값이 사용됩니다.

$$C_{skip}(0) = \frac{1 + 3 - 3 - 3 \cdot 3^{(3-0-1)}}{1-3} = \frac{-26}{-2} = 13$$

$$C_{skip}(1) = \frac{1 + 3 - 3 - 3 \cdot 3^{(3-1-1)}}{1-3} = \frac{-8}{-2} = 4$$

$$C_{skip}(2) = \frac{1 + 3 - 3 - 3 \cdot 3^{(3-2-1)}}{1-3} = \frac{-2}{-2} = 1$$

#### 네트워크 구조 설명 (다이어그램)

다이어그램은 각 노드(장치)의 주소가 어떻게 할당되는지를 보여줍니다.

* **Root (주소: 0)**
    * `depth = 0`, $C_{skip}(0) = 13$
    * **자식 노드 (depth 1):**
        * **노드 (주소: 1)**
            * `depth = 1`, $C_{skip}(1) = 4$
            * **자식 노드 (depth 2):**
                * 노드 (주소: 2)
                * 노드 (주소: 6)
        * **노드 (주소: 14)**
        * **노드 (주소: 27)**
            * `depth = 1`, $C_{skip}(1) = 4$
            * **자식 노드 (depth 2):**
                * 노드 (주소: 28)
                * 노드 (주소: 32)