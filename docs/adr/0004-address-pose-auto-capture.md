# 0004 Auto-capture with an address-pose trigger

Status: accepted (2026-12-04)

## Context
Missed swings and walking to the phone are top complaints about existing apps. Options: manual record, an audio trigger on strike sound (a busy range is full of other strikes, and it needs a rolling video buffer), an address-pose trigger, or recording the whole session.

## Decision
Run pose at about 5 to 10 fps on small frames as a trigger only. When the golfer holds an address pose still for about 1 second, start recording. Stop at a finish pose or after 4 seconds. Each swing is its own short file, then full pose runs on it (0002).

- A manual record button is always there as a fallback.
- After analysis, clips with no clear top of backswing and downswing (practice swings, waggles) are dropped silently.

## Consequences
Uses the pose model we already need, and golfers pause at address naturally. Costs some battery and brings back a little live pose, which the week-1 spike must time. Revisit if false triggers or missed swings stay high in beta.
