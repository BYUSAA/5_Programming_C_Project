# 5 Programming C Projects — Summative Overview

**Student:** Byusa M Martin De Poles  
**Student ID:** 811201785  
**Repository:** https://github.com/BYUSAA/5_Programming_C_Project

## Assessment scope

This individual five-part summative combines practical systems work with a strong C programming focus. Projects 3–5 are implemented in C11 and demonstrate the assessment's core C outcomes: structures, pointers, dynamic memory management, algorithms, file I/O, function pointers, callbacks, POSIX threads, testing and error handling. Project 1 uses Arduino C++ for an embedded occupancy monitor, while Project 2 uses Bash for Linux resource and process monitoring.

| Project | Main programming focus | Environment |
|---|---|---|
| 1. Smart Occupancy Monitoring | Embedded state management, I/O, LCD/LED control, structures, pointers, memory allocation and non-blocking timing | Arduino Uno + Wokwi |
| 2. Linux System Health Manager | Shell programming, process/resource interfaces, validation, logging and safe process management | Ubuntu Linux / WSL 2 |
| 3. Student Academic Records | C11 structures, nested dynamic arrays, pointers, CRUD, search/sort algorithms, analytics and persistence | GCC on Ubuntu/WSL |
| 4. Sales Transaction Processing | C11 structures, function-pointer dispatch, callbacks, dynamic memory, sorting/searching and reports | GCC on Ubuntu/WSL |
| 5. Multi-threaded Document Analyzer | C file I/O, POSIX threads, worker lifecycle, per-file results, reporting and error handling | GCC + pthreads on Ubuntu/WSL |

## C programming outcomes

The C-focused projects are designed to make the following implementation decisions visible and explainable:

- **Data representation:** structures and related records model students, courses, sales transactions and document-analysis results.
- **Pointer ownership:** dynamic arrays and allocated strings have explicit ownership, capacity and cleanup rules.
- **Memory safety:** allocation failures, invalid inputs, boundary conditions and cleanup paths are exercised by tests and sanitizers.
- **Algorithms:** searching, sorting, matching and aggregation are implemented and tested against representative data.
- **File handling:** sample inputs, persistent records and generated reports are kept separate; invalid or incomplete data is handled without silently corrupting stored records.
- **Callbacks and concurrency:** Project 4 uses function pointers/callbacks; Project 5 creates and joins worker threads while managing per-file output.
- **Verification:** strict C11 compilation, unit/integration tests and AddressSanitizer/UndefinedBehaviorSanitizer support regression checking.

## Design principles

- Each project is independent and can be built/run separately.
- Source code is split into focused modules with public interfaces in headers or shell libraries.
- Sample data is fictional and committed; runtime databases, logs and generated reports remain local.
- Validation occurs before records are mutated or serialized.
- Automated tests use temporary directories to avoid changing sample fixtures.
- Build products and generated runtime output are excluded from version control.

## Project 1 simulator

The supplied [Wokwi occupancy project](https://wokwi.com/projects/484587573021609985) is the primary Project 1 simulator. Checked-in diagram and sketch files live in `Project_1_Arduino_Occupancy/wokwi/`. CI validates the JSON, verifies sketch synchronization and compiles the Arduino Uno target. These checks do not establish that the live browser simulation has been operated.

## Assessment evidence boundary

CI-generated terminal images are reproducible outputs from GitHub runners, not screenshots of the student's Surface. The Project 1 wiring reference is a generated design image, not a live Wokwi screenshot. The short silent MP4 is a preview, not the required individual narrated presentation. Genuine manual Wokwi and Windows/WSL captures remain separate submission requirements.
