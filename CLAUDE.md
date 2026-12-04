# CLAUDE.md

Context for Claude Code working in this repo. Read this first, then the docs it points to when a task touches them.

## What this is

A phone-only golf swing coach. The golfer props up their phone at the range, records swings, and the app shows them what their body did, why the ball flew the way it did, and one thing to fix next.

Positioning (from the Dec 2026 research): **"See your swing, know why the ball did that, fix one thing."** Body-tracking apps (Sportsbox, Sparrow, SwingFix) can't see the club or ball. Launch monitors ($200 to $700) measure the ball but say nothing about posture. Nobody links the two from a phone alone. That joined-up body-to-ball story is the product.

- **Owner:** Jason Jiang (solo developer, Melbourne). This is a portfolio project he also wants to publish for real users.
- **Working name:** SwingIQ, carried over from the first prototype. The repo is `golf-app`; the final name is still open.
- **Primary user:** recreational golfers (0 to 15 handicap, or beginners after a few lessons) who won't pay for regular coaching.

## Status

- **This repo** is a fresh start (Dec 2026). It holds context and docs only so far, with no app code yet.
- **v1 target:** an Android friends beta before February 2027. The plan, week by week, is in `docs/plan-v1.md`. The decisions behind it are ADRs 0001 to 0009 in `docs/adr/`.
- **Prior prototype:** `TheJsun/swingiq` (private, May 2026), a Python CLI pipeline. It is **reference only**: don't port its code or weight its design choices. Use its docs in `docs/prior-work/` only where they overlap, such as fault geometry.

## Where the context lives

| File | What it holds | Read it when |
|---|---|---|
| `docs/plan-v1.md` | 8-week build order, go/no-go gates, cut list, progress metrics | Planning or picking the next task |
| `docs/adr/` | Architecture decision records (ADRs) | Before changing a settled decision; add one when a decision is made |
| `docs/research/market-research-2026-12.md` | Competitors, prices, review complaints, ranked pain points, MVP implications | Any product or scope decision |
| `CONTEXT.md` | Golf and domain glossary (phases, lead/trail, face vs path, shot shapes) | Naming things, writing feedback copy, fault logic |
| `docs/prior-work/` | May 2026 plan and blueprint. Reference only. | Checking fault geometry ideas |

Where the May 2026 docs disagree with the ADRs or the research, the ADRs win.

## MVP must-haves (from the research)

1. Framing guide and auto-capture that work for many swings in a row.
2. Instant replay with pose overlay at key positions (address, top, impact), slow motion and frame-by-frame.
3. One prioritised fault per session, with a plain-language cue, one drill and a "fixed" check over the next swings.
4. One-tap shot-shape tagging (slice, hook, push, pull, fat, thin) linked to the impact frame, with an explanation of the likely cause using ball-flight rules (face vs path).
5. Evidence on every claim: annotated frame, the measured value, a confidence level. Say "can't tell" when the angle or light is poor.
6. Progress over sessions (the same 3 to 5 metrics over time).

Out of scope for v1: carry distance and spin numbers (leave to launch monitors), coach marketplace, measured club face angle from video.

## Settled decisions (v1)

Read the ADR before changing any of these. Raise new architecture or scope questions rather than quietly picking an answer, and record the outcome as a new ADR.

| Decision | Outcome | ADR |
|---|---|---|
| Scope | Android friends beta by February. No accounts, payments or iOS yet. Videos stay on the phone. | 0001 |
| Where pose runs | On-device, after capture. Server only if the week-1 spike fails. | 0002 |
| Backend and language | No backend. TypeScript only, no Python. | 0003 |
| Capture | Address-pose trigger at low fps, manual fallback, waggles dropped | 0004 |
| Camera angle | Down-the-line only. Face-on in v1.1. | 0005 |
| Faults | Early extension, loss of posture, over the top (cut if under 80%). Rules, not ML. | 0006 |
| Feedback | One focus fault per session, 4 of 5 clean = fixed | 0007 |
| Ball flight | Batch shot tagging, fixed rule table, always "likely" | 0008 |
| Replay | 60fps, key stills, Skia overlay | 0009 |
| Pricing | Not in v1. Decide before public release. | 0001 |

Still open: the final app name.

## Stack and layout

- **App:** React Native with Expo (development build, not Expo Go), TypeScript, `react-native-vision-camera`, MediaPipe Pose Landmarker or BlazePose TFLite, React Native Skia, `expo-sqlite`.
- **Layout:** `app/` (Expo), `app/src/analysis/` (pure TS, no React or native imports, so Node can run it), `fixtures/` (landmark JSON and labels), `scripts/` (Node eval).
- Jason also knows Next.js, Spring Boot and AWS (EC2, S3, Lambda, Terraform, GitHub Actions OIDC) from other projects.

## Conventions

- **Fault detectors are plugins.** Each fault is one module in `src/analysis/detectors/` that implements a `FaultDetector` interface: declares the swing phases it checks, has a `detect()` function, and returns a `FaultResult` (detected, confidence, measured value, feature values). Adding a fault never changes core analysis code.
- **Handedness:** assume a right-handed golfer (lead = left side). Keep lead/trail mapping, and the slice/hook and push/pull flip, in one place so left-handed support is a swap, not a rewrite.
- **Thresholds** are fractions of frame width or angles in degrees, never raw pixels.
- **Log feature values** for every swing from day 1, so thresholds can later be compared with a fitted model (ADR 0006). Use one small logger wrapper, not scattered `console.log`.
- **Testing in four layers:**
  1. Empty or no-person landmark input, to check nothing crashes.
  2. Hand-built fake landmark data with known values (e.g. hip moves 10% of frame width) to unit test each detector.
  3. Real landmark fixtures from the phone, run by the Node eval script.
  4. Accuracy targets: fault precision above 80%, false positives below 15 to 20% per session, reported per labeller.
- **Trust over coverage.** Only surface a fault at 70% confidence or more, and abstain otherwise. Say "can't tell" when the angle or light is poor.
- Never commit swing videos. Keep test footage out of git. Landmark JSON in `fixtures/` is fine.

## How to work with Jason

- He's a junior developer building this partly to learn and to talk about in interviews. Explain *why* behind non-obvious choices (the mechanism, the trade-off) briefly, and prefer approaches he can defend in an interview.
- For architecture or scope changes, propose and ask before building. Small, well-scoped implementation tasks can go ahead.
- His dev machine is Windows with VS Code and Git Bash. Give commands that work in Git Bash, and note PowerShell differences when activating a venv.
- Writing style for any user-facing copy and docs: plain words, short sentences, no filler like "genuinely", avoid em-dashes.
- Use the `grill-me` or `grill-with-docs` skills when he wants a plan stress-tested.
