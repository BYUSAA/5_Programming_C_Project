# Test results and verification record

## Verification status for this destination repository

This repository was migrated from the previous summative repository on 27 December 2026. The migrated source tree and its documentation are present in this destination. Previous successful CI results belong to the source repository and are historical evidence only; they are **not** represented as a successful workflow run for this destination.

The first successful GitHub Actions run triggered in `BYUSAA/5_Programming_C_Project` must be recorded here after it completes. Until then, destination-repository CI status is **pending verification**.

## Test coverage to be run

### C applications — Projects 3–5

The Makefiles and shared root Makefile build the C applications with strict C11 compiler settings. The test suites and sanitizer job are intended to cover:

- Structures, dynamic arrays, pointer ownership and cleanup.
- CRUD operations, duplicate/invalid input handling and boundary conditions.
- Search, sort, aggregation, report generation and persistence.
- Allocation and file-operation failures without silent data corruption.
- Function-pointer dispatch and callback behavior in Project 4.
- Thread creation/join behavior, per-file output and error paths in Project 5.

### Project 2 — Linux System Health Manager

The Bash checks cover syntax, menu startup/exit, system information, CPU/memory/disk sampling, threshold validation, process search and safety, log viewing, and health-report generation.

### Project 1 — Arduino Occupancy Monitor

The CI checks validate static sketch requirements, Wokwi diagram structure, synchronized sketch copies and Arduino Uno compilation.

**Not covered by CI:** manually operating the live Wokwi circuit, LCD rendering, button behavior, LED behavior and Serial Monitor in the student's own browser session. Those remain manual assessment activities.

## Evidence provenance

The central `evidence/screenshots/` folder contains CI-generated terminal renderings. They are derived from application output captured on a GitHub runner; they are not screenshots of the student's Surface. The Project 1 wiring reference is a generated concept image, not a live Wokwi capture.

The `evidence/demo video/automated_demo_preview.mp4` is a short silent preview. It is not the individual 10–15-minute narrated presentation.

## Manual checks still required

- Run the live Wokwi project and capture genuine screenshots of the circuit, LCD, buttons, LEDs, boundary cases and Serial Monitor.
- Run Projects 2–5 from the student's own Windows Surface/Ubuntu WSL environment and capture personal terminal screenshots.
- Perform or record the required individual 10–15-minute presentation, covering all five projects.
- After the destination workflow completes, record its actual run URL, source commit and evidence commit here.
- Update this file and `docs/evidence_index.md` only when the relevant checks have genuinely been completed.

A passing CI run verifies the tests executed on clean GitHub runners. It does not prove that the student's desktop or live Wokwi session was operated and cannot guarantee a particular grade.
