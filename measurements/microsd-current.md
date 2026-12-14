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

### Sample rate sweep

SDWriteTest in Sweep mode: at each of 48, 96, 200, 250 and 300 kHz it writes 60 s files one
after the other at recording speed, with a 10 s gap (audio stopped) before each rate. The
table shows the audio dropped in each file, in ms. File 1 is the one after the gap.

Card: Kingston Canvas Select Plus (SDCS3/256GB), SN 1202B078, exFAT, 256 KB clusters, 1 channel,
LS1 v4.3 board, 2026-12-13. The card still held the files from the fill test above: the first
sweep reported 32.4 GB free for the run.

Sweep 1, two files at each rate (one round):

| Rate | Buffer | File 1 | File 2 | Longest write ms |
|---|---|---|---|---|
| 48 kHz | 267 ms | 0 | 0 | 29 |
| 96 kHz | 133 ms | 0 | 0 | 61 |
| 200 kHz | 64 ms | 0 | 0 | 41 |
| 250 kHz | 51 ms | 23 | 0 | 74 |
| 300 kHz | 43 ms | 21 | 1,824 | 63 |

Sweep 2, five files at each rate (one round):

| Rate | Buffer | File 1 | File 2 | File 3 | File 4 | File 5 | Longest write ms |
|---|---|---|---|---|---|---|---|
| 48 kHz | 267 ms | 0 | 0 | 0 | 0 | 0 | 30 |
| 96 kHz | 133 ms | 0 | 0 | 0 | 0 | 0 | 79 |
| 200 kHz | 64 ms | 475 | 888 | 8,771 | 959 | 13 | 145 |
| 250 kHz | 51 ms | 0 | 0 | 0 | 4 | 0 | 54 |
| 300 kHz | 43 ms | 8,379 | 9,084 | 26 | 0 | 0 | 145 |

- No write, open or close errors and no restarts in either sweep.
- The drops are not tied to the file after the gap. In sweep 2 they came in two spells of a
  few minutes (files 11 to 14 and 21 to 22 of the run), in which the longest write per file
  was 121 to 145 ms; outside them it was 28 to 79 ms. The 250 kHz files fell between the spells.
- Sweep 2 was stopped 12 files into its second round (37 files, 0.68 GB, 39 minutes). Totals
  from its WRTEST.TXT:

| Rate | Files | Files with drops | Dropped s | Longest write ms |
|---|---|---|---|---|
| 48 kHz | 10 | 0 | 0.000 | 146 |
| 96 kHz | 10 | 1 | 0.021 | 149 |
| 200 kHz | 7 | 5 | 11.105 | 145 |
| 250 kHz | 5 | 1 | 0.004 | 54 |
| 300 kHz | 5 | 3 | 17.490 | 145 |

- Highest rate with no drops, and none at any lower rate: 48 kHz. In the second round a spell
  landed on the 48 and 96 kHz files: the 146 ms write fitted the 48 kHz buffer (267 ms), the
  149 ms write did not fit the 96 kHz buffer (133 ms) and dropped 21 ms.
- Whole run: 41,218 writes, 1,407 over 50 ms, 442 over 100 ms, none over 250 ms; longest open
  125 ms, longest close 45 ms; 28.6 s of audio dropped in 39 minutes. Card made 1/2026; the run
  had 32.17 GB free.

Sweep 3, five files at each rate, 3 rounds and part of a fourth (97 files, 2.05 GB, 1 h 41 min),
same card, 2026-12-13. Totals from WRTEST.TXT. The run had 31.46 GB free, so the card was not
empty: that is the free space left by sweep 2.

| Rate | Files | Files with drops | Dropped s | Longest write ms |
|---|---|---|---|---|
| 48 kHz | 20 | 0 | 0.000 | 146 |
| 96 kHz | 20 | 2 | 0.025 | 139 |
| 200 kHz | 20 | 6 | 10.746 | 146 |
| 250 kHz | 20 | 7 | 18.782 | 146 |
| 300 kHz | 17 | 11 | 19.427 | 126 |

- Highest rate with no drops, and none at any lower rate: 48 kHz.
- Whole run: 124,892 writes, 2,152 over 50 ms, 712 over 100 ms, none over 250 ms; longest open
  140 ms, longest close 117 ms; 49.0 s of audio dropped. No errors or restarts.

Sweep 4, five files at each rate, 2 rounds and part of a third (54 files, 1.10 GB, 57 min),
same card after reformatting, 2026-12-13. Totals from WRTEST.TXT. The run had 249.93 GB free,
so the card was empty.

| Rate | Files | Files with drops | Dropped s | Longest write ms |
|---|---|---|---|---|
| 48 kHz | 14 | 0 | 0.000 | 122 |
| 96 kHz | 10 | 2 | 0.014 | 146 |
| 200 kHz | 10 | 1 | 0.006 | 70 |
| 250 kHz | 10 | 6 | 26.297 | 145 |
| 300 kHz | 10 | 6 | 22.464 | 145 |

- Highest rate with no drops, and none at any lower rate: 48 kHz.
- Whole run: 67,138 writes, 1,589 over 50 ms, 472 over 100 ms, none over 250 ms; longest open
  73 ms, longest close 117 ms; 48.8 s of audio dropped. No errors or restarts.
- Reformatting did not change the result: the same spells of writes up to 146 ms as on the
  nearly full card, the first within 0.04 GB. When the card was new (fast fill above) the
  longest write in the first 1.1 GB was 84 ms, with none over 100 ms.

Sweep 5, five files at each rate, 21 rounds (528 files, 11.29 GB, 9 h 11 min), same card after
a full format (quick format off), 2026-12-14. Totals from WRTEST.TXT. The run had 249.93 GB free.

| Rate | Files | Files with drops | Dropped s | Share of audio dropped | Longest write ms |
|---|---|---|---|---|---|
| 48 kHz | 108 | 0 | 0.000 | 0% | 172 |
| 96 kHz | 105 | 1 | 0.013 | 0.0002% | 146 |
| 200 kHz | 105 | 26 | 42.593 | 0.7% | 163 |
| 250 kHz | 105 | 56 | 78.497 | 1.2% | 145 |
| 300 kHz | 105 | 74 | 160.965 | 2.6% | 149 |

- Highest rate with no drops, and none at any lower rate: 48 kHz.
- Whole run: 689,130 writes, 9,164 over 50 ms, 2,071 over 100 ms, none over 250 ms; longest
  write 172 ms; longest open 150 ms, longest close 120 ms; 282.1 s of audio dropped. No errors
  or restarts.
- A full format did not remove the spells of slow writes either. Over all the sweeps this card
  has dropped nothing at 48 kHz mono and has never had a write over 250 ms.

#### SanDisk Extreme 1 TB

Card name SN01T, SN 91A082B8, made 2/2025, 1023.9 GB, exFAT, 512 KB clusters, 1 channel,
2026-12-14. Five files at each rate, 2 rounds and part of a third (68 files, 1.39 GB,
1 h 11 min). Totals from WRTEST.TXT. The run had 1023.30 GB free, so the card was empty.

| Rate | Files | Files with drops | Dropped s | Longest write ms |
|---|---|---|---|---|
| 48 kHz | 15 | 0 | 0.000 | 15 |
| 96 kHz | 15 | 0 | 0.000 | 30 |
| 200 kHz | 15 | 1 | 0.020 | 83 |
| 250 kHz | 13 | 0 | 0.000 | 25 |
| 300 kHz | 10 | 0 | 0.000 | 24 |

- Highest rate with no drops, and none at any lower rate: 96 kHz, because of one 83 ms write
  in a 200 kHz file (20 ms dropped). It was the only write over 50 ms in 84,684.
- Longest open 19 ms, longest close 8 ms. No errors or restarts.
- Not yet tested in a sweep on a nearly full card. In the earlier fast fill of a 1 TB SanDisk
  Extreme (SDWriteTest/TEST-LOG.md, run 2) the longest write was 258 ms.
