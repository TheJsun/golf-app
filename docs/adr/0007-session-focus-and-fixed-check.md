# 0007 One focus fault per session, and the fixed check

Status: accepted (2026-12-04)

## Context
Detectors run on every swing, but the research says to show one fault with a cue, a drill and a "fixed" check. We need rules for when to decide, how to rank faults, and when a fault counts as fixed.

## Decision
Picking the focus:
- Wait for 5 analysed swings. Until then show replay and overlay only ("Hit a few more and I'll pick your focus").
- A fault qualifies if flagged at 70% confidence or more in at least 3 of the last 5 swings.
- If several qualify, the most frequent wins. Ties break on shot tags first (see 0008), then the fixed order: early extension, loss of posture, over the top.
- If nothing qualifies, say so ("No clear pattern yet, your posture held well").
- The focus is locked for the session until it is fixed.

Fixed check:
- Fixed means the detector confidently says the fault is absent in 4 of the next 5 swings.
- "Can't tell" swings (poor angle or light) are skipped and count neither way.
- Show the metric trend ("Hip shift: 9% → 7% → 4%, target under 5%") alongside a "3 of 5 clean" counter.
- After fixed, offer the next qualifying fault. Never switch focus without asking.
- Fixed lasts one session. A fault that returns next session becomes the focus again, and history shows it.

A session is one capture run. It ends after 30 minutes with no swings or when the golfer taps end.

## Consequences
The golfer always gets one clear task, and the app abstains rather than guess. A golfer with very inconsistent swings may see "no clear pattern" often. Revisit the 3 of 5 and 4 of 5 thresholds with beta data.
