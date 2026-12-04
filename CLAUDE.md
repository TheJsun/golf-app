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
- **Prior prototype:** `TheJsun/swingiq` (private, last touched May 2026). A working Python CLI pipeline: MediaPipe pose extraction → swing phase segmentation → fault detectors → OpenCV skeleton overlay render. 4 of 10 planned faults are built (early extension, loss of posture, sway/slide, chicken wing), with tests. Its plan and architecture docs are copied into `docs/prior-work/`.
- Whether to port the old pipeline code into this repo or rewrite it is an **open decision** (see below). Don't copy code across without asking.

## Where the context lives

| File | What it holds | Read it when |
|---|---|---|
| `docs/research/market-research-2026-12.md` | Competitors, prices, review complaints, ranked pain points, MVP implications | Any product or scope decision |
| `CONTEXT.md` | Golf and domain glossary (phases, lead/trail, face vs path, shot shapes) | Naming things, writing feedback copy, fault logic |
| `docs/prior-work/swingiq-plan.md` | May 2026 phased plan: fault specs E to J, API design, Expo app screens, deployment | Building the pipeline, API or app |
| `docs/prior-work/swingiq-architecture-v2.md` | Original blueprint: fault definitions A to J, landmark IDs, data flow | Fault detection geometry |
| `docs/adr/` | Architecture decision records (ADRs) | Before changing a settled decision; add one when a decision is made |

Where the May 2026 docs and the Dec 2026 research disagree, **the research is newer and wins on product direction**, but the conflicts below are not settled yet.

## MVP must-haves (from the research)

1. Framing guide and auto-capture that work for many swings in a row.
2. Instant replay with pose overlay at key positions (address, top, impact), slow motion and frame-by-frame.
3. One prioritised fault per session, with a plain-language cue, one drill and a "fixed" check over the next swings.
4. One-tap shot-shape tagging (slice, hook, push, pull, fat, thin) linked to the impact frame, with an explanation of the likely cause using ball-flight rules (face vs path).
5. Evidence on every claim: annotated frame, the measured value, a confidence level. Say "can't tell" when the angle or light is poor.
6. Progress over sessions (the same 3 to 5 metrics over time).

Out of scope for v1: carry distance and spin numbers (leave to launch monitors), coach marketplace, measured club face angle from video.

## Open decisions

Raise these rather than quietly picking one. Record the outcome as an ADR in `docs/adr/`.

| Decision | May 2026 plan said | Dec 2026 research points to |
|---|---|---|
| Where pose estimation runs | Server-side: upload video, FastAPI processes it, poll for results | On-device, for instant replay at the range |
| Capture | One clip, first clean swing analysed | Auto-detect many swings in a row |
| Feedback output | List every detected fault | One prioritised fault per session |
| Ball flight | Not covered | Shot-shape tagging is the main differentiator and the main technical risk |
| Camera angles | Face-on only for MVP | Framing guide for face-on and down-the-line |
| Pricing | Free | Real free tier, then about $8 to $12/month or $60 to $100/year |
| Old code | n/a | Port `swingiq/pipeline` here, or rewrite |
| Repo layout | `pipeline/`, `backend/`, Expo app | Depends on the on-device decision |

## Proposed stack (from the May plan, not final)

- **Pipeline:** Python 3.10 or 3.11 (MediaPipe doesn't support 3.12+ at the pinned version), MediaPipe Pose (33 landmarks), OpenCV, NumPy.
- **Backend:** FastAPI, Pydantic, BackgroundTasks before Celery, SQLite → Postgres, S3 for video.
- **App:** React Native with Expo, TypeScript, expo-camera, React Query, Zustand, NativeWind.
- Jason also knows Next.js, Spring Boot and AWS (EC2, S3, Lambda, Terraform, GitHub Actions OIDC) from other projects.

## Conventions carried over from the prototype

- **Fault detectors are plugins.** Each fault is one module that subclasses `FaultDetector`, declares the swing phases it checks, implements `detect()`, returns a `FaultResult` (severity, confidence, metric, feedback, tip) and registers itself. Adding a fault never changes core pipeline code.
- **Handedness:** detectors assume a right-handed golfer (lead = left side). Keep lead/trail mapping in one place so left-handed support is a swap, not a rewrite.
- **Thresholds** are fractions of frame width or angles in degrees, never raw pixels.
- **Logging, not `print()`.** Use Python's `logging` module so verbosity is controllable and it plugs into the API later.
- **Testing in four layers:**
  1. Synthetic video (a plain frame with no person) to check nothing crashes.
  2. Hand-built fake landmark data with known values (e.g. hip moves 10% of frame width) to unit test each fault detector.
  3. Real-video smoke tests on labelled swings.
  4. Accuracy targets: fault precision above 80%, false positives below 15 to 20% per session on a labelled set of 15 to 20 videos.
- **Trust over coverage.** Wrong advice erodes trust fast. Only surface a fault above a confidence threshold (70% in the old plan) and abstain otherwise.
- Never commit swing videos or `sample_output/`. Keep test footage out of git.

## How to work with Jason

- He's a junior developer building this partly to learn and to talk about in interviews. Explain *why* behind non-obvious choices (the mechanism, the trade-off) briefly, and prefer approaches he can defend in an interview.
- For architecture or scope changes, propose and ask before building. Small, well-scoped implementation tasks can go ahead.
- His dev machine is Windows with VS Code and Git Bash. Give commands that work in Git Bash, and note PowerShell differences when activating a venv.
- Writing style for any user-facing copy and docs: plain words, short sentences, no filler like "genuinely", avoid em-dashes.
- Use the `grill-me` or `grill-with-docs` skills when he wants a plan stress-tested.
