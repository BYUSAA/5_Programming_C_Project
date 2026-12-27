# Test results and verification record

## Verification status for this destination repository

The five-project source tree was migrated into `BYUSAA/5_Programming_C_Project` on 27 December 2026. Historical test results from the previous repository are not counted as a successful run for this destination.

Last successful automated verification: **27 December 2026**.

## Final automated verification

**Verification snapshot:** GitHub Actions run [#52169019607](https://github.com/BYUSAA/5_Programming_C_Project/actions/runs/52169019607); source commit [b8093a17eaf88c47f176da3fac17b0ac8b946088](https://github.com/BYUSAA/5_Programming_C_Project/commit/b8093a17eaf88c47f176da3fac17b0ac8b946088); evidence commit [f7e8c789e64a3e975cd5f6ff74b88f5f829967b2](https://github.com/BYUSAA/5_Programming_C_Project/commit/f7e8c789e64a3e975cd5f6ff74b88f5f829967b2).

**Destination CI status:** PASS - all required destination workflow jobs and report/evidence publication completed successfully.

## Test coverage

### C applications — Projects 3–5

The root Makefile builds the C applications with strict C11 compiler settings. The unit/integration suites and sanitizer job are intended to cover:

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
- Update this file and `docs/evidence_index.md` only when the relevant manual checks have genuinely been completed.

A passing CI run verifies only the tests executed on clean GitHub runners. It does not prove that the student's desktop or live Wokwi session was operated and cannot guarantee a particular grade.
