> Copied from `TheJsun/swingiq` (SWINGIQ_PLAN.md, May 2026 prototype). Kept for reference. Where it conflicts with `docs/research/market-research-2026-12.md`, see the open decisions in `CLAUDE.md`.

# SwingIQ — Product Implementation Plan

## Context

SwingIQ is a mobile-first AI coaching app that gives casual golfers instant, affordable swing feedback using computer vision and pose estimation. Phase 1 (the ML pipeline) is partially complete — the core pipeline works end-to-end with 4 of 10 planned fault detectors. This plan covers completing Phase 1, building the backend API, building the mobile app, deploying, and iterating.

This plan is aligned with `SwingIQ_Architecture_v2.md` with the following deviations based on critical review:

| Decision | Architecture Doc | This Plan (revised) | Rationale |
|----------|-----------------|---------------------|-----------|
| Camera angles | Face-on + DTL at MVP | Face-on only for MVP | Current pipeline is built for face-on. DTL requires fundamentally different geometry for most faults. Deferred to Phase 3 stretch goal. |
| User accounts | Yes (MVP) | No (deferred to Phase 5) | Anonymous device-ID analysis ships faster. Accounts add auth complexity without core value for early validation. |
| Task queue | Celery + Redis | FastAPI BackgroundTasks | Eliminates 2 extra services to deploy. Sufficient for single-server early scale. Migrate to Celery when needed. |
| Processing speed | ~45-60s (full frame) | ~25-30s (frame skipping) | Process every 2nd frame, interpolate landmarks for skipped frames. Cuts latency in half with minimal accuracy loss. |
| Monetisation | Freemium ($4.99/mo) | Free | Removed for now. Focus on validation and user acquisition first. |

---

## Current State

| Component | Status | File |
|-----------|--------|------|
| Pose extractor (MediaPipe) | Done | `pipeline/extractor.py` |
| Swing phase segmenter | Done | `pipeline/segmenter.py` |
| Fault detector framework | Done | `pipeline/faults/base.py` |
| Fault A — Early Extension | Done | `pipeline/faults/early_extension.py` |
| Fault B — Loss of Posture | Done | `pipeline/faults/loss_of_posture.py` |
| Fault C — Sway / Slide | Done | `pipeline/faults/sway_slide.py` |
| Fault D — Chicken Wing | Done | `pipeline/faults/chicken_wing.py` |
| Fault E — Over-the-Top | Not built | — |
| Fault F — Reverse Pivot | Not built | — |
| Fault G — Flat Shoulder Plane | Not built | — |
| Fault H — Casting / Early Release | Not built | — |
| Fault I — Excessive Head Movement | Not built | — |
| Fault J — Trail Arm Collapse | Not built | — |
| Video renderer | Done | `pipeline/renderer.py` |
| CLI entry point | Done | `analyse.py` |
| Tests | Done | `tests/test_extractor.py`, `test_segmenter.py`, `test_faults.py` |

---

## Phase 1 — Complete the Fault Library

**Goal**: Implement the remaining 6 fault detectors (E–J) to complete the full 10-fault library.

All detectors follow the established pattern: subclass `FaultDetector`, implement `detect()`, override `_feedback()`, call `register()`.

### Fault E — Over-the-Top Swing Path

| | |
|---|---|
| **File** | `pipeline/faults/over_the_top.py` |
| **Phases** | Transition, Downswing |
| **Detection** | At transition, lead shoulder (LM 11) x-displacement outpaces hip rotation ratio. Shoulders moving outward before hips rotate = outside-in path. |
| **Impact** | Slice, pull, steep divots |
| **Renderer** | Joint mapping pre-wired: `[LM.LEFT_SHOULDER, LM.RIGHT_SHOULDER]` |

### Fault F — Reverse Pivot

| | |
|---|---|
| **File** | `pipeline/faults/reverse_pivot.py` |
| **Phases** | Backswing, Transition |
| **Detection** | Hip midpoint x should move trail-side during backswing. If it moves lead-side, weight is shifting wrong. Confirm with shoulder tilt (trail shoulder should be lower at top). |
| **Impact** | Fat shots, loss of power |
| **Renderer** | Joint mapping pre-wired: `[LM.LEFT_HIP, LM.RIGHT_HIP]` |

### Fault G — Flat Shoulder Plane

| | |
|---|---|
| **File** | `pipeline/faults/flat_shoulder.py` |
| **Phases** | Backswing |
| **Detection** | Shoulder tilt angle = y-difference between LM 11 and LM 12. At backswing apex, tilt should be >35 degrees from horizontal. Below that = too flat. |
| **Impact** | Inside-out path, blocks/pushes |
| **Renderer** | Need to add joint mapping: `[LM.LEFT_SHOULDER, LM.RIGHT_SHOULDER]` |

### Fault H — Casting / Early Release

| | |
|---|---|
| **File** | `pipeline/faults/casting.py` |
| **Phases** | Transition, Downswing |
| **Detection** | Track angle between upper arm and forearm (LM 11 to 13 to 15). Wrist unhinge should occur at/after hip-height. If angle opens too early = casting. |
| **Impact** | Major distance loss, thin contact |
| **Renderer** | Joint mapping pre-wired: `[LM.LEFT_WRIST, LM.RIGHT_WRIST]` |

### Fault I — Excessive Head Movement

| | |
|---|---|
| **File** | `pipeline/faults/head_movement.py` |
| **Phases** | Backswing through Impact |
| **Detection** | Nose (LM 0) x/y displacement from address baseline. Fault if displacement >6% of frame width between backswing apex and impact. |
| **Impact** | Inconsistent contact, whiffs |
| **Renderer** | Joint mapping pre-wired: `[LM.NOSE]` |

### Fault J — Trail Arm Collapse (Flying Elbow)

| | |
|---|---|
| **File** | `pipeline/faults/trail_arm_collapse.py` |
| **Phases** | Backswing, Transition |
| **Detection** | Trail elbow (LM 14) x-displacement relative to trail shoulder (LM 12). Elbow should not protrude more than 15% of torso width laterally at backswing apex. |
| **Impact** | Club plane disruption, steep approach |
| **Renderer** | Need to add joint mapping: `[LM.RIGHT_ELBOW, LM.RIGHT_WRIST]` |

### Supporting changes

- Update `pipeline/faults/__init__.py` — add imports for all 6 new modules
- Update `pipeline/renderer.py` — add `FAULT_JOINTS` entries for Faults G and J
- Update `tests/test_faults.py` — add unit tests for each new detector
- Update `pipeline/extractor.py` — add frame skipping option (`frame_step` parameter, interpolate landmarks for skipped frames)

### Validation strategy

- Collect 15-20 swing videos: mix of YouTube golf swings + self-recorded at the driving range
- Manually label each video with ground truth faults
- Run all 10 detectors and measure false positive rate
- Target: <20% false positive rate per swing session
- Calibrate thresholds iteratively against the labelled dataset

---

## Phase 2 — Backend API

**Goal**: Wrap the ML pipeline in a FastAPI service. A `curl` command can upload a video and receive structured JSON feedback + annotated video URL.

### Project structure

```
backend/
├── main.py              # FastAPI app, CORS, lifespan
├── config.py            # pydantic-settings (S3_BUCKET, etc.)
├── schemas.py           # Pydantic request/response schemas
├── storage.py           # S3 / local file abstraction
├── processing.py        # BackgroundTasks wrapper around pipeline
├── database.py          # SQLAlchemy + SQLite
├── Dockerfile
├── docker-compose.yml
└── routers/
    ├── analyse.py       # POST /api/v1/analyse
    └── results.py       # GET /api/v1/results/{job_id}
```

### API endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/analyse` | Accept video upload (multipart/form-data), validate constraints, process in background, return `job_id` |
| `GET` | `/api/v1/results/{job_id}` | Poll job status. Returns full results on completion. |
| `GET` | `/api/v1/history?device_id=X` | List past analyses for a device (paginated) |
| `DELETE` | `/api/v1/results/{job_id}` | Delete analysis record + associated media |
| `GET` | `/health` | Health check for load balancer / uptime monitor |

### Video validation constraints

- Max duration: 60 seconds
- Max file size: 200MB
- Accepted formats: mp4, mov
- Reject with 422 and clear error message if violated

### Response schema (on completion)

```json
{
  "job_id": "uuid",
  "status": "complete",
  "swing_phases": [
    {"name": "SETUP", "start_frame": 0, "end_frame": 24}
  ],
  "faults": [
    {
      "id": "early_extension",
      "name": "Early Extension",
      "severity": "medium",
      "phase": "downswing",
      "feedback": "Your hips are moving toward the ball...",
      "tip": "Drill: place a foam pool noodle..."
    }
  ],
  "overlay_video_url": "https://s3.../annotated.mp4",
  "processed_at": "2026-05-13T..."
}
```

### Processing pipeline (server-side)

1. Receive video, validate constraints
2. Store raw video to S3 / local with `job_id` as key
3. Trigger `BackgroundTasks` to run pipeline:
   - Download video from storage
   - Run `PoseExtractor.extract()` (with frame skipping)
   - Run `SwingSegmenter.segment()`
   - Run `all_detectors()`
   - Run `Renderer.render()`
   - Upload annotated video to storage
   - Save results JSON to database
   - Update status to `complete`
4. Client polls `GET /api/v1/results/{job_id}` until complete

### Database (MVP)

- SQLite via SQLAlchemy
- Single table: `swings` (id, job_id, device_id, status, camera_angle, results_json, video_url, overlay_url, created_at, completed_at)
- Migrate to PostgreSQL at ~100 users

### Dependencies to add

`fastapi`, `uvicorn[standard]`, `python-multipart`, `pydantic-settings`, `sqlalchemy`, `alembic`, `boto3`

---

## Phase 3 — React Native Mobile App

**Goal**: A working mobile app on iOS and Android that a real golfer can use to record, upload, and view their swing analysis.

### Technology stack

| Component | Library | Purpose |
|-----------|---------|---------|
| Framework | React Native (Expo SDK 51+) | Cross-platform iOS + Android |
| Camera | `expo-camera` | Landscape video recording at 30+ fps |
| Video Picker | `expo-image-picker` | Upload from camera roll |
| Video Playback | `expo-av` | Annotated overlay video playback |
| HTTP Client | `axios` + `@tanstack/react-query` | API calls, polling, caching |
| Navigation | React Navigation v6 | Stack + Tab navigation |
| State | `zustand` | Lightweight global state |
| Styling | NativeWind (Tailwind CSS) | Consistent design tokens |
| Secure Storage | `expo-secure-store` | Device ID persistence |

### Screen architecture

| Screen | Purpose |
|--------|---------|
| HomeScreen | Recent analyses, "Analyse My Swing" CTA button |
| RecordScreen | Full-screen landscape camera with setup guide overlay |
| UploadScreen | Video preview, confirm clip, submit button |
| ProcessingScreen | Animated skeleton loader, polls API every 2 seconds |
| ResultsScreen | Tabbed view: Faults List / Skeleton Video / Metrics |
| FaultDetailScreen | Full fault explanation, severity badge, embedded drill |
| HistoryScreen | Reverse-chronological list with fault summary chips |

### Core user flows

**Record and Upload:**
1. Home screen — tap "Analyse My Swing"
2. Choose: record live (expo-camera, landscape) or pick from gallery
3. Preview clip, confirm
4. Upload with progress bar
5. Processing screen with animation, poll every 2s
6. Navigate to Results on completion

**Results:**
- Annotated video player at top
- Fault cards below: name + severity colour badge + feedback + drill tip
- No faults = congratulatory message
- Tap card for FaultDetailScreen with full explanation

**History:**
- List of past swings: date, fault count, severity summary
- Tap to view full results
- Swipe to delete

### In-app recording guidance

Before recording starts, display setup tips:
- Camera at hip height, 8-12 feet from golfer
- Face-On view: camera directly facing golfer's chest
- Full body visible — head to feet in frame
- Good lighting, avoid backlit conditions
- Landscape orientation

### UX principles for casual golfers

- Large tap targets, minimal text
- No golf jargon in UI chrome (keep it in coaching tips only)
- Severity colours: green (all good), yellow (LOW), orange (MEDIUM), red (HIGH)
- 3-screen onboarding walkthrough (filming tips)
- Golf-themed loading animation during processing

### DTL stretch goal

If time permits before launch:
- Add camera angle selector (Face-On / Down-the-Line)
- DTL-specific fault analysis in the pipeline
- Defer if it risks delaying MVP launch

---

## Phase 4 — Deployment and Distribution

### Backend deployment

- **Platform**: Railway or Render (auto-deploy from GitHub, simple pricing)
- Dockerised: single container running FastAPI + BackgroundTasks
- Environment variables: `DATABASE_URL`, `S3_BUCKET`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
- Important: MediaPipe requires system deps in Docker (`libgl1-mesa-glx`, `libglib2.0-0`) — test Docker build early

### Video storage (AWS S3)

- Dedicated bucket with 90-day lifecycle policy (auto-delete to control costs)
- Pre-signed URLs for video download (don't proxy through API server)
- Max upload: 200MB

### Database

- SQLite on Railway persistent volume for MVP
- Migrate to Railway managed PostgreSQL at ~100 users

### Mobile distribution

- Expo EAS Build for iOS and Android
- TestFlight (iOS) + internal testing track (Android) for beta
- Beta test with 5-10 real golfers before public launch
- Expo EAS Update for OTA JavaScript updates (no app store review needed)

---

## Phase 5 — Iteration and Growth

| Feature | Description |
|---------|-------------|
| LLM-augmented feedback | Pass fault results + metrics to Claude (Anthropic API) for personalised coaching notes. Prompt: explain cause-and-effect, provide 2-3 progressive drills for beginners. |
| User accounts + cloud sync | Email/password auth (JWT), sync swing history across devices |
| Swing score + progress tracking | 1-10 score from fault count + severity. Score trend chart. Per-fault frequency tracking. |
| Push notifications | "Your swing analysis is ready!" via Expo Notifications + Expo Push API |
| DTL camera angle | If not done in Phase 3 — add down-the-line analysis support |
| Left-handed golfer support | User setting for handedness, swap lead/trail landmark indices in all fault detectors |
| On-device ML inference | Explore MediaPipe Tasks for on-device pose extraction to eliminate video upload |
| Expand fault library | Setup faults, grip detection, tempo analysis — new modules slot into existing registry |

---

## Technical Risks and Mitigations

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| Pose detection fails on fast swings (motion blur) | MEDIUM | Request 60fps recording; landmark smoothing already in segmenter |
| False positives erode user trust | HIGH | Conservative thresholds, confidence scoring, only surface faults with >70% confidence |
| Video upload too slow on mobile data | MEDIUM | Client-side H.264 compression before upload; target <20MB per clip |
| MediaPipe accuracy varies by clothing/skin tone | LOW | Test across diverse videos; visibility score gating on landmarks |
| Server processing too slow (>30s) | MEDIUM | Frame skipping (every 2nd frame); async with progress feedback |
| Golfer not fully in frame | HIGH | Recording guide overlay in camera UI; validate detection rate before processing |
| MediaPipe Docker build fails | MEDIUM | Test Docker build in Phase 2 before writing other backend code; pin system deps |

---

## Success Metrics

### Technical KPIs

- Fault detection precision: >80% on labelled test set
- False positive rate: <15% per swing session
- End-to-end latency: <45 seconds from upload to results (target: <30s with frame skipping)
- Pose extraction success rate: >95% on in-spec videos

### Product KPIs

- Day-7 retention: >40% of new users return
- Analyses per active user per month: >4
- App Store rating: >=4.2 / 5.0

---

## Build Order Summary

| Order | What | Estimated Effort |
|-------|------|-----------------|
| 1 | Phase 1: Remaining 6 fault detectors + frame skipping + validation | 1-2 weeks |
| 2 | Phase 2: FastAPI backend + S3 storage + Docker | 1-2 weeks |
| 3 | Phase 3: Mobile app core (record, upload, results) | 2-3 weeks |
| 4 | Phase 4: Deploy backend + beta test with real golfers | 3-5 days |
| 5 | Phase 3 continued: History, polish, onboarding, DTL stretch | 1-2 weeks |
| 6 | Phase 5: LLM feedback, accounts, scoring, notifications | Ongoing |
