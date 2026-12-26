# Smart Parking System | 입·출차 카메라와 실시간 통신

**5인 팀 프로젝트 · 박태준 · 시스템 아키텍처 설계 및 카메라·네트워크 통신 담당**

차량이 차단기 앞에 도착하면 어떤 카메라의 어느 프레임을 번호판 인식에 사용해야 할까요? 저는 카메라, ESP32, 메인 서버, AI 모듈 사이의 데이터 흐름과 통신 구조를 설계했습니다. 입구와 출구의 영상을 별도 경로로 전송하고, 센서 신호가 들어오면 메인 서버가 해당 방향의 최신 JPEG를 골라 인식 결과를 돌려받는 통신 흐름을 담당했습니다.

[전체 시연](https://github.com/user-attachments/assets/d7a5715a-bdbe-41e3-a171-3eb0294c5739) · [정면 시연](https://github.com/user-attachments/assets/0d103d21-2599-4b68-a5f8-4182db57f63c) · [카메라 송신 코드](camera_sender.py) · [서버 통신 모듈](mainServer/)

## 내가 맡은 부분

| 구현 범위 | 처리 방식 | 관련 코드 |
|---|---|---|
| 시스템 아키텍처 설계 | 영상 스트림과 센서 이벤트를 메인 서버에서 연결하고 OCR 결과를 입·출차 처리로 전달 | [서버 연결부](mainServer/mainServer.py#L2013-L2044) |
| 입·출차 카메라 동시 송신 | Linux에서 카메라를 탐색하고 장치별 스레드로 촬영·압축·송신 | [CameraSender](camera_sender.py#L37-L178) |
| UDP 영상 수신 | 프레임별로 조각을 모아 순서대로 재조립하고 완성된 JPEG를 공유 | [CameraReceiver](mainServer/Camera_network.py#L17-L91) |
| 센서와 영상 연결 | 입차·출차 이벤트에 맞는 카메라를 선택해 OCR을 요청하고 결과를 ESP32로 반환 | [입차 처리](mainServer/ESP32_network.py#L164-L202) · [출차 처리](mainServer/ESP32_network.py#L214-L245) |
| TCP 요청·응답 연결 | 공통 헤더로 메시지 경계를 구분하고 요청 ID로 OCR 응답을 연결 | [패킷 처리](mainServer/network_basic.py#L53-L101) · [응답 대기열](mainServer/AI_network.py#L146-L181) |

팀 전체는 차량 인식, 주차면 6곳의 상태 관리, 요금 계산, RFID 결제, 차단기 제어를 연동했습니다. 아래 코드는 제가 담당한 통신 경로와 팀원들이 개발한 모듈이 만나는 지점을 함께 보여 줍니다.

## 카메라에서 차단기까지

```mermaid
flowchart LR
    IN["입차 카메라"] -->|UDP 5001| RX1["입차 JPEG"]
    OUT["출차 카메라"] -->|UDP 5002| RX2["출차 JPEG"]
    subgraph MAIN["메인 서버"]
        RX1 --> SEL["센서 방향에 맞는 프레임 선택"]
        RX2 --> SEL
        SEL --> REQ["OCR 요청"]
        RESULT["인식 결과"] --> DB["입차 기록 또는 출차 요금 조회"]
    end
    MCU["ESP32"] -->|TCP 5000 센서 이벤트| SEL
    REQ -->|TCP 6000| AI["YOLO · EasyOCR"]
    AI -->|요청 ID와 인식 결과| RESULT
    DB -->|차량 정보 또는 요금| MCU
```

예를 들어 출차 센서가 작동하면 메인 서버는 **UDP 5002에서 마지막으로 조립을 마친 이미지**를 가져옵니다. 이 이미지에 출차 방향을 표시해 AI 모듈로 보내고, 반환된 차량 번호로 요금을 조회해 ESP32에 전달합니다. 입차 시에는 UDP 5001의 이미지를 사용하고 차량 번호와 차종, 진입 시각을 기록합니다.

[메인 서버 연결부](mainServer/mainServer.py#L2013-L2044) · [AI 측 요청 처리](AI/ai_server.py#L129-L185) · [ESP32 측 패킷 처리](ESP32/smart_parking.cpp#L112-L175)

## 통신 설계에서 풀어야 했던 문제

### 1. 영상 조각의 도착 순서가 바뀌면 어떻게 복원할까?

카메라는 영상을 계속 송신합니다. 매 프레임을 JPEG로 압축한 뒤 최대 1,400바이트씩 나누고 각 조각 앞에 8바이트 헤더를 붙입니다. 송신 기본 설정은 640×480, 목표 10 FPS, JPEG 품질 85입니다.

| UDP 헤더 필드 | 크기 | 용도 |
|---|---:|---|
| `frame_id` | 4 B | 같은 프레임에 속하는 조각 구분 |
| `packet_id` | 2 B | 프레임 안에서 조각의 위치 지정 |
| `total_packets` | 2 B | 모든 조각이 도착했는지 확인 |

수신기는 조각 번호를 키로 저장하고, 한 프레임이 완성되면 번호 순으로 이어 붙입니다. 이때 잠금으로 최신 JPEG를 교체해 OCR 요청이 조립 중인 데이터를 읽지 않도록 했습니다.

**남은 한계** — 패킷이 유실되면 해당 프레임은 완성되지 않습니다. 현재 수신기는 새 프레임이 완성될 때 미완성 조각도 함께 비웁니다. 영상이 끊겼을 때 오래된 JPEG가 재사용될 수 있어, 센서 이벤트 시각과 프레임 수신 시각의 차이를 검사하는 것이 다음 개선점입니다.

### 2. TCP에서 요청과 응답을 어떻게 구분할까?

영상은 계속 갱신되지만 차량 번호와 요금은 어느 센서 요청에 대한 결과인지 구분해야 합니다. ESP32와 AI 모듈의 TCP 연결에는 같은 12바이트 헤더를 사용합니다.

```text
version (1 B) | message_type (1 B) | command (2 B) | request_id (4 B) | data_size (4 B)
```

- **메시지 경계** — `recv_exact()`가 먼저 헤더를 채우고, 이어서 `data_size`만큼 본문을 읽습니다. 수신 본문은 최대 8 MiB로 제한합니다.
- **응답 연결** — 메인 서버는 `request_id`별 대기열을 만들고 AI에서 돌아온 결과를 해당 대기열에 전달합니다. 요청이 끝나면 대기열을 제거합니다.
- **실패 처리** — 준비된 영상이 없거나 AI 응답 대기 시간이 초과되면 ESP32에 오류 상태를 돌려줍니다. 메인 서버의 AI 응답 대기 설정은 30초입니다.

[메인 서버 프로토콜](mainServer/network_basic.py) · [AI 프로토콜](AI/network_basic.py) · [AI 연결 클라이언트](AI/ai_server.py)

## 통신 동작 검증

실제 차량과 장치 없이 합성 이미지와 모의 소켓을 사용해 송수신 함수를 확인했습니다. 아래 결과는 패킷 처리 동작에 관한 것으로, 실환경 지연 시간이나 번호판 인식률은 측정하지 않았습니다.

| 조건 | 확인한 결과 |
|---|---|
| 640×480 합성 JPEG 232,972바이트를 167개로 분할해 역순으로 전달 | 재조립된 JPEG가 송신 데이터와 바이트 단위로 일치 |
| 초기 상태에서 같은 프레임의 조각 1개 누락 | 불완전한 이미지가 최신 프레임으로 등록되지 않음 |
| TCP 수신 한 번에 최대 7바이트씩 반환 | 입차·출차 양쪽 모두 요청 ID, 방향, JPEG 복원 |

## 카메라 송신기 실행

Linux에서 V4L2 카메라와 OpenCV 미리보기를 사용할 수 있는 환경이 필요합니다. [송신 설정](camera_sender.py#L21-L34)의 `DEFAULT_SERVER_IP`를 메인 서버 주소로 변경한 뒤 저장소 최상위에서 실행합니다.

```bash
python3 -m pip install opencv-python
python3 camera_sender.py
```

장치 한 대만 감지되면 입차 영상만 송신합니다. 두 대일 때는 탐색 순서대로 입차와 출차에 배정하므로 미리보기에서 방향을 확인하세요. 종료는 `q` 또는 `Ctrl+C`입니다. 전체 입·출차 시연에는 메인 서버, MySQL, AI 모듈과 ESP32가 추가로 필요합니다.

## 팀 프로젝트와 역할

| 이름 | 담당 |
| --- | --- |
| 김대현 | 메인서버, DB, GUI |
| 이준성 | 메인서버, DB, GUI |
| 김선우 | AI 모델, OCR |
| 송주한 | ESP32, 하드웨어 |
| 박태준 | 시스템 아키텍처 설계, 카메라 및 네트워크 통신 |

![스마트 주차 시스템 전체 구성](https://github.com/user-attachments/assets/8de31d9c-90a5-4333-aa51-a93ca61c86d0)

### 팀 시연 영상

| 촬영 시점 | 영상 |
|---|---|
| 전체 | [시연 1](https://github.com/user-attachments/assets/d7a5715a-bdbe-41e3-a171-3eb0294c5739) · [시연 2](https://github.com/user-attachments/assets/0887aa9b-bbc4-4761-9e36-92321984fec3) · [시연 3](https://github.com/user-attachments/assets/dab733ae-5c8d-49fd-afe3-b7fb6f84a5d7) |
| 정면 | [시연 1](https://github.com/user-attachments/assets/0d103d21-2599-4b68-a5f8-4182db57f63c) · [시연 2](https://github.com/user-attachments/assets/9268ef86-878c-4fed-84c8-4576744ee5de) |

<details>
<summary>시스템 구성도와 입·출차 시퀀스 보기</summary>

![하드웨어 아키텍처](https://github.com/user-attachments/assets/1eb9a07e-40e7-4f5f-a4b6-d11c10c50759)

![소프트웨어 아키텍처](https://github.com/user-attachments/assets/102aa3d5-bda5-43a9-9657-15b8ee33ad94)

![입차 시퀀스](https://github.com/user-attachments/assets/c8ec158f-c273-4e22-b936-05a929918ecf)

![출차 시퀀스](https://github.com/user-attachments/assets/4ff12002-41a6-43e0-8c57-a750e52fc832)

![주차장 하드웨어 구성](https://github.com/user-attachments/assets/f20bc24e-6803-482e-8875-7df2db5de659)

![장치 연결 구성](https://github.com/user-attachments/assets/3f1cbdbf-5fee-4fe2-a7c9-a159f8f065b1)

</details>

### 팀 기술 스택

| 구분 | 기술 |
| --- | --- |
| Main server | Python, PyQt, MySQL |
| AI | YOLO, EasyOCR, PyTorch, OpenCV |
| Embedded | ESP32, Servo Motor, RFID, Ultrasonic Sensor, LCD Display |
| Network | TCP, UDP, Python, Binary Protocol, Multithreading |
