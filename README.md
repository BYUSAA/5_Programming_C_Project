# 5 Programming C Projects — Summative

**Student:** Byusa M Martin De Poles  
**Student ID:** 811201785  
**Repository:** https://github.com/BYUSAA/5_Programming_C_Project  
**Project refresh:** 27 December 2026

A five-part individual programming summative focused on systems programming, low-level problem solving, data representation, algorithms, memory ownership, file handling, and reliable software testing. C is the central language in Projects 3–5; Project 1 applies embedded Arduino C++ and Project 2 provides a Linux/Bash systems-monitoring component.

## Assessment portfolio

| Project | Languages and core concepts | Entry point | Main evidence |
|---|---|---|---|
| 1. Smart Occupancy Monitoring | Arduino C++, embedded I/O, structures, pointers, dynamic allocation, state constraints and non-blocking timing | `Project_1_Arduino_Occupancy/src/occupancy_monitor.ino` | Wokwi circuit, LCD/LED states and Serial Monitor |
| 2. Linux System Health Manager | Bash, Linux process/resource interfaces, validation, logging and safe process management | `Project_2_Linux_Monitoring/scripts/system_monitor.sh` | CPU/memory/disk monitoring, process safety, logs and reports |
| 3. Student Academic Records | C11, structures, pointers, dynamic memory, CRUD, search/sort algorithms and file persistence | `Project_3_Student_Records/src/main.c` | Record lifecycle, academic analytics, persistence and tests |
| 4. Sales Transaction Processing | C11, structures, function pointers, callbacks, dynamic memory, algorithms and persistence | `Project_4_Sales_Management/src/main.c` | Function-pointer dispatch, callback workflows and reports |
| 5. Multi-threaded Document Analyzer | C11, file I/O, POSIX threads, worker lifecycle, synchronization and error handling | `Project_5_Document_Analyzer/src/main.c` | Concurrent document processing and per-file reports |

The portfolio's C programming emphasis is demonstrated most directly in Projects 3–5. The supporting embedded and Linux projects extend the assessment into systems-level programming environments without misrepresenting their implementation languages.

## Project 1 — Wokwi simulation

Open the live project:

**[Smart Occupancy Monitoring — open in Wokwi](https://wokwi.com/projects/484587573021609985)**

The checked-in simulator files are in `Project_1_Arduino_Occupancy/wokwi/`:

- `diagram.json` — Arduino Uno, LCD1602, entry/exit buttons, status LEDs, resistors and virtual wiring.
- `sketch.ino` — simulator sketch synchronized with the primary source.
- `libraries.txt` — LiquidCrystal dependency.

The primary source remains `Project_1_Arduino_Occupancy/src/occupancy_monitor.ino`. CI checks synchronization and compiles the Arduino Uno target; those automated checks are not a substitute for operating the live simulation.

## Documentation

- [Project overview](docs/project_overview.md)
- [Development setup](docs/development_setup.md)
- [Coding standards](docs/coding_standards.md)
- [Repository structure](docs/repository_structure.md)
- [Requirements traceability](docs/requirements_traceability.md)
- [Testing strategy](docs/testing_strategy.md)
- [Automated verification record](docs/test_results.md)
- [Evidence provenance index](docs/evidence_index.md)
- [Windows 11 Surface and WSL guide](docs/windows_surface_guide.md)
- [Manual run and evidence guide](docs/manual_run_and_evidence_guide.md)
- [Presentation script](docs/presentation/demonstration_script.md)
- [Presentation checklist](docs/presentation/demonstration_checklist.md)
- [Technical questions](docs/presentation/technical_questions.md)
- [Final submission checklist](docs/final_submission/submission_checklist.md)
- [Change history](CHANGELOG.md)

## Build and test — Ubuntu / WSL

Install the required tools:

~~~bash
sudo apt update
sudo apt install -y git build-essential make bash coreutils procps util-linux python3
~~~

From the repository root:

~~~bash
make all       # build the three C applications
make test      # run C unit/integration and Bash checks
make check     # run strict builds, syntax, static and integration checks
make sanitize-test  # run C tests with AddressSanitizer/UndefinedBehaviorSanitizer
make clean     # remove generated build products
~~~

## Windows PowerShell

From the repository root:

~~~powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\tools\windows\Run-Assessment.ps1 -Project check
~~~

Run an individual project using `-Project project1` through `-Project project5`. Project 1 opens the supplied Wokwi project; Projects 2–5 use Ubuntu/WSL as documented in the [Windows Surface guide](docs/windows_surface_guide.md).

## Engineering and testing principles

- Keep each project independently buildable and documented.
- Use strict compiler warnings for C11 projects.
- Validate input before mutating records or writing serialized data.
- Make pointer ownership, allocation, cleanup and error paths explicit.
- Keep algorithms and data structures understandable and testable.
- Use temporary test data and fictional committed fixtures.
- Do not commit runtime databases, binaries, private records, passwords or access tokens.
- Keep evidence provenance honest: generated CI renderings are not personal desktop screenshots.

## Automated verification and evidence

GitHub Actions builds and tests the C applications, runs Bash checks, validates the Wokwi diagram and synchronized sketch, compiles the Arduino Uno sketch, runs sanitizer checks and parses the Windows PowerShell helpers. CI does not operate the live Wokwi browser simulation or capture a student's personal desktop.

The central `evidence/` directory includes CI-generated program-output images and a short silent preview. These are supplementary artefacts, not personal Surface screenshots and not a substitute for the required individual presentation. Capture genuine Wokwi and Windows/Ubuntu evidence and complete the individual narrated demonstration described in the presentation guide.

## Final report

- [Technical report (DOCX)](docs/final_submission/5_Programming_C_Project_Report.docx)
- [Technical report (PDF)](docs/final_submission/5_Programming_C_Project_Report.pdf)

The report must identify this repository and reflect the latest verification run. Manual Wokwi observations and the individual presentation must only be marked complete after they have actually been performed.
