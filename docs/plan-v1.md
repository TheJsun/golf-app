# v1 plan: Android friends beta by February 2027

Agreed 4 December 2026 in a grill-me session. Decisions behind it are in `docs/adr/0001` to `0009`. Budget: about 15 hours a week, home over the holidays.

## Goal
Jason and 3 to 5 friends each complete a full range session on their own Android phones. See ADR 0001.

## Core loop (never cut)
Capture (auto, DTL) → instant replay with overlay → one focus fault with cue and drill → fixed check → shot tag with likely explanation.

## Build order

Risky things go first, so failures show up in week 1, not week 7.

Tracking: GitHub issues and milestones cover only the next two weeks. At the end of each week, issues for the following week are created from this table. This doc stays the source of truth for the whole plan, and go / no-go checks are issues labelled `gate`.

| Week (starting) | Build | Go / no-go at the end |
|---|---|---|
| 1 (7 Dec) | Expo dev build, vision-camera, pose on a saved clip, low-rate live trigger. Save landmark JSON. | Pose under ~10 s per 3 s clip, and the trigger runs live without lag. If not, fall back to server (ADR 0002). |
| 2 (14 Dec) | Replay, Skia overlay, seek test, key stills. Phase segmentation (address, top, impact). Debug "import clip" mode to test phases on GolfDB DTL clips. | Seeking accurate enough, or switch to image scrubbing (ADR 0009). |
| 3 (21 Dec) | Auto-capture, framing guide, wrong-angle check, waggle filter. Two range sessions: record and self-label swings, invite friends. | Captures 10 swings in a row without a miss. |
| 4 (28 Dec) | Early extension, then loss of posture, then over the top. Eval script. Feature logging. Two range sessions. | Over the top at 80% precision by 3 Jan, or it moves to v1.1. |
| 5 (4 Jan) | Focus picking, cue and drill copy, fixed check, local SQLite. Book the coach. | |
| 6 (11 Jan) | Batch shot tagging, ball-flight rule table, session pattern line. | Voice tagging only if on schedule. |
| 7 (18 Jan) | Progress screen. Beta APK through Play Console internal testing. | Friends complete a range session. |
| 8 (25 Jan) | Fix beta issues, coach-labelled accuracy report, README, 60-second demo video. | |

## Cut list, in order
1. Voice tagging (already a stretch goal)
2. Side-by-side before and after clip
3. Over the top detector
4. Progress charts (keep the plain sentence)

## Progress metrics
One median value per session (the median ignores a single shank or mis-tracked swing). Sessions with fewer than 5 swings are hidden.

| Metric | Source |
|---|---|
| Hip shift toward ball (% of frame width) | Early extension detector |
| Spine angle change, address to impact (°) | Loss of posture detector |
| Hand path offset, downswing vs backswing (%) | Over the top detector (hidden if cut) |
| Tempo ratio (backswing : downswing time) | Phase timestamps |
| Straight-shot rate (% of tagged shots) | Shot tags |

Lead with a plain sentence ("Your hip shift is down from 9% to 5% over 4 sessions") above the chart, plus a side-by-side of the first and latest swing at the impact frame.

## Labelling
See ADR 0006. Self-label from week 3. A coach labels blind around week 5. Labels are yes / no / unsure per fault, and the eval script reports precision per labeller.
