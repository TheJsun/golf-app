# 0002 Pose estimation runs on-device, after capture

Status: accepted (2026-12-04)

## Context
Options considered:
- A. Server: upload the clip and process it in Python. Reuses old code, but uploading 1080p clips over range 4G is slow or fails, so replay isn't instant.
- B. On-device, live on every camera frame. Best UX, but heat, battery and dropped frames on mid-range Android.
- C. On-device, after capture: record the swing, then run pose over the saved clip.

## Decision
Option C. Replay plays the video straight away while landmarks compute in the background, and the overlay appears a few seconds later. Auto-capture uses a separate low-rate trigger (see 0004).

The pose model is MediaPipe Pose Landmarker or a BlazePose TFLite model, used from an Expo development build (not Expo Go) with `react-native-vision-camera`.

Week-1 spike, run on the Galaxy A73 (Snapdragon 778G): pose over a 3 second, 60fps clip must take under about 10 seconds. If it fails, fall back to option A.

## Consequences
Works offline with no hosting. Replay is instant even before analysis finishes. Native ML setup in React Native is the main early risk, which is why the spike comes first. Revisit if the spike fails or if processing time on testers' phones is much worse than on the A73.
