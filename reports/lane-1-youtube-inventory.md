# Lane 1: YouTube upload inventory

## Evidence rows

| Id | Kind | Detail |
| --- | --- | --- |
| E1 | observed evidence | corpus/youtube-index.json summary |
| E2 | observed evidence | corpus/youtube-index.json earliest Deadlock record |
| E3 | observed evidence | corpus/youtube-index.json counts by kind |
| E4 | observed evidence | probes/T-THALIA-0001/youtube-index.write-receipt.json |
| E5 | observed evidence | probes/T-THALIA-0001/prose-gate-report.json |
| E6 | open question | owner 526 upload list |
| E7 | observed evidence | corpus/youtube-index.json method |
| E8 | observed evidence | corpus/youtube-index.json classification rule |

## Result

- Total rows: 526 [E1].
- Observed public uploads: 524 [E1].
- Explicit not visible rows: 2 [E1].
- Deadlock rows: 354 [E1].
- Other rows: 169 [E1].
- Unclear rows: 1 [E1].
- Modded Deadlock rows: 3 [E1].
- Earliest Deadlock upload date: 2024-08-23 [E2].
- Earliest Deadlock upload: Deadlock stream, id `5gvx3CDutJY` [E2].
- Earliest Deadlock duration: 4:12:20 [E2].
- Video rows: 408 total, 282 Deadlock, 125 other, 1 unclear [E3].
- Short rows: 60 total, 53 Deadlock, 7 other [E3].
- Stream rows: 56 total, 19 Deadlock, 37 other [E3].
- Unknown-kind rows: 2 not visible [E3].

## Method

I read the public Videos, Shorts and Live tabs of `@alacripose` in the signed-out preview browser [E7].
I read upload dates, durations and descriptions from the YouTube player metadata endpoint [E7].
I read thumbnails for numeric-titled rows and Rock and stone [E7].

## Classification

Deadlock rows mean Deadlock match, highlight or stream gameplay [E8].
Modded Deadlock gameplay stays in the corpus with `modded` set true [E8].
Mod showcases and other games stay other [E8].

Unclear rows stay out of the corpus [E8].
The 2026 numeric-titled VODs use kind stream [E8].
Shorts count in the 526 [E8].

## Open

Two not visible rows await the owner list [E6].
The owner list will replace those rows with real rows [E6].

## Prose gate

The family prose gate ran on the lane report [E5].
Findings count: 0 [E5].
