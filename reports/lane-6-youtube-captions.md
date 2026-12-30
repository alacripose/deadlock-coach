# Lane 6: YouTube captions

## Evidence rows

| Id | Kind | Detail |
| --- | --- | --- |
| E1 | observed evidence | `corpus/youtube-captions.json` summary |
| E2 | observed evidence | `corpus/youtube-captions.json` earliest rows |
| E3 | observed evidence | `probes/T-THALIA-0001/captions-scan.jsonl` |
| E4 | observed evidence | `probes/T-THALIA-0001/prose-gate-lane6-report.json` |
| E5 | observed evidence | `probes/T-THALIA-0001/caption-scan.py` |
| E6 | observed evidence | `probes/T-THALIA-0001/caption-retry.py` |
| E7 | open question | local transcription start |

## Result

- Deadlock uploads measured: 354 [E1].
- Deadlock uploads with usable captions: 115 [E1].
- Deadlock uploads with no captions: 239 [E1].
- Measurement errors: 0 [E1].
- Auto-track captions: 115 [E1].
- Manual-track captions: 0 [E1].
- English captions: 115 [E1].
- Caption characters total: 3,001,331 [E1].
- No-track rows: 228 [E1].
- Live-chat-only rows: 11 [E1].
- Video rows with captions: 92 of 282 [E1].
- Short rows with captions: 18 of 53 [E1].
- Stream rows with captions: 5 of 19 [E1].
- Earliest Deadlock upload: `5gvx3CDutJY`, date 2024-08-23, status `no-captions`, reason `live-chat-only` [E2].
- Earliest Deadlock upload with usable captions: `_wDXSn1EBA8`, date 2024-08-31, title `a dubious little creachure`, auto track, 116 characters [E2].

## Method

I measured every Deadlock upload from `corpus/youtube-captions.json` [E1].
I read caption track lists from YouTube player metadata with yt-dlp 2026.12.12 [E5].
I downloaded the English original track and stored text from json3 events [E5].

I marked rows with no caption track or only live chat as `no-captions` [E3].
I retried rate-limited rows with a visitor token and checked live-chat rows [E6].
No local transcription ran [E5].

Usable captions mean a non-empty English caption track [E1].
Live chat is not a caption track [E3].
All usable rows use an auto-generated English track [E1].

## Open

The next step waits for owner word on local transcription [E7].
The corpus holds the caption text for transcript records [E1].

## Prose gate

The family prose gate ran on the lane report [E4].
The gate state is pass [E4].
Findings count: 0 [E4].
