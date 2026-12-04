# 0009 Replay, slow motion and pose overlay

Status: accepted (2026-12-04)

## Context
Replay needs a skeleton overlay at key positions, slow motion and frame-by-frame. On Android, video seeking often snaps to the nearest keyframe, so a drawn skeleton can drift from the body underneath.

## Decision
- Record at 60fps, at 1080p, or 720p if processing is too slow. Confirm which modes the A73 really supports during the spike.
- Key positions (address, top, impact) are saved as JPEG stills with the skeleton drawn on, while frames are decoded for pose. They always line up and double as the evidence frames.
- During playback (normal speed or 0.25x), draw the skeleton with React Native Skia over the video, choosing landmarks by the player's current timestamp.
- Frame-by-frame steps by 16.7 ms and draws the landmark frame nearest the player's reported position, not the one we asked for.
- Week-2 spike on seek accuracy. Fallback: extract the roughly 1.5 second swing window (about 90 frames) as images and scrub through those.

## Consequences
Key positions are always correct and load instantly. Frame stepping may be slightly off until the spike proves seeking works. The image fallback costs storage per swing.
