# Lane 7: Local transcription

## Evidence rows

| Id | Kind | Detail |
| --- | --- | --- |
| E1 | observed evidence | `corpus/youtube-transcripts.json` summary |
| E2 | observed evidence | `corpus/youtube-captions.json` no-caption rows |
| E3 | observed evidence | `probes/T-THALIA-0001/lane7-work/transcripts.jsonl` |
| E4 | observed evidence | `probes/T-THALIA-0001/transcribe-lane7.py` |
| E5 | observed evidence | `probes/T-THALIA-0001/prose-gate-lane7-report.json` |
| E6 | observed evidence | `probes/T-THALIA-0001/build-lane7-transcripts.js` |
| E7 | observed evidence | `corpus/youtube-no-caption-durations.json` summary |
| E8 | observed evidence | `probes/T-THALIA-0001/lane7-work/transcripts-batch2.jsonl` |
| E9 | observed evidence | `corpus/youtube-transcript-comparison.json` summary |
| E10 | observed evidence | `probes/T-THALIA-0001/build-lane7-durations.js` |
| E11 | observed evidence | `probes/T-THALIA-0001/lane7-targets-base-en.json` |
| E12 | observed evidence | `probes/T-THALIA-0001/build-lane7-base-comparison.js` |
| E13 | observed evidence | `probes/T-THALIA-0001/lane7-work/transcripts-batch3.jsonl` |
| E14 | observed evidence | `corpus/deadlock-name-glossary.json` |
| E15 | observed evidence | `corpus/youtube-transcript-corrections.json` |
| E16 | observed evidence | `corpus/youtube-transcript-comparison-AYdnuscRMu8-base.en.json` and `corpus/youtube-transcript-comparison-TpAEQXPmDRw-base.en.json` |
| E17 | observed evidence | `F:/Documents/civilians/contracts/development_contract.md` rev 1.2 digest `blake3:ac4a8497980eeeb4cd2729784f65b8a3853363dd39731a3986c92a2a97ec6c81` |
| E18 | observed evidence | `probes/T-THALIA-0001/lane7-work/transcripts-batch4.jsonl` |
| E19 | observed evidence | `probes/T-THALIA-0001/lane7-work/transcripts-batch5.jsonl` |
| E20 | observed evidence | `probes/T-THALIA-0001/lane7-work/transcripts-batch6.jsonl` |
| E21 | observed evidence | `probes/T-THALIA-0001/lane7-work/transcripts-batch7.jsonl` |

## Result

- Contract: `F:/Documents/civilians/contracts/development_contract.md` rev 1.2 `blake3:ac4a8497980eeeb4cd2729784f65b8a3853363dd39731a3986c92a2a97ec6c81` [E17].
- Batches: seven sequential batches of 20 [E1].
- Uploads transcribed: 140 of 140 [E1].
- Skipped uploads: 0 [E1].
- Transcription errors: 0 [E1].
- Audio hours total: 377.8616 [E1].
- Transcription wall time total: 118.13 minutes [E1].
- Minutes per audio hour: 0.313 [E1].
- Realtime factor: 191.9 times audio speed [E1].
- Download time total: 115.60 minutes [E1].
- Total wall time with download: 233.73 minutes [E1].
- Transcript segments total: 45,952 [E1].
- Transcript characters total after checked glossary corrections: 1,482,187 [E1].
- Checked glossary corrections: 168 across 52 uploads [E1].
- Per-upload rate range: 0.161 to 1.751 minutes per audio hour [E1].
- Model: `tiny.en` on CPU int8 with 16 threads [E1].
- Chunk size: 900 seconds [E1].
- Transcription language: English [E1].

## Batch results

| Batch | Uploads | Audio hours | Transcribe s | Minutes per audio hour | Download s | Total wall s | Segments | Characters | Errors | Skipped |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 53.0279 | 1008.872 | 0.317 | 856.627 | 1865.499 | 6,344 | 207,739 | 0 | 0 |
| 2 | 20 | 32.0632 | 487.569 | 0.253 | 362.836 | 850.405 | 2,682 | 85,820 | 0 | 0 |
| 3 | 20 | 106.1959 | 1845.479 | 0.290 | 2367.298 | 4212.777 | 11,138 | 362,291 | 0 | 0 |
| 4 | 20 | 22.3476 | 384.936 | 0.287 | 327.406 | 712.342 | 2,196 | 70,775 | 0 | 0 |
| 5 | 20 | 86.2156 | 1814.525 | 0.351 | 1791.122 | 3605.647 | 13,588 | 435,280 | 0 | 0 |
| 6 | 20 | 24.9560 | 500.970 | 0.335 | 344.201 | 845.171 | 3,582 | 112,016 | 0 | 0 |
| 7 | 20 | 53.0554 | 1045.481 | 0.328 | 886.749 | 1932.230 | 6,422 | 208,352 | 0 | 0 |
| Total | 140 | 377.8616 | 7087.832 | 0.313 | 6936.239 | 14024.071 | 45,952 | 1,482,187 | 0 | 0 |

Batch 7 ran at 0.328 minutes per audio hour [E1].
Batch 7 transcribed 53.0554 audio hours in 17.42 minutes [E1].
The running total is 140 of 239 no-caption uploads and 377.8616 audio hours [E1].

## Per-batch timing tables

### Batch 1

| Id | Audio | Transcribe s | Minutes per audio hour | Download s | Segments | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `5gvx3CDutJY` | 4:12:20 | 65.923 | 0.261 | 90.010 | 249 | transcribed |
| `KJM1DpsDJXw` | 1:23:22 | 25.461 | 0.305 | 6.624 | 118 | transcribed |
| `ZBmln5XL7N4` | 0:20:30 | 3.644 | 0.178 | 4.173 | 10 | transcribed |
| `Fq7JeqBnpjU` | 0:00:30 | 0.413 | 0.825 | 1.658 | 1 | transcribed |
| `DIj97qBUPvU` | 0:01:21 | 0.276 | 0.204 | 1.735 | 0 | transcribed |
| `ictSu1p42-k` | 0:00:14 | 0.409 | 1.751 | 1.328 | 3 | transcribed |
| `NpuxcJBZdjY` | 3:12:59 | 39.820 | 0.206 | 46.032 | 137 | transcribed |
| `8WFxAPc3WfU` | 0:01:00 | 1.522 | 1.521 | 1.936 | 1 | transcribed |
| `tGfOxGZ17xc` | 0:00:50 | 0.552 | 0.664 | 2.385 | 5 | transcribed |
| `ltwmoJ0k6PA` | 0:00:30 | 0.587 | 1.172 | 1.792 | 5 | transcribed |
| `TpAEQXPmDRw` | 0:50:08 | 18.779 | 0.375 | 12.544 | 147 | transcribed |
| `bM1FLl9_V7A` | 0:00:49 | 0.662 | 0.813 | 1.647 | 8 | transcribed |
| `lHtZ6fTByrs` | 0:45:11 | 47.987 | 1.062 | 7.767 | 433 | transcribed |
| `AYdnuscRMu8` | 3:58:33 | 125.014 | 0.524 | 68.944 | 785 | transcribed |
| `D6jA38XGEGA` | 0:52:25 | 8.431 | 0.161 | 10.970 | 4 | transcribed |
| `1lVgueus0I8` | 4:39:43 | 86.265 | 0.308 | 66.168 | 502 | transcribed |
| `YJZPzvx6a14` | 11:59:52 | 237.879 | 0.330 | 182.587 | 1,778 | transcribed |
| `3ipt-7IC3z4` | 0:23:33 | 4.950 | 0.210 | 10.789 | 25 | transcribed |
| `1Oz0s4v8sK4` | 11:58:05 | 182.906 | 0.255 | 153.696 | 924 | transcribed |
| `0nZ0Ja7hAZ0` | 8:19:46 | 157.392 | 0.315 | 183.842 | 1,209 | transcribed |

### Batch 2

| Id | Audio | Transcribe s | Minutes per audio hour | Download s | Segments | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `8SNcIRlAMqU` | 2:27:29 | 50.178 | 0.340 | 44.269 | 485 | transcribed |
| `AoeEsp60b9M` | 0:36:59 | 10.144 | 0.274 | 7.679 | 78 | transcribed |
| `0dmBmRINl7U` | 0:01:36 | 0.276 | 0.172 | 1.893 | 0 | transcribed |
| `vgk5wA3pdYw` | 1:06:49 | 22.545 | 0.337 | 13.127 | 167 | transcribed |
| `cb8M_3vuxbs` | 0:51:22 | 15.653 | 0.305 | 8.679 | 110 | transcribed |
| `TRjhbiMtClE` | 0:56:04 | 17.597 | 0.314 | 7.813 | 121 | transcribed |
| `4AeZeDig9wo` | 0:46:41 | 11.505 | 0.246 | 12.038 | 54 | transcribed |
| `_KZ4bwQFfh8` | 0:46:41 | 11.382 | 0.244 | 11.535 | 54 | transcribed |
| `HogCSXtU44U` | 0:49:45 | 14.185 | 0.285 | 8.063 | 90 | transcribed |
| `YGAO2x-Ohxg` | 1:36:21 | 22.822 | 0.237 | 19.590 | 93 | transcribed |
| `qRludea08Ko` | 1:00:31 | 14.509 | 0.240 | 14.115 | 93 | transcribed |
| `tcviILzDE8o` | 1:35:33 | 17.631 | 0.185 | 13.436 | 41 | transcribed |
| `rA6a2AUOQes` | 2:04:58 | 31.501 | 0.252 | 20.674 | 185 | transcribed |
| `F3sMW_DGdA0` | 2:23:26 | 28.650 | 0.200 | 25.173 | 97 | transcribed |
| `HvAGLYN4kgw` | 1:56:34 | 27.455 | 0.236 | 20.742 | 109 | transcribed |
| `nlTXzhgnCcU` | 2:31:41 | 29.744 | 0.196 | 32.577 | 68 | transcribed |
| `vC5J1-ZUP3c` | 2:54:42 | 65.886 | 0.377 | 29.591 | 508 | transcribed |
| `a0dfAQj6PEw` | 2:24:04 | 30.925 | 0.215 | 23.853 | 115 | transcribed |
| `_fkLoUApQD8` | 2:30:46 | 37.410 | 0.248 | 22.525 | 183 | transcribed |
| `xraQ6VDVXzY` | 2:41:45 | 27.571 | 0.170 | 25.464 | 31 | transcribed |

### Batch 3

| Id | Audio | Transcribe s | Minutes per audio hour | Download s | Segments | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `JDsbkr6YQKY` | 2:58:32 | 40.576 | 0.227 | 28.523 | 181 | transcribed |
| `hfdikObY_EA` | 3:21:51 | 47.534 | 0.235 | 29.058 | 227 | transcribed |
| `9syx_EIrpIg` | 1:17:49 | 16.233 | 0.209 | 11.501 | 40 | transcribed |
| `jez9gt5_mek` | 4:46:02 | 71.647 | 0.250 | 79.612 | 342 | transcribed |
| `xLdILDe46go` | 2:27:29 | 53.345 | 0.362 | 35.748 | 485 | transcribed |
| `drECYQy_4Hs` | 4:39:40 | 87.663 | 0.313 | 97.221 | 485 | transcribed |
| `AhehCswu_hE` | 2:47:56 | 51.509 | 0.307 | 60.811 | 275 | transcribed |
| `mXut65FT-OY` | 5:16:54 | 81.354 | 0.257 | 101.921 | 511 | transcribed |
| `asotVIhOz1w` | 1:51:10 | 25.397 | 0.228 | 36.498 | 129 | transcribed |
| `tDWQQGj8PmA` | 5:54:14 | 112.734 | 0.318 | 198.760 | 735 | transcribed |
| `LsZC-QKKHk0` | 5:58:27 | 100.893 | 0.281 | 153.384 | 684 | transcribed |
| `vIkbJx3YPa4` | 7:11:38 | 98.182 | 0.227 | 283.645 | 469 | transcribed |
| `2VwnokuNfHo` | 1:50:40 | 30.825 | 0.279 | 20.806 | 153 | transcribed |
| `x3C83El8lb0` | 6:34:31 | 114.772 | 0.291 | 144.260 | 630 | transcribed |
| `Pzq2vd5PyJ4` | 9:20:34 | 171.349 | 0.306 | 300.838 | 1,015 | transcribed |
| `_Dqx4Ufx930` | 8:19:46 | 162.894 | 0.326 | 223.081 | 1,209 | transcribed |
| `jy6pl18T_-4` | 9:46:45 | 161.978 | 0.276 | 164.849 | 1,023 | transcribed |
| `3Dc6Oxowf1Q` | 10:41:46 | 243.781 | 0.380 | 196.988 | 1,934 | transcribed |
| `8h2c7_ihjgo` | 3:41:49 | 59.773 | 0.269 | 72.743 | 240 | transcribed |
| `muC7Z1WCj9w` | 7:24:13 | 113.040 | 0.254 | 127.051 | 371 | transcribed |

### Batch 4

| Id | Audio | Transcribe s | Minutes per audio hour | Download s | Segments | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `DyZEbmbS6tA` | 1:07:55 | 18.787 | 0.277 | 9.780 | 88 | transcribed |
| `9zZE8DQkQEQ` | 0:52:53 | 12.554 | 0.237 | 9.321 | 78 | transcribed |
| `J05vz2QnpCI` | 0:48:12 | 10.152 | 0.211 | 6.323 | 38 | transcribed |
| `kC4LxCVZeIU` | 0:01:00 | 0.505 | 0.504 | 1.722 | 3 | transcribed |
| `eHkcuTj0Rjo` | 1:03:47 | 12.054 | 0.189 | 10.099 | 26 | transcribed |
| `DnSFJidLuqQ` | 0:49:35 | 13.734 | 0.277 | 8.013 | 63 | transcribed |
| `KsgOzI0plcU` | 0:44:28 | 20.190 | 0.454 | 8.552 | 194 | transcribed |
| `-3pBw5cQsQo` | 0:45:43 | 12.556 | 0.275 | 7.162 | 85 | transcribed |
| `r4gUvw6GnaQ` | 0:34:33 | 10.242 | 0.296 | 5.110 | 71 | transcribed |
| `_P4ptvHcw1E` | 0:40:52 | 13.619 | 0.333 | 5.935 | 104 | transcribed |
| `A1krQVLbfg8` | 0:00:35 | 0.462 | 0.790 | 1.627 | 2 | transcribed |
| `jGD5ocW3g-I` | 0:19:24 | 3.947 | 0.203 | 3.822 | 10 | transcribed |
| `-LsZhreRZJs` | 4:27:54 | 62.563 | 0.234 | 66.754 | 290 | transcribed |
| `3fkdeh60FQo` | 0:56:04 | 17.095 | 0.305 | 10.366 | 82 | transcribed |
| `rfW26pRSO34` | 0:00:40 | 0.452 | 0.669 | 1.813 | 1 | transcribed |
| `7ryHFUFd0Io` | 7:18:30 | 143.095 | 0.326 | 145.585 | 844 | transcribed |
| `81G8v-pGXuM` | 0:51:19 | 19.820 | 0.386 | 10.696 | 134 | transcribed |
| `23RaTT6lbps` | 0:00:20 | 0.098 | 0.294 | 1.749 | 0 | transcribed |
| `AnCERM0ziYM` | 0:29:18 | 7.241 | 0.247 | 8.019 | 55 | transcribed |
| `ZNQIp6RJMlI` | 0:27:48 | 5.770 | 0.208 | 4.958 | 28 | transcribed |

### Batch 5

| Id | Audio | Transcribe s | Minutes per audio hour | Download s | Segments | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `kact8tA7tag` | 5:21:45 | 61.541 | 0.191 | 78.721 | 168 | transcribed |
| `1Bis8_nYGLY` | 0:01:00 | 0.624 | 0.622 | 1.620 | 7 | transcribed |
| `F8eO597RvaE` | 0:34:08 | 14.655 | 0.429 | 9.554 | 111 | transcribed |
| `sVAt0oRvM_8` | 5:16:54 | 82.551 | 0.260 | 112.638 | 511 | transcribed |
| `BdVRMLGFoYo` | 10:41:46 | 242.355 | 0.378 | 294.534 | 1,934 | transcribed |
| `-9RRBd2T5p4` | 5:09:52 | 117.312 | 0.379 | 163.334 | 964 | transcribed |
| `T57UUh-Omjc` | 4:18:30 | 123.816 | 0.479 | 67.670 | 1,048 | transcribed |
| `KcllZHy8_Lk` | 10:17:17 | 297.607 | 0.482 | 252.965 | 2,711 | transcribed |
| `_8TeLNNVTME` | 0:34:02 | 12.803 | 0.376 | 10.502 | 75 | transcribed |
| `G5SDCrhTE8M` | 0:37:50 | 17.616 | 0.466 | 8.279 | 134 | transcribed |
| `YuRpVyC1kdo` | 6:09:08 | 151.024 | 0.409 | 109.030 | 1,101 | transcribed |
| `jW2m21Nppw0` | 5:02:55 | 107.345 | 0.354 | 74.625 | 889 | transcribed |
| `wcU6svZDLWs` | 0:03:24 | 1.892 | 0.556 | 1.943 | 4 | transcribed |
| `SxxdVPxUsZ4` | 3:29:31 | 79.016 | 0.377 | 48.750 | 681 | transcribed |
| `PPaENVIzvr0` | 11:59:60 | 248.418 | 0.345 | 246.385 | 1,807 | transcribed |
| `tnSq6ozHDcA` | 9:04:40 | 114.122 | 0.210 | 172.988 | 357 | transcribed |
| `7tX1nUsENHc` | 6:17:27 | 109.587 | 0.290 | 111.576 | 734 | transcribed |
| `dRS2XSUIkAw` | 0:28:56 | 13.018 | 0.450 | 8.837 | 125 | transcribed |
| `ztbhxFU9XDI` | 0:00:30 | 0.421 | 0.840 | 2.780 | 2 | transcribed |
| `r9MJYsWhjbQ` | 0:43:20 | 18.802 | 0.434 | 14.391 | 225 | transcribed |

### Batch 6

| Id | Audio | Transcribe s | Minutes per audio hour | Download s | Segments | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `w_OH0s_w0ho` | 0:00:25 | 0.220 | 0.522 | 1.558 | 0 | transcribed |
| `5l8N4U9t83E` | 0:30:26 | 7.494 | 0.246 | 10.486 | 54 | transcribed |
| `g_yI2ColEJ4` | 0:00:43 | 0.507 | 0.715 | 3.281 | 4 | transcribed |
| `urlNcFKQdG4` | 0:42:58 | 16.865 | 0.393 | 7.715 | 123 | transcribed |
| `1F4EGoWn85E` | 0:33:58 | 9.841 | 0.290 | 10.567 | 69 | transcribed |
| `JIwbvWgIke0` | 0:36:47 | 10.102 | 0.275 | 12.134 | 53 | transcribed |
| `Li2REf4epB8` | 7:04:28 | 168.050 | 0.396 | 103.338 | 1,295 | transcribed |
| `rhEf0xhpRnM` | 0:00:15 | 0.344 | 1.409 | 1.596 | 0 | transcribed |
| `e3HRLt_lYoQ` | 0:00:23 | 0.366 | 0.974 | 1.383 | 1 | transcribed |
| `uIMTmelQlEo` | 0:00:25 | 0.402 | 0.974 | 1.915 | 2 | transcribed |
| `orHP_LgIHJo` | 0:57:55 | 15.265 | 0.264 | 9.938 | 74 | transcribed |
| `_nO5QyZMTQ0` | 8:20:58 | 168.430 | 0.336 | 110.897 | 1,240 | transcribed |
| `wDWbZKjqoPA` | 0:04:37 | 0.995 | 0.216 | 2.135 | 1 | transcribed |
| `CxfqAzb4iSQ` | 0:35:40 | 8.168 | 0.229 | 7.890 | 34 | transcribed |
| `4QvG4ng4lxk` | 0:35:40 | 7.875 | 0.221 | 5.143 | 34 | transcribed |
| `MwK0xnsfhGU` | 0:56:09 | 18.928 | 0.337 | 9.007 | 163 | transcribed |
| `S6IwtyV9wTg` | 2:01:34 | 32.091 | 0.264 | 22.328 | 214 | transcribed |
| `YWzTqpkSRC8` | 0:33:56 | 14.835 | 0.437 | 6.871 | 112 | transcribed |
| `rDqYWmdyZQw` | 0:43:60 | 12.114 | 0.275 | 8.235 | 97 | transcribed |
| `5r95K_fROCA` | 0:36:08 | 8.078 | 0.224 | 7.784 | 12 | transcribed |

### Batch 7

| Id | Audio | Transcribe s | Minutes per audio hour | Download s | Segments | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `UQEPGJkWsg4` | 0:34:33 | 9.913 | 0.287 | 13.521 | 44 | transcribed |
| `D02lDOV52gw` | 1:29:17 | 37.495 | 0.420 | 12.699 | 277 | transcribed |
| `D5oJFk3u1HY` | 1:30:40 | 36.111 | 0.398 | 34.076 | 252 | transcribed |
| `VttM0LgZ1u4` | 1:11:01 | 21.282 | 0.300 | 21.529 | 92 | transcribed |
| `ivxB9wWLQUA` | 1:17:12 | 32.876 | 0.426 | 22.151 | 229 | transcribed |
| `IAwWkxqbi0s` | 1:26:23 | 28.707 | 0.332 | 15.633 | 166 | transcribed |
| `XNfPRmZpKa4` | 1:30:32 | 25.430 | 0.281 | 17.625 | 150 | transcribed |
| `NhKxComRkZw` | 1:36:27 | 20.543 | 0.213 | 29.612 | 90 | transcribed |
| `-Z85Q04_P1w` | 2:15:59 | 50.923 | 0.375 | 26.126 | 413 | transcribed |
| `9MkeBad3AMU` | 2:22:46 | 48.780 | 0.342 | 26.761 | 321 | transcribed |
| `DE2Q4iGu6BU` | 2:07:20 | 40.895 | 0.321 | 30.906 | 301 | transcribed |
| `xafvWSQ_v7k` | 2:06:54 | 32.104 | 0.253 | 32.840 | 171 | transcribed |
| `vamPbbYZecg` | 2:28:18 | 29.402 | 0.198 | 34.602 | 84 | transcribed |
| `oYp1vU2Vy_g` | 3:59:33 | 88.203 | 0.368 | 114.378 | 587 | transcribed |
| `--0c-1vJ7tE` | 3:32:35 | 90.868 | 0.427 | 55.675 | 672 | transcribed |
| `sckjEst5Y7o` | 5:35:19 | 139.711 | 0.417 | 81.396 | 1,072 | transcribed |
| `14gq8Hyu5GM` | 4:21:07 | 73.707 | 0.282 | 92.588 | 326 | transcribed |
| `6J2jEDzUa74` | 4:27:25 | 73.236 | 0.274 | 66.012 | 384 | transcribed |
| `J6UnYlmCqPo` | 3:36:40 | 80.713 | 0.373 | 36.884 | 433 | transcribed |
| `CC6cOH7czKE` | 5:33:22 | 84.582 | 0.254 | 121.735 | 358 | transcribed |

## No-caption duration measurement

- No-caption uploads measured: 239 [E7].
- Missing duration values: 0 [E7].
- Zero duration values: 0 [E7].
- Total audio duration seconds: 2,393,223 [E7].
- Total audio hours: 664.7842 [E7].
- Batch 1 audio hours: 53.0281 [E7].
- Batch 2 audio hours: 32.0631 [E7].
- Batch 3 audio hours: 106.1961 [E7].
- Batch 4 audio hours: 22.3472 [E7].
- Batch 5 audio hours: 86.2153 [E7].
- Batch 6 audio hours: 24.9569 [E7].
- Batch 7 audio hours: 53.0564 [E7].
- Remaining 99 audio hours: 286.9211 [E7].
- Measured rate basis: 140 uploads in batches 1 to 7 [E7].
- Estimated transcription for all 239: 207.83 minutes [E7].
- Estimated transcription hours for all 239: 3.46 hours [E7].
- Estimated download for all 239: 203.39 minutes [E7].
- Estimated total wall for all 239: 411.22 minutes [E7].
- Estimated total wall hours for all 239: 6.85 hours [E7].
- Estimated transcription for remaining 99: 89.70 minutes [E7].
- Estimated total wall for remaining 99: 177.48 minutes [E7].

The 239 no-caption uploads sum to 664.7842 audio hours [E7].
The 140-upload measured rate is 0.3126 transcription minutes per audio hour [E7].
The remaining 99 uploads hold 286.9211 audio hours [E7].

The remaining 99 uploads need about 89.70 transcription minutes [E7].
Their sequential wall estimate is 177.48 minutes, or 2.96 hours [E7].
The all-239 estimate is 207.83 transcription minutes and 411.22 sequential wall minutes [E7].

## base.en comparison

- Test uploads: `AYdnuscRMu8` and `TpAEQXPmDRw` [E11].
- Test audio hours: 4.8113 [E9].
- `tiny.en` transcription time on test: 143.793 seconds [E9].
- `base.en` transcription time on test: 171.435 seconds [E9].
- Extra `base.en` time: 27.642 seconds [E9].
- Extra `base.en` time in minutes: 0.46 [E9].
- `base.en` slowdown: 19.2 percent [E9].
- `tiny.en` rate on test: 0.498 minutes per audio hour [E9].
- `base.en` rate on test: 0.594 minutes per audio hour [E9].

`tiny.en` misreads Lady Geist as "Lady guys", Haze as "Hayes", McGinnis as "McGinnas" and Wrecker as "Racker" [E9].
`base.en` fixes McGinnis but still says "Lady guys" and "record" for Wrecker [E9].
`base.en` uses "Hayes" for Haze 9 times against 2 in `tiny.en` [E9].

Hero-name errors remain in both models on this sample [E9].

The two `base.en` transcripts are separate comparison files labelled `corpus_role` comparison-only [E16].
Neither file sits in `corpus/youtube-transcripts.json` or any corpus row [E16].
`base.en` remains a test and not a corpus model [E9].

## Checked glossary and correction pass

- Glossary schema: `deadlock-coach-name-glossary-1` [E14].
- Checked hero rows: 26 [E14].
- Checked weapon rows: 4 [E14].
- Wrong form rows: 24 [E14].
- `tiny.en` wrong forms count: 18 [E14].
- `base.en` wrong forms count: 6 [E14].
- Corrections applied: 168 across 52 uploads [E15].
- Correction model applied: `tiny.en` [E15].
- Base comparison transcripts corrected: false [E15].
- Single mentions kept unchecked: `Billy` and `Victor` [E15].

The correction pass reads only rows in `corpus/deadlock-name-glossary.json` [E14].
Every correction record names the replaced text and its glossary row [E15].
No correction guesses a name outside the checked glossary [E14].

| Model | Wrong form | Correct name | Glossary row | Observed count |
| --- | --- | --- | --- | --- |
| `tiny.en` | `Hayes` | `Haze` | `hero-haze` | 63 |
| `base.en` | `Hayes` | `Haze` | `hero-haze` | 9 |
| `tiny.en` | `Hazel` | `Haze` | `hero-haze` | 13 |
| `tiny.en` | `Hazer` | `Haze` | `hero-haze` | 2 |
| `tiny.en` | `Holiday` | `Holliday` | `hero-holliday` | 20 |
| `base.en` | `holiday` | `Holliday` | `hero-holliday` | 1 |
| `tiny.en` | `Calvin` | `Kelvin` | `hero-kelvin` | 25 |
| `tiny.en` | `Lady guys` | `Lady Geist` | `hero-lady-geist` | 1 |
| `base.en` | `Lady guys` | `Lady Geist` | `hero-lady-geist` | 1 |
| `tiny.en` | `McGinnas` | `McGinnis` | `hero-mcginnis` | 3 |
| `tiny.en` | `McGinnish` | `McGinnis` | `hero-mcginnis` | 1 |
| `tiny.en` | `Maurice and Krill` | `Mo and Krill` | `hero-mo-and-krill` | 3 |
| `tiny.en` | `Shiver` | `Shiv` | `hero-shiv` | 6 |
| `tiny.en` | `Shiven` | `Shiv` | `hero-shiv` | 1 |
| `tiny.en` | `Racker` | `Wrecker` | `hero-wrecker` | 1 |
| `base.en` | `record` | `Wrecker` | `hero-wrecker` | 2 |
| `tiny.en` | `soul rebirth` | `Soul Rebirth` | `weapon-soul-rebirth` | 1 |
| `tiny.en` | `ricochet` | `Ricochet` | `weapon-ricochet` | 17 |
| `base.en` | `ricochet` | `Ricochet` | `weapon-ricochet` | 2 |
| `tiny.en` | `frostburn` | `Frostburn` | `weapon-frostburn` | 1 |
| `base.en` | `frostburn` | `Frostburn` | `weapon-frostburn` | 1 |
| `tiny.en` | `siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` | 7 |
| `tiny.en` | `Syphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` | 1 |
| `tiny.en` | `Siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` | 2 |

| Upload | Model | Segment | Replaced | Replacement | Glossary row |
| --- | --- | --- | --- | --- | --- |
| `TpAEQXPmDRw` | `tiny.en` | 2 | `Racker` | `Wrecker` | `hero-wrecker` |
| `TpAEQXPmDRw` | `tiny.en` | 99 | `soul rebirth` | `Soul Rebirth` | `weapon-soul-rebirth` |
| `AYdnuscRMu8` | `tiny.en` | 8 | `Hayes` | `Haze` | `hero-haze` |
| `AYdnuscRMu8` | `tiny.en` | 10 | `Hayes` | `Haze` | `hero-haze` |
| `AYdnuscRMu8` | `tiny.en` | 80 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `AYdnuscRMu8` | `tiny.en` | 85 | `McGinnas` | `McGinnis` | `hero-mcginnis` |
| `AYdnuscRMu8` | `tiny.en` | 112 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `AYdnuscRMu8` | `tiny.en` | 170 | `Lady guys` | `Lady Geist` | `hero-lady-geist` |
| `AYdnuscRMu8` | `tiny.en` | 422 | `Hazel` | `Haze` | `hero-haze` |
| `AYdnuscRMu8` | `tiny.en` | 686 | `frostburn` | `Frostburn` | `weapon-frostburn` |
| `YJZPzvx6a14` | `tiny.en` | 1349 | `Hayes` | `Haze` | `hero-haze` |
| `YJZPzvx6a14` | `tiny.en` | 1574 | `Maurice and Krill` | `Mo and Krill` | `hero-mo-and-krill` |
| `0nZ0Ja7hAZ0` | `tiny.en` | 16 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `0nZ0Ja7hAZ0` | `tiny.en` | 98 | `Shiver` | `Shiv` | `hero-shiv` |
| `0nZ0Ja7hAZ0` | `tiny.en` | 176 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `0nZ0Ja7hAZ0` | `tiny.en` | 896 | `Hayes` | `Haze` | `hero-haze` |
| `cb8M_3vuxbs` | `tiny.en` | 15 | `Hayes` | `Haze` | `hero-haze` |
| `vC5J1-ZUP3c` | `tiny.en` | 151 | `Maurice and Krill` | `Mo and Krill` | `hero-mo-and-krill` |
| `_fkLoUApQD8` | `tiny.en` | 118 | `Shiver` | `Shiv` | `hero-shiv` |
| `_fkLoUApQD8` | `tiny.en` | 121 | `Shiver` | `Shiv` | `hero-shiv` |
| `drECYQy_4Hs` | `tiny.en` | 97 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `drECYQy_4Hs` | `tiny.en` | 99 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `mXut65FT-OY` | `tiny.en` | 149 | `Hayes` | `Haze` | `hero-haze` |
| `tDWQQGj8PmA` | `tiny.en` | 268 | `Hayes` | `Haze` | `hero-haze` |
| `LsZC-QKKHk0` | `tiny.en` | 0 | `Hayes` | `Haze` | `hero-haze` |
| `LsZC-QKKHk0` | `tiny.en` | 1 | `Hayes` | `Haze` | `hero-haze` |
| `LsZC-QKKHk0` | `tiny.en` | 342 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `2VwnokuNfHo` | `tiny.en` | 1 | `Hayes` | `Haze` | `hero-haze` |
| `x3C83El8lb0` | `tiny.en` | 601 | `Hazel` | `Haze` | `hero-haze` |
| `Pzq2vd5PyJ4` | `tiny.en` | 386 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `Pzq2vd5PyJ4` | `tiny.en` | 393 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `Pzq2vd5PyJ4` | `tiny.en` | 672 | `Hazer` | `Haze` | `hero-haze` |
| `_Dqx4Ufx930` | `tiny.en` | 16 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `_Dqx4Ufx930` | `tiny.en` | 98 | `Shiver` | `Shiv` | `hero-shiv` |
| `_Dqx4Ufx930` | `tiny.en` | 176 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `_Dqx4Ufx930` | `tiny.en` | 896 | `Hayes` | `Haze` | `hero-haze` |
| `jy6pl18T_-4` | `tiny.en` | 954 | `Hayes` | `Haze` | `hero-haze` |
| `3Dc6Oxowf1Q` | `tiny.en` | 611 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `3Dc6Oxowf1Q` | `tiny.en` | 1471 | `Hayes` | `Haze` | `hero-haze` |
| `3Dc6Oxowf1Q` | `tiny.en` | 1577 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `8h2c7_ihjgo` | `tiny.en` | 82 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `8h2c7_ihjgo` | `tiny.en` | 124 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `muC7Z1WCj9w` | `tiny.en` | 240 | `Hayes` | `Haze` | `hero-haze` |
| `muC7Z1WCj9w` | `tiny.en` | 271 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `muC7Z1WCj9w` | `tiny.en` | 284 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `muC7Z1WCj9w` | `tiny.en` | 355 | `Hayes` | `Haze` | `hero-haze` |
| `_P4ptvHcw1E` | `tiny.en` | 29 | `McGinnish` | `McGinnis` | `hero-mcginnis` |
| `_P4ptvHcw1E` | `tiny.en` | 78 | `Holiday` | `Holliday` | `hero-holliday` |
| `7ryHFUFd0Io` | `tiny.en` | 839 | `Hayes` | `Haze` | `hero-haze` |
| `sVAt0oRvM_8` | `tiny.en` | 149 | `Hayes` | `Haze` | `hero-haze` |
| `BdVRMLGFoYo` | `tiny.en` | 611 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `BdVRMLGFoYo` | `tiny.en` | 1471 | `Hayes` | `Haze` | `hero-haze` |
| `BdVRMLGFoYo` | `tiny.en` | 1577 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `-9RRBd2T5p4` | `tiny.en` | 140 | `Hayes` | `Haze` | `hero-haze` |
| `-9RRBd2T5p4` | `tiny.en` | 424 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `-9RRBd2T5p4` | `tiny.en` | 895 | `Hayes` | `Haze` | `hero-haze` |
| `T57UUh-Omjc` | `tiny.en` | 75 | `Holiday` | `Holliday` | `hero-holliday` |
| `T57UUh-Omjc` | `tiny.en` | 76 | `Holiday` | `Holliday` | `hero-holliday` |
| `T57UUh-Omjc` | `tiny.en` | 93 | `Holiday` | `Holliday` | `hero-holliday` |
| `T57UUh-Omjc` | `tiny.en` | 347 | `McGinnas` | `McGinnis` | `hero-mcginnis` |
| `T57UUh-Omjc` | `tiny.en` | 353 | `McGinnas` | `McGinnis` | `hero-mcginnis` |
| `T57UUh-Omjc` | `tiny.en` | 647 | `Hayes` | `Haze` | `hero-haze` |
| `T57UUh-Omjc` | `tiny.en` | 655 | `Hazel` | `Haze` | `hero-haze` |
| `KcllZHy8_Lk` | `tiny.en` | 710 | `Shiver` | `Shiv` | `hero-shiv` |
| `KcllZHy8_Lk` | `tiny.en` | 783 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `KcllZHy8_Lk` | `tiny.en` | 1154 | `Hayes` | `Haze` | `hero-haze` |
| `KcllZHy8_Lk` | `tiny.en` | 1157 | `Hayes` | `Haze` | `hero-haze` |
| `KcllZHy8_Lk` | `tiny.en` | 1159 | `Hayes` | `Haze` | `hero-haze` |
| `KcllZHy8_Lk` | `tiny.en` | 1212 | `Hayes` | `Haze` | `hero-haze` |
| `KcllZHy8_Lk` | `tiny.en` | 1440 | `Holiday` | `Holliday` | `hero-holliday` |
| `KcllZHy8_Lk` | `tiny.en` | 2026 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `KcllZHy8_Lk` | `tiny.en` | 2210 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `KcllZHy8_Lk` | `tiny.en` | 2316 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `KcllZHy8_Lk` | `tiny.en` | 2334 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `KcllZHy8_Lk` | `tiny.en` | 2421 | `Holiday` | `Holliday` | `hero-holliday` |
| `KcllZHy8_Lk` | `tiny.en` | 2423 | `Holiday` | `Holliday` | `hero-holliday` |
| `KcllZHy8_Lk` | `tiny.en` | 2629 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `_8TeLNNVTME` | `tiny.en` | 68 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `YuRpVyC1kdo` | `tiny.en` | 122 | `Hayes` | `Haze` | `hero-haze` |
| `YuRpVyC1kdo` | `tiny.en` | 131 | `Hayes` | `Haze` | `hero-haze` |
| `YuRpVyC1kdo` | `tiny.en` | 241 | `Hayes` | `Haze` | `hero-haze` |
| `YuRpVyC1kdo` | `tiny.en` | 246 | `Hayes` | `Haze` | `hero-haze` |
| `YuRpVyC1kdo` | `tiny.en` | 247 | `Hayes` | `Haze` | `hero-haze` |
| `YuRpVyC1kdo` | `tiny.en` | 451 | `Hayes` | `Haze` | `hero-haze` |
| `YuRpVyC1kdo` | `tiny.en` | 517 | `Hayes` | `Haze` | `hero-haze` |
| `YuRpVyC1kdo` | `tiny.en` | 893 | `Holiday` | `Holliday` | `hero-holliday` |
| `jW2m21Nppw0` | `tiny.en` | 240 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `jW2m21Nppw0` | `tiny.en` | 712 | `Hayes` | `Haze` | `hero-haze` |
| `SxxdVPxUsZ4` | `tiny.en` | 10 | `Hayes` | `Haze` | `hero-haze` |
| `SxxdVPxUsZ4` | `tiny.en` | 11 | `Hayes` | `Haze` | `hero-haze` |
| `SxxdVPxUsZ4` | `tiny.en` | 255 | `Holiday` | `Holliday` | `hero-holliday` |
| `PPaENVIzvr0` | `tiny.en` | 76 | `Hayes` | `Haze` | `hero-haze` |
| `PPaENVIzvr0` | `tiny.en` | 220 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `PPaENVIzvr0` | `tiny.en` | 235 | `Hazel` | `Haze` | `hero-haze` |
| `PPaENVIzvr0` | `tiny.en` | 557 | `Hayes` | `Haze` | `hero-haze` |
| `tnSq6ozHDcA` | `tiny.en` | 253 | `Holiday` | `Holliday` | `hero-holliday` |
| `tnSq6ozHDcA` | `tiny.en` | 266 | `Holiday` | `Holliday` | `hero-holliday` |
| `tnSq6ozHDcA` | `tiny.en` | 343 | `Holiday` | `Holliday` | `hero-holliday` |
| `7tX1nUsENHc` | `tiny.en` | 351 | `Hayes` | `Haze` | `hero-haze` |
| `7tX1nUsENHc` | `tiny.en` | 647 | `Hayes` | `Haze` | `hero-haze` |
| `r9MJYsWhjbQ` | `tiny.en` | 27 | `Hayes` | `Haze` | `hero-haze` |
| `urlNcFKQdG4` | `tiny.en` | 100 | `Hazel` | `Haze` | `hero-haze` |
| `urlNcFKQdG4` | `tiny.en` | 103 | `Hazel` | `Haze` | `hero-haze` |
| `1F4EGoWn85E` | `tiny.en` | 15 | `Holiday` | `Holliday` | `hero-holliday` |
| `1F4EGoWn85E` | `tiny.en` | 62 | `Syphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `1F4EGoWn85E` | `tiny.en` | 62 | `Hayes` | `Haze` | `hero-haze` |
| `Li2REf4epB8` | `tiny.en` | 361 | `Hazel` | `Haze` | `hero-haze` |
| `Li2REf4epB8` | `tiny.en` | 362 | `Hazel` | `Haze` | `hero-haze` |
| `Li2REf4epB8` | `tiny.en` | 627 | `Hayes` | `Haze` | `hero-haze` |
| `Li2REf4epB8` | `tiny.en` | 944 | `Holiday` | `Holliday` | `hero-holliday` |
| `Li2REf4epB8` | `tiny.en` | 1101 | `Hayes` | `Haze` | `hero-haze` |
| `Li2REf4epB8` | `tiny.en` | 1104 | `Hayes` | `Haze` | `hero-haze` |
| `Li2REf4epB8` | `tiny.en` | 1124 | `Holiday` | `Holliday` | `hero-holliday` |
| `Li2REf4epB8` | `tiny.en` | 1176 | `siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `Li2REf4epB8` | `tiny.en` | 1176 | `Siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `Li2REf4epB8` | `tiny.en` | 1178 | `siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `Li2REf4epB8` | `tiny.en` | 1179 | `siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `Li2REf4epB8` | `tiny.en` | 1180 | `siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `Li2REf4epB8` | `tiny.en` | 1198 | `Hayes` | `Haze` | `hero-haze` |
| `Li2REf4epB8` | `tiny.en` | 1232 | `Holiday` | `Holliday` | `hero-holliday` |
| `Li2REf4epB8` | `tiny.en` | 1248 | `Holiday` | `Holliday` | `hero-holliday` |
| `Li2REf4epB8` | `tiny.en` | 1280 | `siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `orHP_LgIHJo` | `tiny.en` | 22 | `Maurice and Krill` | `Mo and Krill` | `hero-mo-and-krill` |
| `orHP_LgIHJo` | `tiny.en` | 36 | `Hazel` | `Haze` | `hero-haze` |
| `orHP_LgIHJo` | `tiny.en` | 37 | `Hazel` | `Haze` | `hero-haze` |
| `_nO5QyZMTQ0` | `tiny.en` | 20 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `_nO5QyZMTQ0` | `tiny.en` | 49 | `Siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `_nO5QyZMTQ0` | `tiny.en` | 51 | `siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `_nO5QyZMTQ0` | `tiny.en` | 217 | `Hayes` | `Haze` | `hero-haze` |
| `_nO5QyZMTQ0` | `tiny.en` | 249 | `Hazel` | `Haze` | `hero-haze` |
| `_nO5QyZMTQ0` | `tiny.en` | 316 | `Hayes` | `Haze` | `hero-haze` |
| `_nO5QyZMTQ0` | `tiny.en` | 386 | `Hazel` | `Haze` | `hero-haze` |
| `_nO5QyZMTQ0` | `tiny.en` | 387 | `Hayes` | `Haze` | `hero-haze` |
| `YWzTqpkSRC8` | `tiny.en` | 27 | `Hayes` | `Haze` | `hero-haze` |
| `YWzTqpkSRC8` | `tiny.en` | 33 | `Hayes` | `Haze` | `hero-haze` |
| `YWzTqpkSRC8` | `tiny.en` | 34 | `Hayes` | `Haze` | `hero-haze` |
| `D02lDOV52gw` | `tiny.en` | 140 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `D02lDOV52gw` | `tiny.en` | 207 | `Shiven` | `Shiv` | `hero-shiv` |
| `ivxB9wWLQUA` | `tiny.en` | 79 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `ivxB9wWLQUA` | `tiny.en` | 79 | `Hayes` | `Haze` | `hero-haze` |
| `ivxB9wWLQUA` | `tiny.en` | 107 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `XNfPRmZpKa4` | `tiny.en` | 69 | `Hayes` | `Haze` | `hero-haze` |
| `-Z85Q04_P1w` | `tiny.en` | 224 | `Holiday` | `Holliday` | `hero-holliday` |
| `-Z85Q04_P1w` | `tiny.en` | 363 | `siphon bullets` | `Siphon Bullets` | `weapon-siphon-bullets` |
| `9MkeBad3AMU` | `tiny.en` | 238 | `Hayes` | `Haze` | `hero-haze` |
| `DE2Q4iGu6BU` | `tiny.en` | 83 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `DE2Q4iGu6BU` | `tiny.en` | 94 | `Shiver` | `Shiv` | `hero-shiv` |
| `DE2Q4iGu6BU` | `tiny.en` | 116 | `Holiday` | `Holliday` | `hero-holliday` |
| `DE2Q4iGu6BU` | `tiny.en` | 131 | `Holiday` | `Holliday` | `hero-holliday` |
| `oYp1vU2Vy_g` | `tiny.en` | 354 | `Hayes` | `Haze` | `hero-haze` |
| `oYp1vU2Vy_g` | `tiny.en` | 359 | `Hayes` | `Haze` | `hero-haze` |
| `sckjEst5Y7o` | `tiny.en` | 215 | `Hayes` | `Haze` | `hero-haze` |
| `sckjEst5Y7o` | `tiny.en` | 216 | `Hayes` | `Haze` | `hero-haze` |
| `sckjEst5Y7o` | `tiny.en` | 218 | `Hayes` | `Haze` | `hero-haze` |
| `sckjEst5Y7o` | `tiny.en` | 239 | `Hayes` | `Haze` | `hero-haze` |
| `sckjEst5Y7o` | `tiny.en` | 240 | `Hayes` | `Haze` | `hero-haze` |
| `sckjEst5Y7o` | `tiny.en` | 335 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `sckjEst5Y7o` | `tiny.en` | 521 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `14gq8Hyu5GM` | `tiny.en` | 90 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `14gq8Hyu5GM` | `tiny.en` | 212 | `Calvin` | `Kelvin` | `hero-kelvin` |
| `6J2jEDzUa74` | `tiny.en` | 295 | `Hazel` | `Haze` | `hero-haze` |
| `6J2jEDzUa74` | `tiny.en` | 345 | `Hayes` | `Haze` | `hero-haze` |
| `J6UnYlmCqPo` | `tiny.en` | 68 | `Hayes` | `Haze` | `hero-haze` |
| `J6UnYlmCqPo` | `tiny.en` | 69 | `Hazer` | `Haze` | `hero-haze` |
| `CC6cOH7czKE` | `tiny.en` | 35 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `CC6cOH7czKE` | `tiny.en` | 36 | `ricochet` | `Ricochet` | `weapon-ricochet` |

## Skip rule

I check caption tracks before download and after download for each upload [E4].

I skip an upload if a manual or automatic language track appears [E4].
I record status `skipped` for that upload [E4].
Skipped count for batches 1 to 7: 0 [E1].

No upload triggered the skip rule in batches 1 to 7 [E1].

## Method

I selected the 140 earliest Deadlock uploads with `caption_status` `no-captions` from `corpus/youtube-captions.json` [E2].
I split them into seven sequential batches of 20 [E1].
I downloaded audio one video at a time with yt-dlp 2026.12.12 and a visitor token [E4].

I decoded audio with ffmpeg 8.1.1 to 16 kHz mono PCM in 900-second chunks [E4].
I transcribed with local faster-whisper 1.2.1 and the `tiny.en` model on CPU int8 with 16 threads [E1].
I used the VAD filter with a 500 ms silence threshold and beam size 1 [E4].

I measured all 239 no-caption durations from `youtube-index.json` `duration_seconds` [E10].
I ran `base.en` on two batch 1 uploads with the same chunk size and settings [E12].
I built the checked glossary from observed corpus and comparison terms [E14].

I applied only checked glossary wrong forms for `tiny.en` to the corpus rows [E15].
I kept each replaced string in the correction log [E15].
I deleted each audio file after transcription and stored time-segment transcripts only [E4].

## Limits

The 140 transcriptions cover 377.8616 of 664.7842 no-caption audio hours [E7].
The remaining 99 no-caption uploads stay unrun until Buffy confirms the next slice [E7].
The estimate uses the measured 140-upload rate and carries download variance [E7].

The 2-upload `base.en` test is a small check, not a survey [E9].
`base.en` remains wrong on some hero names in this sample [E9].
The glossary covers checked names observed in this sample only [E14].

VAD skipped non-speech audio, so segment counts cover detected speech only [E4].
No paid services or paid model calls ran [E4].

## Prose gate

The family prose gate ran on the lane report [E5].
The gate state is pass [E5].
Findings count: 0 [E5].
