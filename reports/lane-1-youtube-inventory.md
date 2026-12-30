# Lane 1: YouTube upload inventory

Date: 2026-12-30. Author: Thalia (she and her). Ticket: T-THALIA-0001.

## Result

- Declared uploads on @alacripose: 526.
- Public uploads observed in the preview browser: 524.
- Coverage: 524 of 526. Two uploads are not visible to the signed-out preview session. No rows were made up for them.
- Deadlock rows: 355. Other rows: 169.
- By kind: video 413 rows with 287 Deadlock and 126 other; short 60 rows with 53 Deadlock and 7 other; stream 51 rows with 15 Deadlock and 36 other.
- Earliest Deadlock upload: "Deadlock stream", id 5gvx3CDutJY, date 2024-08-23, published at 2024-08-23T22:59:14-07:00, duration 4:12:20, https://www.youtube.com/watch?v=5gvx3CDutJY.

## Method

The preview browser read the public Videos, Shorts and Live tabs of https://www.youtube.com/@alacripose. Upload dates, durations and descriptions came from the public YouTube player metadata endpoint. The read was signed out.

The classification rule marks a row Deadlock when it is a Deadlock match, highlight or stream. A row is other when it is another game, a mod showcase, an outro or a non-game short. Video rows before 2024-08-23 are other. Mod words, skin, showcase, mod download and similar terms in the title or description mark other. Empulse, d.va and other game names mark other. Shorts with another game name mark other.

The index holds 33 mod showcase rows marked other, 117 other-game rows, 7 pre-Deadlock video rows, 11 other streams, 1 outro and 1 non-game short.

## Evidence

- `corpus/youtube-index.json` holds 524 rows. Door write digest: blake3:6c6320831679e23c167b3310b170f3fb7f49e407a0f9106dd4667da157ac39e8.
- Each row has id, title, date, published_at, duration, duration_seconds, kind, URL, class, reason and a blake3 row digest.
- Office lane receipts: `probes/T-THALIA-0001/youtube-index.write-receipt.json`, `probes/T-THALIA-0001/ticket-amend-receipt.json`.

## Open

- Two declared uploads remain unseen. Buffy's upload list or an owner session is needed for the 526-row cross-check.
- The prose gate did not run. Lane 1 did not start transcripts, Twitch, TikTok, replay or viewer work.
