# 0006 v1 fault set, and rules before ML

Status: accepted (2026-12-04)

## Context
Every fault needs labelled swings to prove 80% precision, and wrong advice destroys trust. We also considered a trained model instead of hand-written rules. There is no public DTL dataset with fault labels. GolfDB has event frames and view type but almost no faults (pros), under a non-commercial licence.

## Decision
Three DTL faults, built and tested in this order:

1. **Early extension:** hips move toward the ball before impact.
2. **Loss of posture:** spine angle stands up through impact.
3. **Over the top:** hands move outward on the downswing, measured from wrist landmarks as a proxy for the club. Cut to v1.1 if precision is under 80% by 3 January 2027. A 2026 paper (arXiv 2611.11515) needed a clubhead detector for this fault, so it's the riskiest.

Steep or flat plane and casting are out: both need the club shaft or reliable wrists at peak blur.

Detectors are hand-written geometry rules, not trained models. The pose model is the ML part ("ML for perception, rules for judgement"). From day 1 the app logs each swing's feature values (hip shift, spine angle change, hand path offset) with the result, so a logistic regression can be fitted and compared once a few hundred labelled swings exist.

Ground truth:
- Swings come from Jason and the beta friends.
- Labels are yes / no / unsure per fault. Unsure is left out of scoring.
- Jason self-labels first (provisional numbers). Around week 5 a PGA coach labels the set blind (book a lesson and use it for labelling, or pay a remote video coach). Fallback: two people label blind and we report their agreement.
- The eval script reports which labeller each precision number came from.
- GolfDB DTL clips are used only to test phase segmentation, never to train anything that ships.

## Consequences
Every flag comes with a measured value we can show, which the evidence must-have needs. Needs a coach for trustworthy numbers. Revisit thresholds vs a fitted model once enough labelled swings exist.
