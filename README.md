# HWLib - KiCad 라이브러리

□ Update : R.261218.04

## 폴더 구조
```
HWLib/                      ← 환경변수 HWLIB_DIR 로 등록
├── symbols/                심볼 (기능별, 파일 1개 = 라이브러리 1개)
├── footprints/             풋프린트 (패키지 형태별, .pretty 폴더 1개 = 라이브러리 1개)
├── 3dmodels/               3D 모델 (.step) - footprints 폴더명과 1:1 대응
├── datasheets/             데이터시트 (부품 분류별)
└── _lib_tables/            KiCad 등록용 sym-lib-table / fp-lib-table
```

## symbols/ (기능별 분류)
| 라이브러리                                       | 내용                                       |
| ------------------------------------------- | ---------------------------------------- |
| `HWLib_Power.kicad_sym`                     | 전원 심볼 (GND, VCC, +3V3, PWR_FLAG)         |
| `HWLib_Device.kicad_sym`                    | 범용 수동소자 (R, C, L, 페라이트 비드, 퓨즈) - Generic |
| `HWLib_Diode.kicad_sym`                     | 다이오드, 쇼트키, 제너, TVS/ESD                   |
| `HWLib_LED.kicad_sym`                       | LED, RGB LED                             |
| `HWLib_Transistor_BJT.kicad_sym`            | BJT 트랜지스터                                |
| `HWLib_Transistor_FET.kicad_sym`            | MOSFET, 로드 스위치용 FET                      |
| `HWLib_Regulator_Linear.kicad_sym`          | LDO, 선형 레귤레이터                            |
| `HWLib_Regulator_Switching.kicad_sym`       | DC-DC 벅/부스트 컨버터                          |
| `HWLib_Battery_Management.kicad_sym`        | Li-ion 충전 IC, 보호 IC, 연료게이지               |
| `HWLib_Power_Protection.kicad_sym`          | eFuse, 로드 스위치, 역전압 보호                    |
| `HWLib_Amplifier_Operational.kicad_sym`     | OP-AMP                                   |
| `HWLib_Amplifier_Instrumentation.kicad_sym` | 계측 증폭기 (INA 계열)                          |
| `HWLib_Analog_ADC.kicad_sym`                | ADC (로드셀용 24bit ADC 포함)                  |
| `HWLib_Analog_DAC.kicad_sym`                | DAC                                      |
| `HWLib_Reference_Voltage.kicad_sym`         | 전압 레퍼런스                                  |
| `HWLib_MCU.kicad_sym`                       | 마이크로컨트롤러                                 |
| `HWLib_Memory.kicad_sym`                    | EEPROM, Flash                            |
| `HWLib_Interface.kicad_sym`                 | UART/USB/RS-485/CAN 트랜시버, 레벨 시프터         |
| `HWLib_Logic.kicad_sym`                     | 로직 게이트, 버퍼                               |
| `HWLib_Oscillator.kicad_sym`                | 크리스탈, 오실레이터                              |
| `HWLib_RF_Module.kicad_sym`                 | BLE/Wi-Fi/LoRa 무선 모듈, 안테나                |
| `HWLib_Sensor.kicad_sym`                    | 온도/압력/가속도 등 센서                           |
| `HWLib_Connector.kicad_sym`                 | 커넥터 (MPN 지정 부품)                          |
| `HWLib_Connector_Generic.kicad_sym`         | 범용 핀헤더/단자 (Generic)                      |
| `HWLib_Switch.kicad_sym`                    | 택트/슬라이드/토글 스위치                           |
| `HWLib_Relay.kicad_sym`                     | 릴레이                                      |
| `HWLib_Mechanical.kicad_sym`                | 마운팅 홀, 테스트 포인트, 피듀셜                      |

## footprints/ (패키지 형태별 분류)
| 라이브러리 | 내용 |
|---|---|
| `HWLib_Resistor_SMD.pretty` | 칩 저항 0402/0603/0805... |
| `HWLib_Resistor_THT.pretty` | 리드형 저항 |
| `HWLib_Capacitor_SMD.pretty` | 칩 커패시터, 탄탈 |
| `HWLib_Capacitor_THT.pretty` | 전해/필름 커패시터 |
| `HWLib_Inductor_SMD.pretty` | 파워 인덕터, 페라이트 비드 |
| `HWLib_Diode_SMD.pretty` | SOD/SMA/SMB 다이오드 |
| `HWLib_LED_SMD.pretty` | SMD LED |
| `HWLib_Fuse.pretty` | 퓨즈, PTC |
| `HWLib_Package_TO_SOT_SMD.pretty` | SOT-23, SOT-223, DPAK |
| `HWLib_Package_TO_SOT_THT.pretty` | TO-92, TO-220 |
| `HWLib_Package_SO.pretty` | SOIC, SSOP, TSSOP, MSOP |
| `HWLib_Package_DFN_QFN.pretty` | DFN, QFN |
| `HWLib_Package_QFP.pretty` | LQFP, TQFP |
| `HWLib_Package_BGA.pretty` | BGA, WLCSP |
| `HWLib_Package_DIP.pretty` | DIP |
| `HWLib_Crystal.pretty` | 크리스탈, 오실레이터 |
| `HWLib_RF_Module.pretty` | 무선 모듈, 칩 안테나 |
| `HWLib_Sensor.pretty` | 센서 전용 패키지 |
| `HWLib_Connector_PinHeader.pretty` | 2.54/1.27mm 핀헤더, 소켓 |
| `HWLib_Connector_JST.pretty` | JST PH/GH/SH/XH |
| `HWLib_Connector_USB.pretty` | USB-C, Micro-B |
| `HWLib_Connector_TerminalBlock.pretty` | 단자대 |
| `HWLib_Connector_Other.pretty` | 기타 커넥터 (FPC, 배터리 커넥터 등) |
| `HWLib_Button_Switch.pretty` | 택트/슬라이드 스위치 |
| `HWLib_Relay.pretty` | 릴레이 |
| `HWLib_Battery.pretty` | 배터리 홀더, 패드 |
| `HWLib_MountingHole.pretty` | 마운팅 홀 |
| `HWLib_TestPoint.pretty` | 테스트 포인트 |
| `HWLib_Fiducial.pretty` | 피듀셜 마크 |
| `HWLib_Logo_Graphic.pretty` | 로고, 실크 그래픽 |

## 명명 규칙
- 라이브러리명: `HWLib_대분류_소분류`, 단수형, 공백 금지 (KLC G1.1, G1.5)
- 심볼명: Generic은 기능명(`R`, `C_Polarized`), Atomic은 제조사 부품번호(`HX711`, `TP4056`)
- 풋프린트명: IPC-7351 스타일 `패키지_핀수_바디크기_피치` 예) `SOIC-8_3.9x4.9mm_P1.27mm`, `R_0603_1608Metric`
- 3D 모델: 풋프린트와 같은 이름의 `.step` 을 같은 이름의 `.3dshapes` 폴더에 저장
- 데이터시트: `제조사_부품번호.pdf`
- 추가 필드(심볼): `MPN`, `Manufacturer`, `Supplier_PN`

## KiCad 등록 방법
1. HWLib 폴더를 원하는 위치에 둡니다 (예: `D:/KiCad/HWLib`).
2. KiCad → 환경설정 → 경로 설정에서 `HWLIB_DIR` = HWLib 폴더 경로 추가.
3. `_lib_tables/sym-lib-table` 의 `(lib ...)` 줄들을 KiCad 전역 심볼 라이브러리 테이블에 붙여넣습니다.
   - Windows: `%APPDATA%/kicad/<버전>/sym-lib-table`
   - KiCad를 닫은 상태에서 편집하고, 원본은 먼저 백업하세요.
4. `fp-lib-table` 도 같은 방법으로 `%APPDATA%/kicad/<버전>/fp-lib-table` 에 추가합니다.
   (또는 심볼/풋프린트 라이브러리 관리자에서 "기존 라이브러리 추가"로 하나씩 등록)

## Update
- 261215.03: 신규 2(LED, FT232RNL)
- 261211.02: 신규 2(USBLC6-2SC6, MMBT2222A)
- 261210.01: 신규 5(C, C_Polarized, L, R, RK09K113004U)

## Latest Update
- 261218.04: symbol 3개, footprint 2개 추가(ESP32-S3-WROOM-1 → `footprints/HWLib_RF_Module.pretty`, STM32F103C8T6 → `footprints/HWLib_Package_QFP.pretty`), (LM1117IMPX-3.3 → `symbols/HWLib_Regulator_Linear.kicad_sym`)
  3D 모델 추가 (lqfp48_stm.step → `3dmodels/HWLib_Package_QFP.3dshapes`)
