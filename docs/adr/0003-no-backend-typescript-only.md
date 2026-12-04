# 0003 No backend, TypeScript only

Status: accepted (2026-12-04)

## Context
With pose on the phone (0002), fault detection could run on a thin server (landmarks sent as JSON), on the phone, or both with a Python lab kept for evaluation. A backend would cost 2 to 3 of the 8 weeks on hosting, auth and storage. A Python lab would mean two copies of every detector and possibly different landmarks from a desktop pose model.

## Decision
No backend in v1. All analysis runs on the phone in TypeScript. No Python.

Repo layout:

```
golf-app/
  app/               Expo + TypeScript
    src/analysis/    phases, detectors, session logic: pure TS, no React or native imports
  fixtures/          landmark JSON + labels per swing, pulled from the phone with adb
  scripts/           Node eval: runs src/analysis over fixtures, reports precision per labeller
  docs/
```

`src/analysis/` must stay free of React and native imports so Node scripts can run it. Session history lives in local SQLite (`expo-sqlite`).

## Consequences
We evaluate exactly what ships: the same pose model on the same phone, and the same detector code. Nothing to host and no privacy policy for uploaded video. History is lost if a tester uninstalls, and there is no cloud sync. Revisit when sync, accounts or a coach-sharing feature is needed.
