# Lab 02 — 소프트웨어 가상 ECU

Python과 python-can으로 읽기·쓰기 요청을 처리하는 소프트웨어 ECU를 구현했습니다. Linux의 `vcan0`에서 실습용 단일 프레임 규격으로 응답과 설정값 유지 여부를 확인했습니다.

## 자동 검사 결과

최종 실행에서 **21개 케이스의 검사 84개가 통과**했습니다. 초기화 쓰기·읽기, 본 시험, 후속 읽기를 케이스마다 확인했습니다. [검증 로그](logs/20261110T110145991731Z-lab02-2-final/verification.log) · [ECU 로그](logs/20261110T110145991731Z-lab02-2-final/ecu.log) · [실행 정보](logs/20261110T110145991731Z-lab02-2-final/execution.json)

| 검사 | 관찰 결과 |
|---|---|
| 정상 읽기 및 쓰기 75·0·100 | 응답과 후속 읽기가 기대값과 일치 |
| 범위 초과 쓰기 101·65535 | 범위 오류 응답, 초기값 50 유지 |
| 길이 0~3·5~8, 미지원 명령, 읽기 VALUE 오류 | 규격의 오류 응답과 일치, 값 50 유지 |
| 다른 ID, RTR, 확장 프레임, CAN FD, 오류 프레임 | 각 송신 후 1초 동안 응답 ID `0x121` 미관찰 |

## Wireshark 캡처

별도 입력 검증 실행의 PCAPNG에는 표준 11비트 Classical CAN 프레임 6개가 기록됐습니다. 요청 ID는 `0x120`, 응답 ID는 `0x121`이며 DLC는 모두 4입니다. 세 교환에서 응답의 SEQ·STATUS·현재값이 실습 규격과 일치했습니다. [PCAPNG 원본](captures/lab02-input-validation.pcapng)

| 요청 → 응답 | 요청 Payload | 응답 Payload | 관찰 결과 |
|---|---|---|---|
| 1 → 2 | `11 02 00 3C` | `11 00 00 3C` | 쓰기 60 성공 |
| 3 → 4 | `12 02 00 65` | `12 03 00 3C` | 쓰기 101 거부, 값 60 유지 |
| 5 → 6 | `13 01 00 00` | `13 00 00 3C` | 후속 읽기 값 60 |

![가상 ECU 쓰기, 범위 오류, 후속 읽기 캡처](screenshots/02-ecu-input-validation.png)

요청·응답의 캡처 시각 차이는 각각 203.641µs, 169.910µs, 206.838µs입니다. 캡처의 관찰 간격에는 송수신 경로가 포함되며 ECU 내부 처리 시간은 별도로 측정하지 않았습니다.

## 증적 범위

- 최종 자동 검사에는 텍스트 로그가 남아 있습니다. 범위 초과 쓰기 이후 유지값은 자동 검사에서 **50**, 별도 캡처에서 **60**입니다.
- 초기 읽기 전용 구현의 [읽기 캡처](captures/lab02-ecu-read-test.pcapng)에는 요청 `10 01 00 00`과 응답 `10 00 00 32`가 한 번 기록됐습니다. [Wireshark 화면](screenshots/01-ecu-request-response.png) · [별도 초기 실행 로그](logs/20261110T075641242631Z/verification.log)
- [이전 자동 검사 로그](logs/20261110T102017300029Z-lab02-2/verification.log)의 RTR 송신 표기는 생성자에 전달한 데이터입니다. 실제 RTR은 빈 Payload와 DLC 0이며 최종 로그는 실제 메시지 필드를 기록합니다.
- CAN FD·오류 프레임 결과는 `vcan0`에서의 무응답 관찰입니다. 물리 버스·실제 차량·물리 ECU, 장시간 부하, ECU 미실행 시 타임아웃은 시험 범위 밖입니다.

## 통신 규격

표준 11비트 Classical CAN을 사용합니다.

| 항목 | 정의 |
|---|---|
| 요청 / 응답 ID | `0x120` / `0x121` |
| 요청 Payload | `[SEQ, CMD, VALUE_H, VALUE_L]`, 정확히 4바이트 |
| 응답 Payload | `[SEQ, STATUS, CURRENT_H, CURRENT_L]`, 정확히 4바이트 |
| 정수 형식 | unsigned 16-bit big-endian |
| 초기 setting_value | 50 (`0x0032`) |
| 지원 명령 | 읽기 `CMD=0x01` (VALUE=0), 쓰기 `CMD=0x02` (VALUE=0~100) |
| 성공 STATUS | `0x00`, SEQ는 요청 값을 그대로 반환 |
| 테스트 요청 / 기대 응답 | `10 01 00 00` / `10 00 00 32` |

정상 쓰기는 상태를 변경하고 변경된 값을 응답합니다. 잘못된 요청은 상태를 유지하며 현재 값을 응답합니다. 다른 ID, 확장 프레임, CAN FD, RTR, 오류 프레임은 응답 없이 무시합니다.

| STATUS | 의미 |
|---|---|
| `0x00` | 성공 |
| `0x01` | Payload 길이 오류 (다른 명령 오류보다 우선) |
| `0x02` | 미지원 명령 |
| `0x03` | 쓰기 값 범위 초과 |
| `0x04` | 읽기 요청 VALUE가 0이 아님 |

길이가 4바이트가 아니면 첫 바이트를 SEQ로 반환하며, 빈 Payload의 SEQ는 `0x00`입니다.

## 실행 절차

저장소 루트에서 실행합니다. 전제 조건은 Ubuntu 24.04, Python 3.12와 활성화된 `vcan0`입니다. 인터페이스 준비에는 관리자 권한이 필요하며 [Lab 01 절차](../01-can-network-analysis/README.md#1-가상-can-인터페이스-준비)를 참고합니다.

가상환경을 만들고 의존성을 설치합니다.

```bash
python3 -m venv labs/02-virtual-ecu/.venv
labs/02-virtual-ecu/.venv/bin/python -m pip install -r labs/02-virtual-ecu/requirements.txt
```

일반 사용자 권한으로 터미널 A에서 ECU를 실행합니다. `READY` 출력 후 터미널 B에서 클라이언트를 실행합니다.

```bash
labs/02-virtual-ecu/.venv/bin/python labs/02-virtual-ecu/src/ecu.py
```

```bash
labs/02-virtual-ecu/.venv/bin/python labs/02-virtual-ecu/tests/test_client.py
```

기대 결과는 검사 84개 통과와 클라이언트 종료 코드 0입니다. 시험에는 약 84초가 걸립니다. 전용 가상 인터페이스를 사용하고 ECU는 `Ctrl+C`로 종료합니다. 두 프로그램은 `--channel`을 지원하며 기본값은 `vcan0`입니다. 재실행 로그는 별도 이름으로 저장합니다.

[프로젝트 개요](../../README.md)
