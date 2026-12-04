# 0001 v1 scope: Android friends beta by February

Status: accepted (2026-12-04)

## Context
The project has two goals that pull apart: a portfolio piece to demo in interviews, and an app real golfers use at the range. A pure portfolio build could reuse a server pipeline and ship in weeks. A public release needs store review, payments, accounts and both platforms. Jason is solo, has about 15 hours a week, owns a Samsung Galaxy A73 (Android) and no iPhone, and wants v1 done before February 2027.

## Decision
v1 is done when Jason and 3 to 5 friends can each use the app for a full range session on their own Android phones. It ships as an APK through Play Console internal testing.

- Android only. The code stays cross-platform (Expo), but iOS waits until there is an iPhone to test on.
- No accounts, payments or pricing in v1. Pricing is decided before a public release, starting from the research range ($8 to $12 a month).
- Swing videos and landmarks never leave the phone.
- The May 2026 `swingiq` prototype is reference only. No code is ported from it.
- The name stays open. "SwingIQ" is a working title.

## Consequences
Forces the real-user problems (capture reliability, trust, speed) without store and billing work. iOS needs a later testing pass and a $99 USD a year Apple Developer account. Revisit if a public launch date is set, or if beta testers mostly use iPhones.
