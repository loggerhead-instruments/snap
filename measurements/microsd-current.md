# microSD card tests

## Current

Current drawn by the recorder with different microSD cards, while recording and while asleep
with the card left powered (SD Sleep not set to Power off).

### Test conditions

| | |
|---|---|
| Board | Snap 4.0. LS1/LS2 v4 boards are expected to give the same results (same PCB design; not measured) |
| Firmware | Snap4 4.51. The previous Snap firmware was checked and showed the same currents |
| Supply voltage | 4 V (Power Profiler Kit II output) |
| Sample rate, channels | 48 kHz, 1 channel |
| Meter | Nordic Power Profiler Kit II |
| Cards | Purchased from B&H Photo |

Record mA and sleep mA are for the whole recorder, not the card alone.

### Results

| Brand | Model | GB | Record mA | Sleep mA | Date | Notes |
|---|---|---|---|---|---|---|
| Kingston | Canvas Select Plus (SDCS3/256GB) | 256 | 42 | 1.34 | 2026-12-11 | |
| SanDisk | Extreme | 1000 | 47 | 1.69 | 2026-12-11 | |
| Lexar | 633x (LSDMI256BBNL633A) | 256 | 49 | 55 | 2026-12-11 | Sleep higher than record |
| Lexar | Silver Plus | 256 | 51 | 64 | 2026-12-11 | Sleep higher than record (confirmed, not a typo) |
| PNY | Elite-X (P-SDU256U3100EX-GE) | 256 | 63 | 1.8 | 2026-12-11 | |
| Kingston | Canvas Go! Plus (SDCG4/256GB) | 256 | 73 | 44 | 2026-12-11 | |
| Samsung | Sonic Pro Plus | 256 | 79 | 48 | 2026-12-11 | |
| Samsung | T9 | 256 | 82 | 51 | 2026-12-11 | |
| SanDisk | Extreme | 2000 | 86 | 55 | 2026-12-11 | |
| SanDisk | Extreme | 256 | 88 | 58 | 2026-12-11 | |
| PNY | EX microSD Express (P-SDU256P31880EXP-GE) | 256 | 102 | 73 | 2026-12-11 | microSD Express card |

## Write speed

Write times measured with the SDWriteTest sketch (LS1-LS2 repo, Arduino/SDWriteTest) on the
two 256 GB cards with the lowest sleep current. The other cards were not tested.

### Test conditions

| | |
|---|---|
| Board | LS1 v4.3 |
| Sketch settings | 300 kHz, 1 channel, 300 s files (180 MB), continuous (no sleep between files) |
| Write size | 16,384 bytes, as the recorder |
| Fast fill | First 200 GB written back-to-back; the rest at recording speed |
| Audio buffer at 300 kHz mono | About 43 ms: a longer write drops audio |

### Fast fill results

Back-to-back writes, no audio timing, so dropped audio is not counted in this part.

| Brand | Model | GB | GB written | MB/s | Longest write ms | Writes >50 ms | >100 ms | >250 ms | >600 ms | >1 s | Errors (W O C R WD) | Longest open ms | Longest close ms |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| PNY | Elite-X (P-SDU256U3100EX-GE) | 256 | 2.0 (11 files, stopped early) | 1.72 | 755 | not recorded | not recorded | not recorded | 2 or more | 0 | 0 0 0 0 0 | 8 | 65 |
| Kingston | Canvas Select Plus (SDCS3/256GB) | 256 | 200 (1112 files) | 1.78 (after 1.1 GB) | at least 147 | 26 after 1.1 GB; final not recorded | not recorded | 0 | 0 | 0 | 0 0 0 0 0 | at least 91 | at least 45 |

- PNY Elite-X, 2026-12-11: exFAT, 256 KB clusters, 250.2 GB, card name "Stora", SN 5FB4E2E6.
  Stopped after 11 files to test the Kingston. Every file had a write of 123 ms or longer,
  and files 3 and 5 each had one of 755 ms. No write, close or restart errors, although
  755 ms is longer than SdFat's 600 ms write timeout.
- Kingston Canvas Select Plus, 2026-12-11 to 2026-12-13: after the first 1.1 GB (6 files) the
  longest write was 84 ms, with 26 writes over 50 ms and none over 100 ms. By 196 to 200 GB
  (files 1090 to 1112) about half the files had a write of 124 to 147 ms. "At least" values are
  from the terminal lines kept (files 1 to 6 and 1090 to 1112), not the whole fill.
- Longest open follows the number of files in the day folder: about 50 to 60 ms near 288
  files, 1 ms in a new folder.

### Logger-paced results

Writes at recording speed after the fast fill, on the last part of the card. Dropped audio is
the sketch's estimate: audio that arrived while the buffer (about 43 ms at 300 kHz mono) was full.

| Brand | Model | GB | Card position | Files | Longest write ms | Audio dropped | Dropped per 300 s file | Errors (W O C R WD) |
|---|---|---|---|---|---|---|---|---|
| Kingston | Canvas Select Plus (SDCS3/256GB) | 256 | 200 to 215 GB (interim, still running) | 85 | 171 | 898 s of 25,500 s (3.5%) | median 8.1 s, range 0.04 to 39 s | 0 0 0 0 0 |

- Kingston, 2026-12-13: the files fall into two groups. 29 of 85 had no write over 100 ms and
  lost 0.2 s on average (1.3 s at most). The other 56 had writes of 122 to 171 ms and lost 16 s
  on average. No write was over 250 ms, so 48 kHz mono (buffer about 270 ms) would lose nothing;
  48 kHz stereo (buffer about 140 ms) would be marginal on the 145 ms writes.
