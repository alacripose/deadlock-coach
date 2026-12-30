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
| E7 | open question | total audio duration of all 239 no-caption uploads |

## Result

- Batch: earliest 20 Deadlock uploads with no captions [E1].
- Uploads transcribed: 20 of 20 [E1].
- Transcription errors: 0 [E1].
- Audio hours total: 53.0279 [E1].
- Transcription wall time total: 16.81 minutes [E1].
- Minutes per audio hour: 0.317 [E1].
- Realtime factor: 189.22 times audio speed [E1].
- Download time total: 14.28 minutes [E1].
- Total wall time with download: 31.09 minutes [E1].
- Transcript segments total: 6,344 [E1].
- Transcript characters total: 207,739 [E1].
- Per-upload rate range: 0.161 to 1.751 minutes per audio hour [E1].
- Model: `tiny.en` on CPU int8 with 16 threads [E1].
- Transcription language: English [E1].

## Per-upload timing

| Id | Audio | Transcribe s | Minutes per audio hour | Download s | Segments | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `5gvx3CDutJY` | 4:12:20 | 65.923 | 0.261 | 90.01 | 249 | transcribed |
| `KJM1DpsDJXw` | 1:23:22 | 25.461 | 0.305 | 6.624 | 118 | transcribed |
| `ZBmln5XL7N4` | 0:20:30 | 3.644 | 0.178 | 4.173 | 10 | transcribed |
| `Fq7JeqBnpjU` | 0:00:30 | 0.413 | 0.825 | 1.658 | 1 | transcribed |
| `DIj97qBUPvU` | 0:01:21 | 0.276 | 0.204 | 1.735 | 0 | transcribed |
| `ictSu1p42-k` | 0:00:14 | 0.409 | 1.751 | 1.328 | 3 | transcribed |
| `NpuxcJBZdjY` | 3:12:59 | 39.82 | 0.206 | 46.032 | 137 | transcribed |
| `8WFxAPc3WfU` | 0:01:00 | 1.522 | 1.521 | 1.936 | 1 | transcribed |
| `tGfOxGZ17xc` | 0:00:50 | 0.552 | 0.664 | 2.385 | 5 | transcribed |
| `ltwmoJ0k6PA` | 0:00:30 | 0.587 | 1.172 | 1.792 | 5 | transcribed |
| `TpAEQXPmDRw` | 0:50:08 | 18.779 | 0.375 | 12.544 | 147 | transcribed |
| `bM1FLl9_V7A` | 0:00:49 | 0.662 | 0.813 | 1.647 | 8 | transcribed |
| `lHtZ6fTByrs` | 0:45:11 | 47.987 | 1.062 | 7.767 | 433 | transcribed |
| `AYdnuscRMu8` | 3:58:33 | 125.014 | 0.524 | 68.944 | 785 | transcribed |
| `D6jA38XGEGA` | 0:52:25 | 8.431 | 0.161 | 10.97 | 4 | transcribed |
| `1lVgueus0I8` | 4:39:43 | 86.265 | 0.308 | 66.168 | 502 | transcribed |
| `YJZPzvx6a14` | 11:59:52 | 237.879 | 0.33 | 182.587 | 1778 | transcribed |
| `3ipt-7IC3z4` | 0:23:33 | 4.95 | 0.21 | 10.789 | 25 | transcribed |
| `1Oz0s4v8sK4` | 11:58:05 | 182.906 | 0.255 | 153.696 | 924 | transcribed |
| `0nZ0Ja7hAZ0` | 8:19:46 | 157.392 | 0.315 | 183.842 | 1209 | transcribed |

The measured rate is 0.317 minutes per audio hour [E1].
The whole batch used 16.81 minutes of transcription time for 53.0279 audio hours [E1].
Download time added 14.28 minutes for one-video-at-a-time audio transfer [E1].

## Method

I selected the 20 earliest Deadlock uploads with `caption_status` `no-captions` from `corpus/youtube-captions.json` [E2].
I downloaded audio one video at a time with yt-dlp 2026.12.12 and a visitor token [E4].

I decoded audio with ffmpeg 8.1.1 to 16 kHz mono PCM [E4].
I transcribed with local faster-whisper 1.2.1 and the `tiny.en` model on CPU int8 with 16 threads [E1].

I used the VAD filter with a 500 ms silence threshold and beam size 1 [E4].
I deleted each audio file after transcription and stored time-segment transcripts only [E4].
No paid services or paid model calls ran [E4].

## Limits

The VAD filter skipped non-speech audio, so segment and character counts cover detected speech only [E4].
The 239 no-caption uploads have no measured total audio duration yet [E7].
The next batch can use the measured 0.317 minutes per audio hour [E1].

## Prose gate

The family prose gate ran on the lane report [E5].
The gate state is pass [E5].
Findings count: 0 [E5].
