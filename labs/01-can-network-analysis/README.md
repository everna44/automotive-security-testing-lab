# Lab 01 — CAN 프레임 분석

Linux SocketCAN의 가상 인터페이스 `vcan0`에서 CAN 프레임을 송수신하고, Wireshark에서 CAN ID, 데이터 길이와 Payload를 읽었습니다. 표시 필터 `can.id == 0x123`으로 3개 중 2개를 확인했습니다.

## 실제 PCAP 분석 결과

[원본 캡처: lab01-can-basic-communication.pcap](captures/lab01-can-basic-communication.pcap)

SocketCAN으로 기록된 표준 11비트 Classical CAN 데이터 프레임 3개입니다.

| 항목 | 확인 값 |
|---|---|
| 실제 형식 | PCAP v2.4, little-endian |
| 캡슐화(Encapsulation) | SocketCAN |
| 타임스탬프 정밀도 | 마이크로초(µs) |
| 파일 크기 | 120바이트 |
| 패킷 수 | 3개 |
| 패킷 데이터 합계 | 48바이트 — SocketCAN 레코드 16바이트 × 3 |
| 첫 패킷부터 마지막 패킷까지 | 15.297475초 |
| 캡처 길이 상한(Snaplen) | 262144바이트 |

SHA-256:

```text
3935292f8ebc4c0870c5158504049768b5eb17b7b7bf5f64dc37d1f94f67d68a
```

상대 시간은 첫 패킷의 저장된 타임스탬프를 기준으로 계산했습니다.

| 프레임 | 상대 시간(초) | CAN ID(16진수) | CAN ID(10진수) | 데이터 길이 | Payload |
|---|---:|---|---:|---:|---|
| 1 | 0.000000 | `0x123` | 291 | 4바이트 | `11 22 33 44` |
| 2 | 7.443161 | `0x123` | 291 | 5바이트 | `11 22 33 44 55` |
| 3 | 15.297475 | `0x456` | 1110 | 4바이트 | `AA BB CC DD` |

세 프레임의 Extended Frame, Remote Transmission Request(RTR), Error 플래그는 모두 꺼져 있습니다. 각 레코드의 캡처 길이와 원래 길이는 모두 16바이트입니다.

## 스크린샷과 증적 대조

### CAN 프레임 분석

![Wireshark에서 CAN ID 0x123과 4바이트 Payload 분석](screenshots/01-can-frame-analysis.png)

전체 3개 프레임 목록과 첫 프레임의 ID `0x123`, 데이터 길이 4, Payload `11223344`가 보입니다.

### CAN ID 필터

![can.id == 0x123 필터 적용 후 2개 프레임 표시](screenshots/02-can-id-filtering.png)

`can.id == 0x123` 적용 후 3개 중 2개가 표시됩니다. 선택된 두 번째 프레임에는 길이 5와 Payload `1122334455`가 보입니다.

### 가상 CAN 송수신

![vcan0 구성과 cansend 및 candump 실행 화면](screenshots/lab01-can-communication.png)

`vcan0` 구성 명령, 인터페이스 상태, 송수신 명령 및 수신 출력이 보입니다. 수신 Payload가 아래와 같이 달라 PCAP과 같은 실행인지 확인할 수 없습니다.

| 항목 | 터미널 화면 | PCAP |
|---|---|---|
| 첫 번째 수신 프레임 | `0x123`, 5바이트, `12 23 33 44 44` | `0x123`, 4바이트, `11 22 33 44` |
| `0x123`의 5바이트 Payload | `12 23 33 44 44` | `11 22 33 44 55` |

Wireshark 스크린샷에는 나노초 자리까지 시간이 표시되지만, 현재 원본 PCAP의 저장 정밀도는 마이크로초입니다. 본문의 상대 시간은 원본 파일을 기준으로 작성했으며, 정밀도 차이의 원인은 확인되지 않았습니다.

화면에는 `cansend vcan0 123#1234123412345` 입력 뒤 `Wrong CAN-frame format!`도 보입니다. 데이터가 홀수 개의 16진수 문자로 입력된 사례입니다. 이는 `cansend`의 입력 형식 오류 관찰이며, 비정상 CAN 프레임이 전송되었거나 ECU가 이를 거부했다는 증거가 아닙니다.

## 해석 범위

- Wireshark 패킷 목록의 길이 16바이트는 SocketCAN 레코드 길이입니다. CAN 상세 정보의 Payload는 4바이트 또는 5바이트입니다.
- 인터페이스 이름 `vcan0`는 터미널 화면에서 확인됩니다. PCAP에는 인터페이스 이름이 저장되지 않았습니다.
- Ubuntu 24.04는 실습 기록에 기재된 환경입니다. 커널과 도구 버전 출력은 남아 있지 않습니다.
- 세 프레임은 ID·길이·Payload 관찰의 근거입니다. 신호 정의(DBC)가 없어 차량 물리량을 해석할 수 없으며, 물리 버스의 타이밍·ACK·CRC·중재나 실차 동작은 검증 범위 밖입니다.

## 재현 절차

Ubuntu 터미널에서 실행합니다. 패키지 설치와 인터페이스 설정에는 관리자 권한이 필요합니다.

```bash
sudo apt update
sudo apt install can-utils wireshark
```

### 1. 가상 CAN 인터페이스 준비

새 실습 세션에서 실행합니다. `vcan0`가 이미 존재하면 `ip link add`는 생략합니다. 기존 인터페이스를 삭제하거나 다른 실습 설정을 덮어쓰지 않습니다.

```bash
sudo modprobe vcan
ip -details link show vcan0
```

조회 결과 인터페이스가 없을 때만 생성합니다.

```bash
sudo ip link add dev vcan0 type vcan
```

인터페이스를 활성화하고 상태를 확인합니다.

```bash
sudo ip link set vcan0 up
ip -details link show vcan0
```

기존 화면에서는 `UP`, `LOWER_UP`, `link/can`, `vcan`을 확인했습니다. 화면의 `state UNKNOWN`만으로 인터페이스 설정 실패라고 판단하지 않습니다.

### 2. 수신 대기

터미널 A에서 실행하고, 송신 완료 후 `Ctrl+C`로 종료합니다.

```bash
candump vcan0
```

### 3. Wireshark 캡처 시작

일반 사용자로 Wireshark를 실행하고 `vcan0`를 선택해 캡처를 시작합니다. 프레임 송신 전에 캡처가 시작되어 있어야 합니다.

```bash
wireshark
```

이후 캡처는 기존 증적을 덮어쓰지 않도록 저장소 밖의 새 경로에 저장합니다. 예: `/tmp/lab01-reproduction.pcap`. 저장 대화상자에서 파일 형식을 **pcap**으로 명시적으로 선택합니다. PCAPNG로 저장했다면 확장자는 `.pcapng`를 사용합니다. 확장자 변경만으로 파일 형식이 변환되지는 않습니다.

### 4. 프레임 송신

터미널 B에서 다음을 순서대로 실행합니다. **기존 PCAP의 ID·Payload·순서를 재현하기 위한 명령**입니다.

```bash
cansend vcan0 123#11223344
cansend vcan0 123#1122334455
cansend vcan0 456#AABBCCDD
```

`candump`에서 기대하는 ID, 길이, Payload는 다음과 같습니다.

```text
vcan0  123  [4]  11 22 33 44
vcan0  123  [5]  11 22 33 44 55
vcan0  456  [4]  AA BB CC DD
```

실행 간격과 스케줄링에 따라 상대 시간은 달라집니다. 기존 캡처의 시간 간격을 정확히 재생하는 절차가 아닙니다. 다른 송신 프로그램이 실행 중이면 추가 프레임이 보일 수 있습니다.

### 5. 분석 및 비교

캡처를 중지하고 저장한 뒤 ID, 데이터 길이, Payload를 아래 원본 분석 표와 비교합니다. 표시 필터(Display filter)에 다음을 입력합니다.

```text
can.id == 0x123
```

위 세 프레임만 캡처했다면 2개가 표시되어야 합니다. 표시 필터는 화면에 보여줄 패킷을 선택하며 원본 캡처에서 다른 패킷을 삭제하지 않습니다.

기존 원본을 다시 분석하려면 저장소 루트에서 실행합니다.

```bash
wireshark labs/01-can-network-analysis/captures/lab01-can-basic-communication.pcap
```

[Lab 02 — 소프트웨어 가상 ECU](../02-virtual-ecu/README.md) · [프로젝트 개요](../../README.md)
