# 02. FreeRTOS 설계

## 기능마다 쓴 객체와 이유

| 필요한 상황 | FreeRTOS 기능 | 쓰는 곳 |
|---|---|---|
| 빠른 주기 일과 오래 걸리는 일이 함께 있음 | 선점형 우선순위, `vTaskDelayUntil` | Nucleo: 사진 처리 중에도 VSYNC 대응 / Zybo: 2차 판단·ACK 대기 중에도 무선 수신·경보·감시 |
| 하나뿐인 자원을 여럿이 씀 | Mutex (priority inheritance) | HC-12 송신, UART 송신, 로그, TM message buffer |
| 같은 자원이 N개 | Counting semaphore | 사진 저장 칸 4개, EPS 전력 예산 |
| 외부 사건에 바로 반응 | Task notification, Binary semaphore (FromISR) | VSYNC, UART 수신, 지상국 패스 신호, ACK·NACK 대기 |
| 바이트 흐름, 길이가 다른 메시지 | Stream buffer, Message buffer | UART 수신 바이트 / 가변 길이 TM |
| 급한 메시지, 최신값만 필요 | Queue `SendToFront`, 길이 1 queue (mailbox) | 경보를 queue 맨 앞에, 전력 상태, 테스트베드 명령 |
| 여러 task 상태를 한 번에 | Event group | task 생존 표시, 패스 상태, 촬영 허용 |
| 주기 신호, 시간 초과 | Software timer | heartbeat 0.1초, 모드 전파, 부저, 위성 끊김 감시 |
| 할 일이 없을 때 절전 | Tickless idle | Nucleo SAFE·LOWPWR |

## SAFE에서 스케줄링 바꾸기

- 고장 task와 사진 송신 task를 `vTaskSuspend`로 멈춥니다.
- 감시(Supervisor) task 우선순위를 3 → 6으로 올립니다 (`vTaskPrioritySet`).
- 해제할 때는 모드를 먼저 바꾸고 task를 깨웁니다 (깨운 task가 아직 SAFE인 것을 보고 다시 멈추지 않게).

## PL(FPGA)

| 블록 | 하는 일 |
|---|---|
| PL watchdog | 각 task가 살아 있음 신호를 0.5초 안에 못 보내면 인터럽트 → SAFE. CPU가 멈춰도 PL이 독립적으로 시간을 셈 |
| task별 watchdog | 어느 task가 멈췄는지 기록 (SAFE 원인 표시) |
| hardware trace | task가 바뀔 때 PL에 번호만 쓰고 시간은 PL이 잼 → CPU 부담 없이 task별 실행 시간 |
| AXI UART Lite × 3 | Nucleo, EPS, HC-12 링크 |

## 효과 비교 (기능 끔·켬)

지상국 `feat XX` 명령으로 기능을 끄고 켜서 비교합니다.

| 비트 | 켬 | 끔 | 비교 시험 |
|---|---|---|---|
| 0x01 | 경보 queue SendToFront | SendToBack | 사진 전송 중 경보 지연 |
| 0x02 | 무선 mutex | binary semaphore | 우선순위 역전 (`inv 20`) |
| 0x04 | 사진 칸 counting semaphore | 보호 없는 정수 | 공유 값 꼬임 (`race 10`) |
| 0x08 | PL watchdog으로 SAFE | heartbeat만 | 고장 주입 (`fault`) |
| 0x10 | SAFE에서 suspend·우선순위 변경 | 모드 플래그만 | 고장 주입 |

Nucleo는 리셋할 때 B1을 누르고 있으면 같은 기능을 반복문 하나로 도는 superloop 모드로 시작합니다. 두 모드의 프레임 손실·명령 지연은 Zybo 로그 `NUC_MEAS`(2초마다)로 비교합니다.
