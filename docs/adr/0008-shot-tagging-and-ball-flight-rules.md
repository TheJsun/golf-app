# 0008 Shot tagging and ball-flight explanations

Status: accepted (2026-12-04)

## Context
Linking body to ball is the differentiator. We can't measure club face or path from phone video. Tagging conflicts with DTL plus auto-capture: the phone is on a tripod behind the golfer, so tapping after every shot means a walk every shot.

## Decision
Tagging:
- Batch tagging while watching replays. Each untagged swing shows as a card with its clip and big buttons ("How did that one fly?").
- Tags: straight, slice, hook, push, pull, fat, thin, plus skip. Intended draws and fades count as straight.
- Tagging is optional. Untagged swings are still analysed for body faults.
- Voice tagging (on-device speech, 7-word vocabulary) is a stretch goal after week 6.

Explanations come from a fixed rule table based on ball-flight laws (face sets start direction, face relative to path sets curve). They are always worded "likely", never "because".

| Tag | Fault on that swing | Explanation |
|---|---|---|
| Slice / pull | Over the top | Path went left. Face open to it gives a slice; face matching it gives a pull. |
| Push / hook | Early extension | Hips crowded the arms, so the path went out to the right. |
| Thin | Loss of posture or early extension | Standing up raised the swing's low point. |
| Slice | None | Path looked okay, so the face was likely open. Often grip, which the camera can't see. |
| Fat | Any | Usually weight staying back, which shows best face-on. Coming later. |
| Straight | Any | No ball-flight story. The fault still counts toward the focus. |

Per session, once there are 3 or more tagged swings of a shape, show the pattern: "4 of your 6 slices came with over the top detected."

Tags break ties in focus picking (0007): mostly slices moves over the top up.

The table assumes a right-handed golfer. Left-handers flip slice/hook and push/pull, using the same single handedness map as lead/trail.

## Consequences
Honest about what the camera can't see, which builds trust. Explanations depend on detectors being right, so a cut over-the-top detector (0006) weakens the slice story. Revisit if beta testers rarely tag, which would point to voice tagging.
