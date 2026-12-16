# prebuilt

빌드 없이 바로 보드에 올리는 파일입니다.

- `p3_nucleo.bin`: NUCLEO 드라이브에 끌어 놓기
- `uno_*.hex` + `upload_uno.bat`: Uno 3대 업로드
- `zybo/sd/BOOT.BIN` (v1.3): PC 없이 운용용 부팅 이미지 (fsbl + bit + elf). QSPI에 쓰거나(v1.3 운용) SD 카드에 복사. 방법은 `zybo/sd/README.md`
- `zybo/`: Zybo 빌드 결과 (bit, xsa, elf, ps7_init.tcl). `zybo\run.bat`이 `zybo/out`에 없으면 여기 파일을 씀. 올리는 데는 Vitis가 설치돼 있어야 함 (빌드는 안 해도 됨)

> 이 폴더의 파일은 12/16 시연에 쓴 빌드입니다. 12/17에 소스에서 경보 내용을 바꿨습니다(가장 가까운 지점 좌표 → 추정 궤도 각도). 바뀐 소스는 컴파일만 확인했고 보드에서는 시험하지 않았습니다. `pc_tools`는 두 형식의 경보를 모두 읽습니다.
