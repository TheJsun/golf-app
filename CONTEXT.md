# Domain context

Shared language for this project. Use these terms in code, UI copy and docs. If a new term comes up, add it here. All directions assume a right-handed golfer unless stated.

## People and setup

| Term | Meaning |
|---|---|
| Golfer / user | The person swinging. Not "player" in code. |
| Lead side / trail side | Lead = side closer to the target (left for a right-hander). Trail = the other side. Use lead/trail in code, never left/right, so left-handed support is a mapping swap. |
| Face-on | Camera faces the golfer's chest, side-on to the target line. The prototype pipeline is built for this view. |
| Down-the-line (DTL) | Camera behind the golfer, looking along the target line. Needs different geometry for most faults. |
| Session | One visit to the range: many swings recorded in a row, one priority fault. |
| Swing | One recorded motion from address to finish. |

## Swing phases

The segmenter splits each swing into these, in order. Fault detectors declare which phases they check.

| Phase | What happens |
|---|---|
| Setup / address | Golfer is still over the ball. Posture baseline is captured here. |
| Backswing | Club goes back, shoulders turn away from the target. |
| Top | End of the backswing, max shoulder turn. |
| Transition | Direction change from back to down. |
| Downswing | Club comes down toward the ball. |
| Impact | Club meets the ball. The key frame for shot-shape explanations. |
| Follow-through / finish | Everything after impact. |

## Ball flight

| Term | Meaning |
|---|---|
| Face | Where the club face points at impact. Mostly sets the ball's **start direction**. |
| Path | The direction the club head travels through impact. The **face-to-path** difference sets the **curve**. |
| Slice | Curves strongly right. Face open to the path, often from an out-to-in path. |
| Hook | Curves strongly left. Face closed to the path, often from an in-to-out path. |
| Push | Starts right and flies fairly straight. |
| Pull | Starts left and flies fairly straight. |
| Fat | Club hits the ground before the ball. |
| Thin | Club strikes the ball low, near its equator. |
| Shot-shape tag | The golfer's one-tap label of what the ball did. Phone video can't measure face or path reliably, so v1 explains **likely** causes, never measured values. |

## Analysis

| Term | Meaning |
|---|---|
| Landmark | One of MediaPipe Pose's 33 body points per frame, with x, y, z and a visibility score. |
| Fault | A swing error a detector can find from landmarks, e.g. early extension, sway, chicken wing. Faults A to J are specified in `docs/prior-work/`. |
| Priority fault | The one fault shown for a session, picked by severity and confidence. |
| Severity | low, medium or high, from how far the metric passes its threshold. |
| Confidence | 0 to 1. How sure the detector is, given landmark visibility and camera angle. Below the threshold the app says "can't tell". |
| Metric | The raw measured value behind a fault (e.g. hip moved 6% of frame width). Shown to the user as evidence. |
| Cue | A short plain-language instruction for the priority fault. |
| Drill | One practice exercise tied to the priority fault. |
| Fixed check | The fault counts as fixed after a run of good swings (SwingFix uses 5). |
