# Lane 6: YouTube captions

## Evidence rows

| Id | Kind | Detail |
| --- | --- | --- |
| E1 | observed evidence | `corpus/youtube-captions.json` summary |
| E2 | observed evidence | `corpus/youtube-captions.json` earliest rows |
| E3 | observed evidence | `probes/T-THALIA-0001/captions-scan.jsonl` |
| E4 | observed evidence | `probes/T-THALIA-0001/prose-gate-lane6-report.json` |
| E5 | observed evidence | `probes/T-THALIA-0001/caption-segments.py` |
| E6 | observed evidence | `probes/T-THALIA-0001/caption-scan.py` |
| E7 | observed evidence | `probes/T-THALIA-0001/build-captions-segments.js` |
| E8 | observed evidence | `probes/T-THALIA-0001/captions-segments.jsonl` |
| E9 | observed evidence | `probes/T-THALIA-0001/transcribe-lane7.py` |
| E10 | observed evidence | `probes/T-THALIA-0001/merge-caption-segments.js` |

## Result

- Measurement date: 2026-12-30 [E1].
- Deadlock uploads measured: 354 [E1].
- Deadlock uploads with usable captions: 115 [E1].
- Deadlock uploads with no captions: 239 [E1].
- Measurement errors: 0 [E1].
- Auto-track captions: 115 [E1].
- Manual-track captions: 0 [E1].
- English captions: 115 [E1].
- Caption characters total after merge deduplication: 2,993,064 [E1].
- No-track rows: 228 [E1].
- Live-chat-only rows: 11 [E1].
- Caption rows with time segments: 115 [E1].
- Caption segments before event merge: 120,038 [E1].
- Caption segments total after event merge: 54,137 [E1].
- Overlapping event merges removed: 65,901 [E1].
- Earliest Deadlock upload: `5gvx3CDutJY`, date 2024-08-23, status `no-captions`, reason `live-chat-only` [E2].
- Earliest Deadlock upload with usable captions: `_wDXSn1EBA8`, date 2024-08-31, title `a dubious little creachure`, auto track, 116 characters, 2 segments [E2].

## Coverage score by kind and modded

| Kind | Uploads | With captions | No captions | Coverage |
| --- | --- | --- | --- | --- |
| video | 282 | 92 | 190 | 32.6% |
| short | 53 | 18 | 35 | 34.0% |
| stream | 19 | 5 | 14 | 26.3% |

| Modded state | Uploads | With captions | No captions | Coverage |
| --- | --- | --- | --- | --- |
| unmodded | 349 | 112 | 237 | 32.1% |
| modded | 5 | 3 | 2 | 60.0% |

Video rows provide the largest captioned set with 92 uploads [E1].
Short rows provide the highest kind coverage with 34.0 percent [E1].

Modded rows provide 3 captioned uploads from 5 measured rows [E1].
The small modded sample limits its coaching weight [E1].

No scoring uses upload date range [E1].

## Time segments

Every usable caption row holds a `caption_segments` array with `start_ms`, `end_ms`, `start` and `text` [E1].
I merged overlapping json3 events by time and text order [E10].

The merge removed repeated boundary words and duplicate lines [E10].
The merged corpus holds 54,137 segments with 65,901 overlapping events removed [E1].

A coaching line can point at a minute instead of a whole video [E1].
The earliest captioned upload has 2 merged segments [E2].

## Other languages

All 115 captioned rows list more than one auto caption language option [E1].
No row has a non-English manual subtitle track [E1].

The corpus stores English auto track text only [E1].
The corpus stores no other-language caption text [E1].

## Method

I measured every Deadlock upload from `corpus/youtube-captions.json` [E1].
I read caption track lists from YouTube player metadata with yt-dlp 2026.12.12 [E6].

I downloaded the English auto track and split json3 events by time [E5].
I retried rate-limited rows with a visitor token [E6].

I refetched every usable row and checked segment counts [E8].
I rebuilt the summary with coverage scores by kind and modded state [E7].
I merged overlapping json3 events by time and text order [E10].

Live-chat-only rows stay `no-captions` with reason `live-chat-only` [E3].
No-track rows stay `no-captions` with reason `no-track` [E3].
Lane 7 local transcription runs separately with a small CPU model [E9].

## Prose gate

The family prose gate ran on the lane report [E4].
The gate state is pass [E4].
Findings count: 0 [E4].
