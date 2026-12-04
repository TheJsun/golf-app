# 0005 Down-the-line camera angle only for v1

Status: accepted (2026-12-04)

## Context
Faults are only visible from certain angles. Face-on shows sway, slide, head movement and weight shift (mostly linked to fat and thin). Down-the-line (DTL) shows over the top, early extension and loss of posture (linked to slice, pull, push, hook and thin). Supporting both means two framing guides, angle detection and twice the test set.

## Decision
v1 supports DTL only. The slice is the most common amateur complaint, and its usual body cause (over the top) is clearest from DTL, so this is where the body-to-ball story is strongest.

The app detects a clip that is clearly face-on (shoulder width relative to torso height) and asks the golfer to move the phone behind them, rather than running DTL detectors on the wrong view.

## Consequences
Halves detector and test work. Fat shots, sway and chicken wing can't be explained in v1. Face-on is planned for v1.1.
