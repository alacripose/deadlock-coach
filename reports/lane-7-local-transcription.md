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

## Result

- Batches: three sequential batches of 20 [E1].
- Uploads transcribed: 60 of 60 [E1].
- Skipped uploads: 0 [E1].
- Transcription errors: 0 [E1].
- Audio hours total: 191.2870 [E1].
- Transcription wall time total: 55.70 minutes [E1].
- Minutes per audio hour: 0.291 [E1].
- Realtime factor: 206.1 times audio speed [E1].
- Download time total: 59.78 minutes [E1].
- Total wall time with download: 115.48 minutes [E1].
- Transcript segments total: 20,164 [E1].
- Transcript characters total after checked glossary corrections: 655,837 [E1].
- Checked glossary corrections: 30 across 15 uploads [E1].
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
| Total | 60 | 191.2870 | 3341.920 | 0.291 | 3586.761 | 6928.681 | 20,164 | 655,837 | 0 | 0 |

Batch 3 ran at 0.290 minutes per audio hour [E1].
Batch 3 transcribed 106.1959 audio hours in 30.76 minutes [E1].
The running total is 60 of 239 no-caption uploads and 191.2870 audio hours [E1].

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

## No-caption duration measurement

- No-caption uploads measured: 239 [E7].
- Missing duration values: 0 [E7].
- Zero duration values: 0 [E7].
- Total audio duration seconds: 2,393,223 [E7].
- Total audio hours: 664.7842 [E7].
- Batch 1 audio hours: 53.0281 [E7].
- Batch 2 audio hours: 32.0631 [E7].
- Batch 3 audio hours: 106.1961 [E7].
- Remaining 179 audio hours: 473.4969 [E7].
- Measured rate basis: 60 uploads in batches 1, 2 and 3 [E7].
- Estimated transcription for all 239: 193.57 minutes [E7].
- Estimated transcription hours for all 239: 3.23 hours [E7].
- Estimated download for all 239: 207.75 minutes [E7].
- Estimated total wall for all 239: 401.32 minutes [E7].
- Estimated total wall hours for all 239: 6.69 hours [E7].
- Estimated transcription for remaining 179: 137.87 minutes [E7].
- Estimated total wall for remaining 179: 285.85 minutes [E7].

The 239 no-caption uploads sum to 664.7842 audio hours [E7].
The 60-upload measured rate is 0.2912 transcription minutes per audio hour [E7].
The remaining 179 uploads hold 473.4969 audio hours [E7].

The remaining 179 uploads need about 137.87 transcription minutes [E7].
Their sequential wall estimate is 285.85 minutes, or 4.76 hours [E7].
The all-239 estimate is 193.57 transcription minutes and 401.32 sequential wall minutes [E7].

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
- Checked hero rows: 16 [E14].
- Checked weapon rows: 3 [E14].
- Wrong form rows: 12 [E14].
- `tiny.en` wrong forms count: 7 [E14].
- `base.en` wrong forms count: 5 [E14].
- Corrections applied: 30 across 15 uploads [E15].
- Correction model applied: `tiny.en` [E15].
- Base comparison transcripts corrected: false [E15].

The correction pass reads only rows in `corpus/deadlock-name-glossary.json` [E14].
Every correction record names the replaced text and its glossary row [E15].
No correction guesses a name outside the checked glossary [E14].

| Model | Wrong form | Correct name | Glossary row | Observed count |
| --- | --- | --- | --- | --- |
| `tiny.en` | `Hayes` | `Haze` | `hero-haze` | 15 |
| `base.en` | `Hayes` | `Haze` | `hero-haze` | 9 |
| `tiny.en` | `Lady guys` | `Lady Geist` | `hero-lady-geist` | 1 |
| `base.en` | `Lady guys` | `Lady Geist` | `hero-lady-geist` | 1 |
| `tiny.en` | `McGinnas` | `McGinnis` | `hero-mcginnis` | 1 |
| `tiny.en` | `Racker` | `Wrecker` | `hero-wrecker` | 1 |
| `base.en` | `record` | `Wrecker` | `hero-wrecker` | 2 |
| `tiny.en` | `soul rebirth` | `Soul Rebirth` | `weapon-soul-rebirth` | 1 |
| `tiny.en` | `ricochet` | `Ricochet` | `weapon-ricochet` | 10 |
| `base.en` | `ricochet` | `Ricochet` | `weapon-ricochet` | 2 |
| `tiny.en` | `frostburn` | `Frostburn` | `weapon-frostburn` | 1 |
| `base.en` | `frostburn` | `Frostburn` | `weapon-frostburn` | 1 |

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
| `AYdnuscRMu8` | `tiny.en` | 686 | `frostburn` | `Frostburn` | `weapon-frostburn` |
| `YJZPzvx6a14` | `tiny.en` | 1349 | `Hayes` | `Haze` | `hero-haze` |
| `0nZ0Ja7hAZ0` | `tiny.en` | 896 | `Hayes` | `Haze` | `hero-haze` |
| `cb8M_3vuxbs` | `tiny.en` | 15 | `Hayes` | `Haze` | `hero-haze` |
| `mXut65FT-OY` | `tiny.en` | 149 | `Hayes` | `Haze` | `hero-haze` |
| `tDWQQGj8PmA` | `tiny.en` | 268 | `Hayes` | `Haze` | `hero-haze` |
| `LsZC-QKKHk0` | `tiny.en` | 0 | `Hayes` | `Haze` | `hero-haze` |
| `LsZC-QKKHk0` | `tiny.en` | 1 | `Hayes` | `Haze` | `hero-haze` |
| `LsZC-QKKHk0` | `tiny.en` | 342 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `2VwnokuNfHo` | `tiny.en` | 1 | `Hayes` | `Haze` | `hero-haze` |
| `Pzq2vd5PyJ4` | `tiny.en` | 386 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `Pzq2vd5PyJ4` | `tiny.en` | 393 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `_Dqx4Ufx930` | `tiny.en` | 896 | `Hayes` | `Haze` | `hero-haze` |
| `jy6pl18T_-4` | `tiny.en` | 954 | `Hayes` | `Haze` | `hero-haze` |
| `3Dc6Oxowf1Q` | `tiny.en` | 1471 | `Hayes` | `Haze` | `hero-haze` |
| `3Dc6Oxowf1Q` | `tiny.en` | 1577 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `8h2c7_ihjgo` | `tiny.en` | 82 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `8h2c7_ihjgo` | `tiny.en` | 124 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `muC7Z1WCj9w` | `tiny.en` | 240 | `Hayes` | `Haze` | `hero-haze` |
| `muC7Z1WCj9w` | `tiny.en` | 271 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `muC7Z1WCj9w` | `tiny.en` | 284 | `ricochet` | `Ricochet` | `weapon-ricochet` |
| `muC7Z1WCj9w` | `tiny.en` | 355 | `Hayes` | `Haze` | `hero-haze` |

## Skip rule

I check caption tracks before download and after download for each upload [E4].

I skip an upload if a manual or automatic language track appears [E4].
I record status `skipped` for that upload [E4].
Skipped count for batches 1 to 3: 0 [E1].

No upload triggered the skip rule in batches 1 to 3 [E1].

## Method

I selected the 60 earliest Deadlock uploads with `caption_status` `no-captions` from `corpus/youtube-captions.json` [E2].
I split them into three sequential batches of 20 [E1].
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

The 60 transcriptions cover 191.2870 of 664.7842 no-caption audio hours [E7].
The remaining 179 no-caption uploads stay unrun until Buffy confirms the next slice [E7].
The estimate uses the measured 60-upload rate and carries download variance [E7].

The 2-upload `base.en` test is a small check, not a survey [E9].
`base.en` remains wrong on some hero names in this sample [E9].
The glossary covers checked names observed in this sample only [E14].

VAD skipped non-speech audio, so segment counts cover detected speech only [E4].
No paid services or paid model calls ran [E4].

## Prose gate

The family prose gate ran on the lane report [E5].
The gate state is pass [E5].
Findings count: 0 [E5].
