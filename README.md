# FreeRTOS CubeSat Wildfire Monitoring Testbed

경희대학교 임베디드 시스템 설계 Project 3 (2조)

Zybo Z7-20, NUCLEO-F103RB, Arduino Uno 3개로 만든 큐브위성 산불 감시 테스트베드입니다. 회전판 한 바퀴를 궤도 한 바퀴로 보고, 위성 보드(Zybo, Nucleo, EPS Uno)가 보조배터리로 돌면서 지구 띠 위의 산불 LED를 촬영합니다. 지상국 위를 지나는 동안(패스) 무선으로 경보와 사진을 내려보내고, 고장이 나면 스스로 SAFE 모드로 들어갑니다. 모든 보드는 FreeRTOS로 동작하며, 기능마다 task를 나누고 queue, mutex, semaphore, stream buffer 등으로 통신합니다.

시연 영상: [링크 넣기]

## 주요 기능

| 기능 | 보드 | 내용 |
|---|---|---|
| 산불 1차 감지 | Nucleo | OV7670 카메라 160x120 픽셀마다 빨강 판정 (R ≥ 150, R − G·B ≥ 125, 빨간 칸 7개 이상). 노출 고정으로 켜진 LED만 보이게 |
| 산불 2차 판단 | Zybo | 후보 프레임 여러 장의 밝기 흔들림(깜빡임)과 크기로 확정. 반사광·조명·빨간 물체 거름 |
| 경보·사진 | Zybo → 지상국 | 확정 즉시 경보(ACK·재전송), 160x120 원본을 Zybo가 JPEG(품질 50)로 압축해 패스 중 조각 전송, 빠진 조각만 NACK로 다시 |
| 전력 모드 | EPS Uno | 조도센서로 일식 판단 → LOWPWR (촬영 0.5초 간격), 해 → NOMINAL (0.2초) |
| SAFE 모드 | Zybo (PL) | FPGA 하드웨어 watchdog과 task별 감시. task가 멈추거나 보드 heartbeat가 끊기면 SAFE, 지상국 명령으로만 해제 |
| 지상국 | Uno + PC | 패스 신호로 BEACON, TM 수신·명령 송신, 관제 대시보드(세계지도, 현장 사진, 태양 감지, 통신 상태) |
| 테스트베드 | Uno | 회전판 모터, 태양 LED 4개(궤도 일식 구간에서 끔), 산불 LED 2개(50 ms마다 깜빡임), AS5600 각도센서로 패스 구간 판정 |

## 시스템 구성

```
                 ┌──────────────── 위성 (회전판 위, 보조배터리) ─────────────────┐
 산불 LED ◀─빛── │ Nucleo + OV7670 ─UART 115200─▶ Zybo Z7-20 (OBC) ◀─UART 9600─ EPS Uno │
 (테스트베드)    │  1차 후보, 사진   ◀─명령·모드──  PS: FreeRTOS 10 task  ─모드─▶ 조도센서 │
                 │                                PL: watchdog, UART×3, trace          │
                 └──────────────────────────────────────┬─────────────────────────────┘
                                                        │ HC-12 433 MHz 9600 bps (경보, TM, 사진 / BEACON, 명령)
 테스트베드 Uno ─D2 패스 신호─▶ 지상국 Uno + HC-12 ─USB─▶ PC 관제 대시보드
 (모터, 태양·산불 LED, AS5600)
```

| 보드 | 역할 |
|---|---|
| Zybo Z7-20 | 산불 2차 판단, 사진 JPEG 압축·다운링크, 경보, TM/TC, SAFE 모드, 모드 결정 |
| NUCLEO-F103RB | 카메라 촬영, 1차 후보 검출, 후보·원본 사진 전송 |
| EPS Uno | 조도·배터리로 전력 상태 판단, Zybo에 보고 |
| 지상국 Uno | 패스 감지, BEACON, 경보 ACK, TM 수신, 명령 전달 |
| 테스트베드 Uno | 회전판, 태양·산불 LED, 각도로 패스·일식 구간 판정 |

## 하드웨어

| 구분 | 부품 |
|---|---|
| 제어 보드 | Zybo Z7-20 (Zynq-7020) × 1, NUCLEO-F103RB × 1, Arduino Uno × 3 |
| 센서 | OV7670 + AL422B FIFO 카메라, 조도센서(LDR), AS5600 자기 각도센서 |
| 통신 | HC-12 무선 모듈 × 2 (433 MHz) |
| 구동·표시 | L298N + DC 모터 (회전판), 태양 LED × 4, 산불 LED × 3, 부저 |
| 전원 | 보조배터리 (위성 보드 3개) |

| 보드 | 핀 |
|---|---|
| Zybo Pmod JD | JD1 → Nucleo D2(RX), JD2 ← Nucleo D8(TX), JD3 → EPS D8, JD4 ← EPS D9 (1k/2k 분압) |
| Zybo Pmod JE | JE1 → HC-12 RXD, JE2 ← HC-12 TXD, JE3 SET |
| Nucleo | 카메라 D0~D7 = PC0~PC7, VSYNC PA0, HREF PB8, WEN PA4, WRST PB12, RRST PB14, OE PB15, SIOC/SIOD PB10/PB11 |
| EPS Uno | 조도센서 A0, Zybo 링크 D8/D9 |
| 지상국 Uno | HC-12 D8/D9 (SET D12), 패스 신호 D2, 버튼 D4/D6/A0, 부저 D7, RGB LED A1~A3 |
| 테스트베드 Uno | L298N ENA D5, IN1 D7, IN2 A1 / 태양 LED D3·D6·D12·A0 / 산불 LED D9·D10·D11 / 버튼 D4·A2 / 패스 출력 D2 / AS5600 A4·A5 |

## 통신

모든 링크는 같은 프레임을 씁니다: `0xAA | TYPE | SEQ | LEN | PAYLOAD(0~26) | CRC-8`. 경보, 고장 알림, 명령은 ACK를 받을 때까지 최대 3번 다시 보냅니다.

| TYPE | 방향 | 내용 |
|---|---|---|
| 0x01 HEARTBEAT | 모든 보드 | 0.1초마다 생존 신호 (끊기면 SAFE) |
| 0x14 CAND / 0x10 FIRE | Nucleo → Zybo | 빨간 점이 보인 프레임마다 위치·크기·밝기 (2차 판단 재료) |
| 0x15 FULL_CHUNK | Nucleo → Zybo | 확정 뒤 160x120 원본 사진 |
| 0x11 PHOTO_CHUNK / 0x12 INFO / 0x16 END / 0x17 NACK | Zybo ↔ 지상국 | JPEG 사진 조각, 빠진 조각 재요청 |
| 0x20 ALERT / 0x21 SAT_FAULT | Zybo → 지상국 | 산불 경보, 고장 알림 |
| 0x22 TM | Zybo → 지상국 | 1초마다 모드, 조도, 사진 칸, 재전송·CRC 수 등 |
| 0x30 BEACON / 0x31 LOS | 지상국 → Zybo | 패스 시작·끝 |
| 0x32 CMD | 지상국 → Zybo | SAFE 해제·진입, 사진 재요청, 고장 주입, 기능 켬/끔 |
| 0x40 POWER / 0x41 MODE | EPS ↔ Zybo | 전력 상태, 위성 모드 |

## FreeRTOS 사용

| 보드 | task (우선순위) | 주요 객체 |
|---|---|---|
| Zybo | RadioRx(5), NucRx(4), Alert(4), Supervisor(3), Analysis(3), Tc(3), EpsRx(3), Tm(2), Downlink(2), Cli(1) | 경보 queue(SendToFront), 무선 mutex, 사진 칸 counting semaphore, UART stream buffer, TM message buffer, 생존 event group, software timer |
| Nucleo | LinkRx(5), Capture(4), Report(3), Process(2), Cli(1) | VSYNC task notification, FIFO binary semaphore, 송신 queue, stream buffer, tickless idle |
| Uno 3대 | Power·Link / Radio·Pass / Motor·Sun·Fire·USB | mailbox(길이 1 queue), mutex, binary semaphore FromISR, software timer |

SAFE에서는 고장 task와 사진 송신 task를 `vTaskSuspend`하고 감시 task 우선순위를 올립니다(`vTaskPrioritySet`). Nucleo에는 같은 기능을 FreeRTOS 없이 반복문으로 도는 비교 모드(superloop)가 있습니다(B1 누른 채 리셋).

## 폴더 구성

```
code/
├── common/        보드 공통 프레임 형식 (p3_proto)
├── zybo/          Zybo: hw/ (Vivado, PL watchdog·UART) + sw/ (Vitis FreeRTOS 응용)
├── nucleo/        Nucleo 카메라 탑재체 (Makefile, STM32CubeIDE GCC)
├── uno_eps/       EPS Uno
├── uno_ground/    지상국 Uno
├── uno_testbed/   테스트베드 Uno
├── pc_tools/      관제 대시보드, 로그 모니터, 카메라 튜닝 툴
└── prebuilt/      바로 올리는 파일 (Zybo QSPI 이미지, Nucleo bin, Uno hex)

docs/
├── 01_시스템_구성.md
├── 02_FreeRTOS_설계.md
├── 03_보드별_동작.md
├── 04_빌드_실행.md
└── images/
```

## 실행 방법

1. `code/prebuilt`의 파일을 각 보드에 올립니다: Zybo는 `zybo/flash_qspi.bat`(QSPI 부팅), Nucleo는 `p3_nucleo.bin`을 NODE_F103RB 드라이브에 복사, Uno 3대는 `upload_uno.bat <eps|ground|testbed> COMx`.
2. 위성 보드 3개를 보조배터리로 켭니다 (Zybo JP5 = QSPI).
3. PC에 지상국 Uno와 테스트베드 Uno를 연결하고 `code/pc_tools`에서 `run_dashboard.bat` → `run_monitor.bat` 순서로 실행합니다.
4. 명령 입력 창에서 `tst run 100`으로 회전판을 돌리고, `tst s 1`~`s 4`로 산불 LED를 켭니다.

자세한 내용은 `docs/04_빌드_실행.md`를 참고하세요.

## 팀

[팀원 이름]
