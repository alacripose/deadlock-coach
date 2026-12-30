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

## Result

- Batches: two sequential batches of 20 [E1].
- Uploads transcribed: 40 of 40 [E1].
- Transcription errors: 0 [E1].
- Audio hours total: 85.0911 [E1].
- Transcription wall time total: 24.94 minutes [E1].
- Minutes per audio hour: 0.293 [E1].
- Realtime factor: 204.7 times audio speed [E1].
- Download time total: 20.32 minutes [E1].
- Total wall time with download: 45.27 minutes [E1].
- Transcript segments total: 9,026 [E1].
- Transcript characters total: 293,559 [E1].
- Per-upload rate range: 0.161 to 1.751 minutes per audio hour [E1].
- Model: `tiny.en` on CPU int8 with 16 threads [E1].
- Chunk size: 900 seconds [E1].
- Transcription language: English [E1].

## Batch results

- Batch 1: earliest 20 no-caption uploads [E1].
- Batch 1 audio hours: 53.0279 [E1].
- Batch 1 transcription time: 16.81 minutes [E1].
- Batch 1 rate: 0.317 minutes per audio hour [E1].
- Batch 1 download time: 14.28 minutes [E1].
- Batch 1 total wall time with download: 31.09 minutes [E1].
- Batch 1 segments: 6,344 [E1].
- Batch 1 characters: 207,739 [E1].
- Batch 2: next 20 no-caption uploads [E1].
- Batch 2 audio hours: 32.0632 [E1].
- Batch 2 transcription time: 8.13 minutes [E1].
- Batch 2 rate: 0.253 minutes per audio hour [E1].
- Batch 2 download time: 6.05 minutes [E1].
- Batch 2 total wall time with download: 14.17 minutes [E1].
- Batch 2 segments: 2,682 [E1].
- Batch 2 characters: 85,820 [E1].
- Batch 2 errors: 0 [E8].

Batch 1 and batch 2 each finished 20 of 20 uploads with zero errors [E1].
Batch 2 ran faster at 0.253 minutes per audio hour than batch 1 at 0.317 [E1].
The combined 40-upload rate is 0.293 minutes per audio hour [E1].

## No-caption duration measurement

- No-caption uploads measured: 239 [E7].
- Missing duration values: 0 [E7].
- Zero duration values: 0 [E7].
- Total audio duration seconds: 2,393,223 [E7].
- Total audio hours: 664.7842 [E7].
- Batch 1 audio hours: 53.0281 [E7].
- Batch 2 audio hours: 32.0631 [E7].
- Remaining 199 audio hours: 579.6931 [E7].
- Measured rate basis: 40 uploads in batches 1 and 2 [E7].
- Estimated transcription for all 239: 194.85 minutes [E7].
- Estimated transcription hours for all 239: 3.25 hours [E7].
- Estimated download for all 239: 158.79 minutes [E7].
- Estimated total wall for all 239: 353.64 minutes [E7].
- Estimated total wall hours for all 239: 5.89 hours [E7].
- Estimated transcription for remaining 199: 169.91 minutes [E7].
- Estimated total wall for remaining 199: 308.37 minutes [E7].

The 239 no-caption uploads sum to 664.7842 audio hours [E7].
The combined measured rate is 0.2931 minutes per audio hour [E7].
At that rate, all 239 uploads need about 194.85 transcription minutes, or 3.25 hours [E7].

One-at-a-time downloads add 158.79 estimated minutes [E7].
The full sequential wall estimate is 353.64 minutes, or 5.89 hours [E7].
The remaining 199 uploads hold 579.6931 audio hours [E7].

The remaining 199 uploads need about 169.91 transcription minutes [E7].
Their sequential wall estimate is 308.37 minutes, or 5.14 hours [E7].
This estimate covers the rest before those uploads run [E7].

## Per-upload timing

| Batch | Id | Audio | Transcribe s | Minutes per audio hour | Download s | Segments | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `5gvx3CDutJY` | 4:12:20 | 65.923 | 0.261 | 90.010 | 249 | transcribed |
| 1 | `KJM1DpsDJXw` | 1:23:22 | 25.461 | 0.305 | 6.624 | 118 | transcribed |
| 1 | `ZBmln5XL7N4` | 0:20:30 | 3.644 | 0.178 | 4.173 | 10 | transcribed |
| 1 | `Fq7JeqBnpjU` | 0:00:30 | 0.413 | 0.825 | 1.658 | 1 | transcribed |
| 1 | `DIj97qBUPvU` | 0:01:21 | 0.276 | 0.204 | 1.735 | 0 | transcribed |
| 1 | `ictSu1p42-k` | 0:00:14 | 0.409 | 1.751 | 1.328 | 3 | transcribed |
| 1 | `NpuxcJBZdjY` | 3:12:59 | 39.820 | 0.206 | 46.032 | 137 | transcribed |
| 1 | `8WFxAPc3WfU` | 0:01:00 | 1.522 | 1.521 | 1.936 | 1 | transcribed |
| 1 | `tGfOxGZ17xc` | 0:00:50 | 0.552 | 0.664 | 2.385 | 5 | transcribed |
| 1 | `ltwmoJ0k6PA` | 0:00:30 | 0.587 | 1.172 | 1.792 | 5 | transcribed |
| 1 | `TpAEQXPmDRw` | 0:50:08 | 18.779 | 0.375 | 12.544 | 147 | transcribed |
| 1 | `bM1FLl9_V7A` | 0:00:49 | 0.662 | 0.813 | 1.647 | 8 | transcribed |
| 1 | `lHtZ6fTByrs` | 0:45:11 | 47.987 | 1.062 | 7.767 | 433 | transcribed |
| 1 | `AYdnuscRMu8` | 3:58:33 | 125.014 | 0.524 | 68.944 | 785 | transcribed |
| 1 | `D6jA38XGEGA` | 0:52:25 | 8.431 | 0.161 | 10.970 | 4 | transcribed |
| 1 | `1lVgueus0I8` | 4:39:43 | 86.265 | 0.308 | 66.168 | 502 | transcribed |
| 1 | `YJZPzvx6a14` | 11:59:52 | 237.879 | 0.330 | 182.587 | 1,778 | transcribed |
| 1 | `3ipt-7IC3z4` | 0:23:33 | 4.950 | 0.210 | 10.789 | 25 | transcribed |
| 1 | `1Oz0s4v8sK4` | 11:58:05 | 182.906 | 0.255 | 153.696 | 924 | transcribed |
| 1 | `0nZ0Ja7hAZ0` | 8:19:46 | 157.392 | 0.315 | 183.842 | 1,209 | transcribed |
| 2 | `8SNcIRlAMqU` | 2:27:29 | 50.178 | 0.340 | 44.269 | 485 | transcribed |
| 2 | `AoeEsp60b9M` | 0:36:59 | 10.144 | 0.274 | 7.679 | 78 | transcribed |
| 2 | `0dmBmRINl7U` | 0:01:36 | 0.276 | 0.172 | 1.893 | 0 | transcribed |
| 2 | `vgk5wA3pdYw` | 1:06:49 | 22.545 | 0.337 | 13.127 | 167 | transcribed |
| 2 | `cb8M_3vuxbs` | 0:51:22 | 15.653 | 0.305 | 8.679 | 110 | transcribed |
| 2 | `TRjhbiMtClE` | 0:56:04 | 17.597 | 0.314 | 7.813 | 121 | transcribed |
| 2 | `4AeZeDig9wo` | 0:46:41 | 11.505 | 0.246 | 12.038 | 54 | transcribed |
| 2 | `_KZ4bwQFfh8` | 0:46:41 | 11.382 | 0.244 | 11.535 | 54 | transcribed |
| 2 | `HogCSXtU44U` | 0:49:45 | 14.185 | 0.285 | 8.063 | 90 | transcribed |
| 2 | `YGAO2x-Ohxg` | 1:36:21 | 22.822 | 0.237 | 19.590 | 93 | transcribed |
| 2 | `qRludea08Ko` | 1:00:31 | 14.509 | 0.240 | 14.115 | 93 | transcribed |
| 2 | `tcviILzDE8o` | 1:35:33 | 17.631 | 0.185 | 13.436 | 41 | transcribed |
| 2 | `rA6a2AUOQes` | 2:04:58 | 31.501 | 0.252 | 20.674 | 185 | transcribed |
| 2 | `F3sMW_DGdA0` | 2:23:26 | 28.650 | 0.200 | 25.173 | 97 | transcribed |
| 2 | `HvAGLYN4kgw` | 1:56:34 | 27.455 | 0.236 | 20.742 | 109 | transcribed |
| 2 | `nlTXzhgnCcU` | 2:31:41 | 29.744 | 0.196 | 32.577 | 68 | transcribed |
| 2 | `vC5J1-ZUP3c` | 2:54:42 | 65.886 | 0.377 | 29.591 | 508 | transcribed |
| 2 | `a0dfAQj6PEw` | 2:24:04 | 30.925 | 0.215 | 23.853 | 115 | transcribed |
| 2 | `_fkLoUApQD8` | 2:30:46 | 37.410 | 0.248 | 22.525 | 183 | transcribed |
| 2 | `xraQ6VDVXzY` | 2:41:45 | 27.571 | 0.170 | 25.464 | 31 | transcribed |

The measured rate is 0.293 minutes per audio hour [E1].
The 40 uploads used 24.94 minutes of transcription time for 85.0911 audio hours [E1].
Download time added 20.32 minutes for one-video-at-a-time audio transfer [E1].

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
- `tiny.en` segments on test: 932 [E9].
- `base.en` segments on test: 868 [E9].
- `tiny.en` characters on test: 35,540 [E9].
- `base.en` characters on test: 34,954 [E9].

`tiny.en` misreads Lady Geist as "Lady guys" [E9].
`tiny.en` misreads Haze as "Hayes" 2 times [E9].
`tiny.en` misreads McGinnis as "McGinnas" once [E9].

`tiny.en` misreads Wrecker as "Racker" in `TpAEQXPmDRw` [E9].

`base.en` fixes McGinnis with 2 correct mentions [E9].
`base.en` still says "Lady guys" once for Lady Geist [E9].
`base.en` says "Hayes" 9 times for Haze against 2 in `tiny.en` [E9].

`base.en` says "record" for Wrecker in `TpAEQXPmDRw` [E9].

`base.en` reads parry correctly where `tiny.en` says "Perry" [E9].
Both models vary on ability names such as Bioblast and bio blast [E9].
Hero-name errors stay in both models on this sample [E9].

A coaching line built on either transcript can carry a wrong hero name [E9].

`base.en` audio download took 36.704 seconds [E9].
`tiny.en` audio download for the same rows took 81.488 seconds [E9].
Download timing varies with network speed and sample reuse [E9].

## Method

I selected the 40 earliest Deadlock uploads with `caption_status` `no-captions` from `corpus/youtube-captions.json` [E2].
I split them into two sequential batches of 20 [E1].
I downloaded audio one video at a time with yt-dlp 2026.12.12 and a visitor token [E4].

I decoded audio with ffmpeg 8.1.1 to 16 kHz mono PCM in 900-second chunks [E4].
I transcribed with local faster-whisper 1.2.1 and the `tiny.en` model on CPU int8 with 16 threads [E1].
I used the VAD filter with a 500 ms silence threshold and beam size 1 [E4].

I measured all 239 no-caption durations from `youtube-index.json` `duration_seconds` [E10].
I ran `base.en` on two batch 1 uploads with the same chunk size and settings [E12].
I compared term counts and timing against the `tiny.en` rows [E12].

I deleted each audio file after transcription and stored time-segment transcripts only [E4].
No paid services or paid model calls ran [E4].

## Limits

The 40 transcriptions cover 85.0911 of 664.7842 no-caption audio hours [E7].
The remaining 199 no-caption uploads stay unrun until Buffy confirms [E7].
This estimate uses the measured 40-upload rate and carries download variance [E7].

The 2-upload `base.en` test is a small check, not a survey [E9].
`base.en` remains wrong on some hero names in this sample [E9].
VAD skipped non-speech audio, so segment counts cover detected speech only [E4].

## Prose gate

The family prose gate ran on the lane report [E5].
The gate state is pass [E5].
Findings count: 0 [E5].
