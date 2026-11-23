# Lab 04 — AutoHack 표본 분석과 가상 ECU 검사

| 작업 | 대상과 방법 | 관찰 결과 |
|---|---|---|
| [공개 AutoHack 데이터 분석](04-1-fuzzing/README.md) | C-CAN의 Normal·Fuzzing 레이블별 처음 10,000행 비교 | 고유 CAN ID는 Normal 108개, Fuzzing 2,033개 |
| [메모리 기반 자동 검사](04-2-virtual-ecu-fuzzing/README.md#메모리-기반-자동-입력-검증) | Lab 02 ECU의 입력 처리에 메모리 기반 CAN 대역 사용 | 입력 207개와 후속 읽기 174개, 총 381개 통과 |
| [가상 CAN 자동 검사](04-2-virtual-ecu-fuzzing/README.md#가상-can-정상-통신-검사) | `vcan0`에서 정상 쓰기와 읽기 | 8개 통과 |
| [가상 CAN 수동 입력 검증](04-2-virtual-ecu-fuzzing/README.md#가상-can-수동-입력-검증) | 별도 `vcan0` 실행에서 요청과 응답을 캡처 | 요청 6건의 응답 ID·DLC·Payload가 기대값과 일치 |

AutoHack 원본 ZIP은 `data/raw/`에 로컬 보관하며 Git에서 제외합니다.
