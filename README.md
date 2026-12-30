# SX6812 LoRa Mesh Node

## 1. Overview

A compact battery powered Sub-GHZ LoRa mesh node. This is built around Nordic nRF52840 and Semtech SX1262, with an GNSS, USB C charging, and a PCB Antenna.

## 2. Features

**LoRa** : +22dBm, 150-960 MHz.
**RF Filter** : 0900FM15K0039
**RF Switch** : AS179-92LF
**Charging** : IP2312-4V35

## 3. Block Diagram 

```

                 ┌──────────────┐
   USB-C 5V ────►│  IP2312-4V35 │──► VBAT ──► DW01A + FS8205A ──► BAT+
   (J1, 6P)      │   Charger    │                  (protection)
                 └──────────────┘
                        │
                        │ VBAT_SYS
                        ▼
                 ┌──────────────┐
                 │ 3.3 V Reg    │──► 3V3 rail
                 │  (Rev B)     │
                 └──────────────┘
                        │
        ┌───────────────┼────────────────┬───────────────┐
        ▼               ▼                ▼               ▼
   ┌─────────┐    ┌──────────┐     ┌──────────┐    ┌──────────┐
   │nRF52840 │    │  SX1262  │     │  L76K    │    │ LEDs, NTC│
   │  (U1)   │◄──►│  (U2)    │     │  (U3)    │    │  FPC, hdr│
   └─────────┘    └────┬─────┘     └────┬─────┘    └──────────┘
                       │ SPI                 │ UART
                       ▼                     ▼
                 ┌──────────┐          ┌──────────┐
                 │   FL1    │          │ GNSS ANT │
                 │Johanson  │          └──────────┘
                 │0900FM15  │
                 └────┬─────┘
                      │ SW_RFO / SW_RFI
                      ▼
                 ┌──────────┐
                 │  AS179   │  J1 (common)
                 │  RF sw.  │────────┐
                 └──────────┘        │
                                     ▼
                              ┌────────────┐
                              │ π-network  │
                              │ (R_S,C_S1, │
                              │   C_S2)    │
                              └─────┬──────┘
                                    ▼
                              ┌────────────┐
                              │ PCB IFA    │
                              │ ANT_FEED   │
                              └────────────┘
                            
```

## 4. Hardware

| Reference | Qty | Value | Footprint | Rough Unit Price (USD) |
| :--- | :--- | :--- | :--- | :--- |
| C1 | 1 | 22uF Ceramic | Capacitor_SMD:C_0603_1608Metric | ~$0.15 |
| C2,C3 | 2 | 100nF Ceramic | Capacitor_SMD:C_0603_1608Metric | ~$0.02 |
| C4 | 1 | 22µF | Capacitor_SMD:C_0603_1608Metric | ~$0.15 |
| C7 | 1 | 47nF | Capacitor_SMD:C_0402_1005Metric | ~$0.01 |
| C8,C10,C11,C20,C21,C22,C23,C24,C25,C26,C31,C32,C33,C34,C35,C36,C37 | 17 | 1uF | Capacitor_SMD:C_0603_1608Metric | ~$0.02 |
| C9 | 1 | 4.7uF | Capacitor_SMD:C_0603_1608Metric | ~$0.05 |
| C12,C15,C16,C17,C18,C19,C29,C30 | 8 | 100nF | Capacitor_SMD:C_0402_1005Metric | ~$0.01 |
| C13,C14 | 2 | 2.2uF | Capacitor_SMD:C_0603_1608Metric | ~$0.03 |
| C27,C28 | 2 | 10uF | Capacitor_SMD:C_0603_1608Metric | ~$0.05 |
| C38,C39,C40,C41,C42 | 5 | 100pF | Capacitor_SMD:C_0402_1005Metric | ~$0.01 |
| D1 | 1 | LED_RED | LED_SMD:LED_0603_1608Metric | ~$0.10 |
| D2 | 1 | LED_GREEN | LED_SMD:LED_0603_1608Metric | ~$0.10 |
| FB1 | 1 | FerriteBead | Inductor_SMD:L_0603_1608Metric | ~$0.05 |
| FL1 | 1 | 0900FM15K0039 | RF_Converter:Balun_Johanson_0900FM15K0039 | ~$0.46[reference:11] |
| FPC1 | 1 | FPC-05F-20PH20 | Meow_footprints:FPC-SMD_20P-P0.50... | ~$0.10[reference:12] |
| J1 | 1 | USB_C_Receptacle_PowerOnly_6P | Connector_USB:USB_C_Receptacle_GCT... | ~$1.08[reference:13] |
| J2,J9,J10 | 3 | P_H | Connector_PinSocket_2.54mm:PinSocket_1x03... | ~$0.10 |
| J3,J4,J5,J6,J7,J8 | 6 | Conn_01x04_Pin | Connector_PinHeader_2.00mm:PinHeader_1x04... | ~$0.05 |
| L1 | 1 | 2.2 uH Power Inductor | Inductor_SMD:L_0805_2012Metric | ~$0.15 |
| L2 | 1 | 15 uH | Inductor_SMD:L_0805_2012Metric | ~$0.15 |
| Q1 | 1 | FS8205A_C2830320 | Easyeda:SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BR | ~$0.05[reference:14] |
| R1,R2,R4,R7,R8 | 5 | 1k | Resistor_SMD:R_0603_1608Metric | ~$0.01 |
| R3 | 1 | 68k | Resistor_SMD:R_0603_1608Metric | ~$0.01 |
| R5,R6 | 2 | 5.1k | Resistor_SMD:R_0603_1608Metric | ~$0.01 |
| R9,R10 | 2 | 10k | Resistor_SMD:R_0603_1608Metric | ~$0.01 |
| R11 | 1 | 0 | Resistor_SMD:R_0603_1608Metric | ~$0.01 |
| TH1 | 1 | 10k Thermistor_NTC | Resistor_SMD:R_0603_1608Metric | ~$0.10 |
| TP1 | 1 | Bat+ | TestPoint:TestPoint_Pad_D2.0mm | ~$0.10 |
| TP2 | 1 | Bat- | TestPoint:TestPoint_Pad_D2.0mm | ~$0.10 |
| TP3 | 1 | Out+ | TestPoint:TestPoint_Pad_D2.0mm | ~$0.10 |
| TP4 | 1 | Out- | TestPoint:TestPoint_Pad_D2.0mm | ~$0.10 |
| U1 | 1 | nRF52840 | Package_DFN_QFN:Nordic_AQFN-73... | ~$6.55[reference:15] |
| U2 | 1 | SX1262IMLTRT | Package_DFN_QFN:QFN-24-1EP... | ~$3.25[reference:16] |
| U3 | 1 | L76K | Meow_footprints:GPS-SMD_18P-L10.1-W9.7... | ~$10.90[reference:17] |
| U4 | 1 | IP2312-4V35 | Easyeda:ESOP-8_L4.9-W3.9-P1.27... | ~$0.33[reference:18] |
| U5 | 1 | DW01A | Package_TO_SOT_SMD:SOT-23-6 | ~$0.02[reference:19] |
| U6 | 1 | AS179-92LF | Package_TO_SOT_SMD:SOT-363_SC-70-6 | ~$1.22[reference:20] |
| U7 | 1 | AMS1117-3.3 | Package_TO_SOT_SMD:SOT-223-3_TabPin2 | ~$0.22[reference:21] |
| Y1,Y2 | 2 | 35 MHz | Crystal:Crystal_SMD_2520-4Pin_2.5x2.0mm | ~$1.16[reference:22] |

## 5. Firmware

Opensource firmware like [Meshstatic](https://github.com/meshtastic/firmware/releases/tag/v2.7.26.54e0d8d) can be used. 
The current firmware build included in firmware folder is latest build from [Meshstatic](https://github.com/meshtastic/firmware/releases/tag/v2.7.26.54e0d8d) repo.

To flash :

nRF Connect Programmer (J-Link) 
OpenOCD with nrf52.cfg
Black Magic Probe 

## 6. Drawbacks

I designed this board with no prior experience in radio tuning, or drawing a PCB antenna. Hence, this board might not work without debugging.

## 7. Credits

- [KiCad](https://www.google.com/url?opi=89978449&q=https://www.kicad.org/&sa=U&ved=2ahUKEwimlZP32eWXAxW-jOEIHdIBCzUQFnoECBEQAQ&usg=AOvVaw3RWTRyOBHwgJWf9Tp2GrV8), used as cad.
- [easyeda2kicad](https://github.com/BiggiePete/easyeda2kicad-App) extension for downloading footprint,symbols, 3d models.
- Interactive BOM Plugin.
- Notable Mentions : Ultra librarian, Component Search Engine and my music playlist.
- [Meshstatic](https://github.com/meshtastic/firmware/releases/tag/v2.7.26.54e0d8d)
- YSWS : Embassy

## 8. AI Usage 

AI was not used for connections / routing. Only used to figure out a few how to do things in Linux or finding LCSC part numbers as I was new to arch (I use arch BTW !)

## 9. Gallery

![PCB](Renders/PCB.png)
![PCB](Renders/PCB3D.png)
