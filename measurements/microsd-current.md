# microSD card current

Current drawn by the recorder with different microSD cards, while recording and while asleep
with the card left powered (SD Sleep not set to Power off).

## Test conditions

| | |
|---|---|
| Board | Snap 4.0. LS1/LS2 v4 boards are expected to give the same results (same PCB design; not measured) |
| Firmware | Snap4 4.51. The previous Snap firmware was checked and showed the same currents |
| Supply voltage | 4 V (Power Profiler Kit II output) |
| Sample rate, channels | 48 kHz, 1 channel |
| Meter | Nordic Power Profiler Kit II |
| Cards | Purchased from B&H Photo |

Record mA and sleep mA are for the whole recorder, not the card alone.

## Results

| Brand | Model | GB | Record mA | Sleep mA | Date | Notes |
|---|---|---|---|---|---|---|
| Kingston | Canvas Select Plus | 256 | 42 | 1.34 | 2026-12-11 | |
| SanDisk | Extreme | 1000 | 47 | 1.69 | 2026-12-11 | |
| Lexar | 633x (LSDMI256BBNL633A) | 256 | 49 | 55 | 2026-12-11 | Sleep higher than record |
| Lexar | Silver Plus | 256 | 51 | 64 | 2026-12-11 | Sleep higher than record (confirmed, not a typo) |
| PNY | Elite-X | 256 | 63 | 1.8 | 2026-12-11 | |
| Kingston | Canvas Go! Plus (SDCG4/256GB) | 256 | 73 | 44 | 2026-12-11 | |
| Samsung | Sonic Pro Plus | 256 | 79 | 48 | 2026-12-11 | |
| Samsung | T9 | 256 | 82 | 51 | 2026-12-11 | |
| SanDisk | Extreme | 2000 | 86 | 55 | 2026-12-11 | |
| SanDisk | Extreme | 256 | 88 | 58 | 2026-12-11 | |
| PNY | EX microSD Express (P-SDU256P31880EXP-GE) | 256 | 102 | 73 | 2026-12-11 | microSD Express card |
