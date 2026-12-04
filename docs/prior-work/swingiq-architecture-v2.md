> Copied from `TheJsun/swingiq` (SwingIQ_Architecture_v2.md, May 2026 prototype). Kept for reference. Where it conflicts with `docs/research/market-research-2026-12.md`, see the open decisions in `CLAUDE.md`.

⛳

**SwingIQ**

*AI Golf Swing Analysis*

  Product Architecture & Technical Blueprint  

Version 1.0  •  MVP Roadmap

# **1\. Executive Summary**

SwingIQ is a mobile-first AI coaching application that gives casual and beginner golfers instant, affordable feedback on their swing mechanics. By leveraging computer vision and pose estimation running on commodity hardware, SwingIQ delivers insights previously available only through expensive professional coaching sessions or high-end hardware systems costing thousands of dollars.

The application works by analysing a short video clip of the user's swing, extracting a full-body pose skeleton frame-by-frame, segmenting the swing into phases, and detecting common fault patterns through rule-based geometric analysis. Feedback is then presented in plain language alongside an annotated skeleton overlay video.

| GOAL | Democratise golf coaching by delivering $0 swing analysis with smartphone-grade hardware, targeting the 60M+ recreational golfers globally who never hire a coach. |
| :---: | :---- |

# **2\. Product Overview**

## **2.1  Problem Statement**

* Professional coaching: $80–$250 per session

* Entry-level launch monitors (Rapsodo, Garmin): $500–$1,500

* Premium systems (TrackMan, Foresight): $3,000–$18,000

* Casual golfers lack affordable, actionable feedback loops

## **2.2  Solution**

SwingIQ uses a phone camera and free open-source ML models to deliver the most impactful feedback at near-zero cost. The system is designed around an extensible fault library — covering the full range of detectable swing errors, from common beginner mistakes to more subtle biomechanical faults — with each fault implemented as a self-contained module that can be added, tuned, or disabled independently.

## **2.3  Target User**

* Recreational golfers with 0–15 handicap

* Beginners who have had 1–5 lessons but no ongoing coaching

* Budget-conscious players unwilling to spend \>$50/month on coaching tech

* Age range: 18–55, comfortable with smartphone apps

## **2.4  MVP Feature Set**

1. Record or upload a swing video (face-on or down-the-line angle)

2. Extract golfer pose skeleton using MediaPipe (33 landmarks per frame)

3. Automatically segment swing phases: setup → backswing → transition → downswing → impact → follow-through

4. Detect swing faults across an extensible fault library (see Section 4\) — initial set covers 10+ common errors, with more added over time

5. Generate human-readable feedback per detected fault

6. Render annotated skeleton overlay video for playback

# **3\. System Architecture**

## **3.1  High-Level Overview**

The system is composed of three major layers that communicate via a REST API. Each layer is independently deployable and testable.

| Layer | Technology | Responsibility |
| :---- | :---- | :---- |
| 📱 Mobile App | React Native (Expo) | Video capture, upload, result display, skeleton playback |
| 🔌 Backend API | Python / FastAPI | Request handling, job queuing, result storage |
| 🧠 ML Pipeline | MediaPipe \+ NumPy \+ OpenCV | Pose extraction, swing segmentation, fault detection, feedback generation |

## **3.2  Data Flow**

The end-to-end flow from video capture to feedback delivery follows these steps:

| \# | Stage | Detail |
| :---- | :---- | :---- |
| 1 | Capture | User records swing in app (rear camera, landscape). Min 30fps, 720p recommended. |
| 2 | Upload | App compresses video (H.264) and POSTs multipart/form-data to /api/v1/analyse |
| 3 | Pose Extraction | MediaPipe Pose processes each frame → 33 (x,y,z,visibility) landmark arrays stored as JSON |
| 4 | Phase Segmentation | Rule-based classifier divides frames into: Setup, Backswing, Transition, Downswing, Impact, Follow-Through |
| 5 | Fault Detection | Geometric analyser checks all active fault modules across relevant phase windows |
| 6 | Feedback Gen | Template-based (MVP) or LLM-augmented feedback mapped to detected faults |
| 7 | Overlay Render | OpenCV renders skeleton \+ fault annotations onto original video frames |
| 8 | Response | API returns JSON payload with faults, feedback text, severity scores, and presigned overlay video URL |

## **3.3  API Contract**

### **POST /api/v1/analyse**

| REQ | Content-Type: multipart/form-data | Fields: video (binary), camera\_angle (face\_on | down\_the\_line), user\_id (optional) |
| :---: | :---- |

| RES | JSON: { job\_id, status, swing\_phases: \[{name, start\_frame, end\_frame}\], faults: \[{id, name, severity, phase, feedback, tip}\], overlay\_video\_url, processed\_at } |
| :---: | :---- |

### **GET /api/v1/results/{job\_id}**

*Polling endpoint for async jobs. Returns same schema as above with status: processing | complete | failed.*

# **4\. ML Pipeline — Fault Detection**

## **4.1  Pose Estimation: MediaPipe**

MediaPipe Pose (BlazePose GHUM) is the foundation of the analysis pipeline. It extracts 33 body landmarks per frame in real time, including 3D coordinates normalised to frame dimensions and a per-landmark visibility score (0.0–1.0). Key landmarks used for golf fault detection:

| Landmark | MediaPipe ID | Used For |
| :---- | :---- | :---- |
| Left/Right Hip | 23, 24 | Early extension, sway/slide detection |
| Left/Right Shoulder | 11, 12 | Loss of posture, posture angle |
| Left/Right Elbow | 13, 14 | Chicken wing detection |
| Left/Right Wrist | 15, 16 | Club path proxy, swing tempo |
| Left/Right Knee | 25, 26 | Lower body stability |
| Nose / Ear | 0, 7, 8 | Head position / posture reference |

## **4.2  Swing Phase Segmentation**

Phases are classified using heuristic rules derived from hip rotation angle, wrist height, and shoulder tilt trajectories. Each phase produces a frame range that scopes subsequent fault detection.

| Phase | Detection Signal | Fault Checks Active |
| :---- | :---- | :---- |
| Setup / Address | Minimal landmark movement for 10+ frames | Posture baseline captured |
| Backswing | Lead wrist rising, shoulders rotating away | Sway / Reverse Pivot |
| Top of Backswing | Wrist apex \+ max shoulder rotation | Posture, Reverse Pivot |
| Transition | Hips begin rotating toward target | Early Extension begins |
| Downswing | Rapid wrist descent \+ hip rotation | Early Extension, Over-the-Top |
| Impact | Wrist at hip height, minimal lateral movement | All faults evaluated |
| Follow-Through | Club extends past contact, weight transfer | Chicken Wing |

## **4.3  Fault Detection Library**

All faults are detected using rule-based geometric analysis implemented as independent, pluggable modules. Each module declares which swing phases it operates on, what landmarks it requires, and what thresholds trigger a fault — making the library trivially extensible. Thresholds are calibrated against reference swing data from validated coaching literature. The initial library covers 10 faults across four categories: hip mechanics, posture, arm/elbow mechanics, and swing path.

### **Fault A — Early Extension**

| 📐 | Definition: The hips move toward the golf ball (in the z-axis, or in 2D: toward the camera) during the downswing phase rather than rotating around the spine. |
| :---: | :---- |

* Capture hip midpoint (avg of landmarks 23 & 24\) at transition start → baseline\_hip\_z

* Monitor hip midpoint z-coordinate through downswing to impact

* FAULT triggered if: hip\_z\_delta \> threshold\_px (typically 4–6% of frame width)

* Severity \= delta magnitude mapped to LOW / MEDIUM / HIGH bands

### **Fault B — Loss of Posture**

| 📐 | Definition: The torso straightens upward during the downswing, meaning the golfer stands up out of their spine angle, losing the forward tilt established at address. |
| :---: | :---- |

* Calculate spine\_angle at address \= atan2(shoulder\_mid\_y \- hip\_mid\_y, shoulder\_mid\_x \- hip\_mid\_x)

* Recalculate spine\_angle at each downswing frame

* FAULT triggered if: |spine\_angle\_delta| \> 8 degrees from address baseline

* Uses both shoulder and hip midpoints for robust angle computation

### **Fault C — Sway / Slide**

| 📐 | Definition: The hips translate laterally (parallel to the target line) instead of rotating around the spine. Sway \= away from target on backswing. Slide \= toward target on downswing without rotation. |
| :---: | :---- |

* Baseline hip\_x\_midpoint at setup

* Track hip\_x displacement during backswing (sway) and downswing (slide)

* Sway FAULT: hip\_x moves away from target by \>5% frame width without corresponding shoulder rotation

* Slide FAULT: hip\_x moves toward target by \>5% frame width with rotation\_ratio \< 0.6 (hips outpacing shoulders)

### **Fault D — Chicken Wing**

| 📐 | Definition: The lead elbow (left elbow for a right-handed golfer) bends and lifts outward through and past impact instead of remaining relatively straight through the hitting zone. |
| :---: | :---- |

* Compute lead\_elbow\_angle \= angle at elbow landmark between shoulder → elbow → wrist vectors

* Establish baseline extension angle at impact reference frame

* FAULT triggered if: lead\_elbow\_angle \> 145° (sharp bend) AND elbow y-coordinate rises above wrist y-coordinate in follow-through

* Must occur in follow-through phase (not backswing) to avoid false positives

### **Fault E — Over-the-Top Swing Path**

* At transition, the lead shoulder (landmark 11\) moves outward (away from body centreline) before the hips have rotated

* FAULT triggered if: shoulder\_x displacement outpaces hip rotation ratio by threshold during transition frame window

* Results in a steep outside-in club path — a common cause of slices and pulls

### **Fault F — Reverse Pivot**

* Weight shifts to the lead side on the backswing (opposite to correct loading)

* Detected by measuring hip\_x\_midpoint displacement direction relative to target line during backswing — should move trail-side, not lead-side

* Confirmed by shoulder tilt direction at top of backswing (trail shoulder should be lower than lead shoulder)

### **Fault G — Flat Shoulder Plane (Backswing)**

* Shoulders rotate too horizontally during backswing — shoulder tilt angle (difference in y-coords between landmarks 11 and 12\) is insufficient at top of backswing

* FAULT triggered if: shoulder\_tilt\_angle at backswing apex is less than 35 degrees from horizontal

### **Fault H — Casting / Early Release**

* Wrist angle (elbow → wrist vector relative to forearm) releases too early in the downswing — wrists unhinge before impact zone

* Detected by monitoring the angle between upper arm and forearm vectors (landmarks 11→13→15) — unhinging should occur at or after hip-height frame

* Major cause of distance loss and thin shots; one of the most common amateur faults

### **Fault I — Excessive Head Movement**

* Head (nose landmark 0\) translates significantly from address position through impact — the head should remain relatively still as a pivot reference

* FAULT triggered if: nose\_x or nose\_y displacement exceeds 6% of frame width relative to address baseline between backswing apex and impact

### **Fault J — Trail Arm Collapse (Backswing)**

* Trail elbow (landmark 14\) flies excessively outward and upward during backswing — the classic "flying elbow" position that disrupts club plane

* Detected by measuring trail elbow x-displacement relative to trail shoulder (landmark 12\) — elbow should not protrude more than 15% of torso width laterally at backswing apex

## **4.4  Fault Library Summary**

The fault library is implemented as a registry of independent detector modules. Adding a new fault requires only implementing the FaultDetector interface and registering it — no changes to core pipeline code. The table below summarises the full initial library, categorised by biomechanical area.

| ID | Fault Name | Category | Phase(s) Detected | Primary Impact on Ball Flight |
| :---- | :---- | :---- | :---- | :---- |
| A | Early Extension | Hip Mechanics | Downswing, Impact | Inconsistent contact, hooks |
| B | Loss of Posture | Posture | Downswing, Impact | Thin/topped shots, reduced distance |
| C | Sway / Slide | Hip Mechanics | Backswing, Downswing | Fat shots, pushed/pulled shots |
| D | Chicken Wing | Arm / Elbow | Impact, Follow-Through | Weak fade/pull, distance loss |
| E | Over-the-Top Swing Path | Swing Path | Transition, Downswing | Slice, pull, steep divots |
| F | Reverse Pivot | Hip Mechanics | Backswing, Top | Fat shots, loss of power |
| G | Flat Shoulder Plane | Swing Path | Backswing | Inside-out path, blocks/pushes |
| H | Casting / Early Release | Arm / Elbow | Transition, Downswing | Major distance loss, thin contact |
| I | Excessive Head Movement | Posture | Backswing through Impact | Inconsistent contact, whiffs |
| J | Trail Arm Collapse (Flying Elbow) | Arm / Elbow | Backswing, Top | Club plane disruption, steep approach |

# **5\. Feedback Generation**

## **5.1  MVP: Template-Based Feedback**

For the MVP, each fault maps to a curated feedback template with three components: what the fault is, why it hurts the golfer's ball-striking, and the top drill to fix it. Templates are stored in a JSON config file allowing easy iteration without code changes.

| Fault | Severity | Example Feedback |
| :---- | :---- | :---- |
| Early Extension | HIGH | Your hips are thrusting toward the ball through impact. This blocks your arms and causes inconsistent contact. Drill: Place a foam pool noodle behind your hips at address and practise swinging without touching it. |
| Loss of Posture | MEDIUM | You're standing up out of your spine angle on the downswing. This raises your swing arc and causes thin or topped shots. Drill: 'Shirt button to the ball' — keep your sternum pointing at the ball through impact. |
| Sway / Slide | MEDIUM | Your hips are sliding laterally rather than rotating. This shifts your weight incorrectly and leads to fat or pushed shots. Drill: Swing with your right foot against a wall to prevent lateral sway. |
| Chicken Wing | LOW | Your lead elbow is collapsing post-impact. This reduces clubhead speed and causes a pull or weak fade. Drill: Swing with a glove tucked under your lead armpit to train extension through the ball. |

## **5.2  Phase 2: LLM-Augmented Feedback**

Post-MVP, fault detection results and pose metrics can be passed to Claude claude-sonnet-4-20250514 via the Anthropic API to generate personalised, context-aware coaching notes. The structured detection output serves as grounded data, while the LLM adds natural language coaching nuance.

| 🤖 | Prompt design: Provide detected faults, severity, and key metric values (e.g. hip\_z\_delta \= 18px). Ask the model to explain the cause-and-effect chain and provide 2–3 progressive drills matched to a beginner audience. |
| :---: | :---- |

# **6\. Mobile App — React Native**

## **6.1  Technology Stack**

| Component | Library / Tool | Purpose |
| :---- | :---- | :---- |
| Framework | React Native (Expo SDK 51\) | Cross-platform iOS \+ Android |
| Camera | expo-camera | Landscape video recording at 30+ fps |
| Video Picker | expo-image-picker | Upload from camera roll |
| Video Playback | expo-av | Annotated overlay video playback |
| HTTP Client | axios \+ react-query | API upload, polling, caching |
| Navigation | React Navigation v6 | Stack \+ Tab navigation |
| State | Zustand | Lightweight global state management |
| Styling | NativeWind (Tailwind) | Consistent design tokens |

## **6.2  Screen Architecture**

* Home Screen — entry point, recent analysis history, quick record CTA

* Record Screen — full-screen landscape camera, angle guide overlay, record / stop controls

* Upload Screen — video preview, confirm clip, camera angle selector (face-on / DTL), submit button

* Processing Screen — animated skeleton loader, progress indicator, polling every 2s

* Results Screen — tabbed view: Faults List / Skeleton Video / Metrics

* Fault Detail Screen — full explanation, severity badge, embedded drill video link

* History Screen — list of past analyses with fault summary chips

## **6.3  Recording Guidelines (In-App Prompts)**

The app will display contextual setup guidance before recording to maximise pose detection accuracy:

* Camera placed at hip height, 8–12 feet from golfer

* Face-On view: camera directly facing golfer's chest

* Down-the-Line (DTL) view: camera behind golfer aligned with target line

* Ensure full body is visible — head to feet in frame

* Good lighting, avoid backlit conditions

* Record 3–5 full swings for best results (MVP: first clean swing detected is analysed)

# **7\. Backend API**

## **7.1  Stack**

* Runtime: Python 3.11

* Framework: FastAPI (async, auto OpenAPI docs)

* Task Queue: Celery \+ Redis (async video processing jobs)

* Storage: AWS S3 (video input/output) or local filesystem for MVP

* Database: PostgreSQL (job records, results) or SQLite for MVP

* Containerisation: Docker \+ docker-compose for local dev

## **7.2  Endpoints**

| Method | Endpoint | Description |
| :---- | :---- | :---- |
| POST | /api/v1/analyse | Accept video upload, enqueue processing job, return job\_id |
| GET | /api/v1/results/{job\_id} | Poll job status and retrieve completed analysis result |
| GET | /api/v1/history/{user\_id} | Return list of past analysis sessions for a user |
| DELETE | /api/v1/results/{job\_id} | Delete analysis record and associated media |
| GET | /health | API health check (used by load balancer / uptime monitors) |

## **7.3  Processing Pipeline (Server-Side)**

7. Receive video → validate (max 60s, max 200MB, mp4/mov)

8. Store raw video to S3 / local disk with job\_id as key

9. Enqueue Celery task: analyse\_swing(job\_id, camera\_angle)

10. Worker: load video → run MediaPipe frame-by-frame → extract landmark sequences

11. Run phase segmenter → produces phase frame map

12. Run fault detectors → produces fault list with metrics

13. Generate feedback strings from fault results

14. Render skeleton overlay video with OpenCV → save output video

15. Store result JSON in DB, upload overlay video to S3

16. Update job status to complete — client polling returns full result

# **8\. Development Roadmap**

## **Phase 1 — Core ML Prototype (Weeks 1–3)**

| 🎯 | Goal: Prove the analysis pipeline works end-to-end on real golf video. No app, no API — just a Python script that takes a video file and prints faults to the console with annotated output video. |
| :---: | :---- |

* Set up Python environment: MediaPipe, OpenCV, NumPy

* Build frame extractor \+ pose landmark parser

* Implement swing phase segmenter (rule-based)

* Implement all fault detector modules (A–J initial library)

* Build OpenCV skeleton overlay renderer

* Test on 10–20 sample swing videos (YouTube, personal recordings)

* Calibrate fault detection thresholds — target \<20% false positive rate

## **Phase 2 — Backend API (Weeks 4–6)**

| 🎯 | Goal: Wrap the ML pipeline in a FastAPI service. A curl command can upload a video and receive structured JSON feedback \+ a video URL. |
| :---: | :---- |

* Scaffold FastAPI project with async endpoints

* Integrate Celery \+ Redis for async job processing

* Set up S3 bucket / local storage for videos

* Wire ML pipeline as a Celery task

* Add job status polling endpoint

* Write Postman / curl test suite

* Containerise with Docker

## **Phase 3 — React Native App (Weeks 7–12)**

| 🎯 | Goal: A working mobile app on iOS and Android that a real golfer can use to record, upload, and view their swing analysis. |
| :---: | :---- |

* Scaffold Expo project with navigation

* Build Record \+ Upload screens with expo-camera

* Integrate API client with job polling

* Build Results screen: fault cards \+ video player

* Add skeleton overlay video playback

* UX polish: onboarding, setup tips, loading states

* Beta test with 5–10 real golfers

* App Store / Play Store submission prep

## **Phase 4 — Iteration & Growth (Months 4–6)**

* Add LLM-powered personalised feedback (Anthropic API integration)

* Expand fault library further (setup faults, grip detection, tempo analysis) — new modules slot into existing registry with no pipeline changes

* Add swing history / progress tracking charts

* User accounts \+ cloud sync

* Explore on-device ML inference (MediaPipe Tasks) to remove server dependency

* Freemium monetisation: 3 free analyses/month, $4.99/month unlimited

# **9\. Technical Risks & Mitigations**

| Risk | Likelihood | Mitigation |
| :---- | :---- | :---- |
| Pose detection fails on fast swings (motion blur) | MEDIUM | Request 60fps recording option; apply landmark smoothing (Savitzky-Golay filter) |
| False positives erode user trust | HIGH | Conservative thresholds, confidence scoring, only surface faults with \>70% confidence |
| Video upload too slow on mobile data | MEDIUM | Client-side video compression before upload; target \<20MB per clip |
| MediaPipe accuracy varies by clothing/skin tone | LOW | Test across diverse user videos; add visibility score gating on landmarks |
| Server processing too slow (\>30s) | MEDIUM | GPU inference option (MediaPipe GPU delegate); async with progress feedback |
| Golfer not fully in frame | HIGH | Real-time frame validation in camera UI before recording begins |

# **10\. Success Metrics**

## **Technical KPIs**

* Fault detection precision: \>80% on labelled test set

* False positive rate: \<15% per swing session

* End-to-end latency: \<45 seconds from upload to results

* Pose extraction success rate: \>95% on in-spec videos

## **Product KPIs**

* Day-7 retention: \>40% of new users return

* Analyses per active user per month: \>4

* App Store rating: ≥4.2 / 5.0

* NPS score: \>30 at 3-month mark

# **Appendix A — Technology Decisions**

## **Why MediaPipe over OpenPose / AlphaPose?**

* Runs on CPU at real-time speeds — no GPU required on server for MVP

* Maintained by Google, excellent mobile support via MediaPipe Tasks

* 3D landmark estimation included without additional model

* Apache 2.0 licence — no commercial restrictions

## **Why FastAPI over Django REST Framework?**

* Native async support — critical for video upload handling

* Auto-generated OpenAPI docs accelerate mobile integration

* Lighter weight — easier to containerise and scale

## **Why React Native (Expo) over Flutter / Native?**

* Single codebase for iOS and Android — critical for 2-person team speed

* Expo camera \+ AV libraries mature and well-documented

* JavaScript/TypeScript — larger talent pool

* Expo Go enables rapid physical device testing without Xcode/Android Studio setup

*SwingIQ  •  Architecture Blueprint v1.0  •  Confidential*