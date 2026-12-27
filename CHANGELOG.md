# Change log

## 27 December 2026 — destination repository alignment

- Aligned repository identity, project overview and submission instructions with `BYUSAA/5_Programming_C_Project`.
- Reframed the documentation around the five-project Programming C summative while accurately identifying Arduino C++ and Bash components.
- Strengthened the explanation of C11 outcomes in Projects 3–5: structures, pointers, dynamic memory, algorithms, file I/O, callbacks, POSIX threads and testing.
- Renamed the final report deliverables to `5_Programming_C_Project_Report.docx` and `5_Programming_C_Project_Report.pdf`.
- Updated report automation and CI publication paths to use the destination repository and new report filenames.
- Kept the migrated source implementations and behavior unchanged during repository identity cleanup.
- Preserved genuine commit chronology. Changes are recorded as separate, meaningful file-level commits rather than artificial or duplicate history.

## 27 December 2026 — Wokwi simulator refresh

- Set the supplied Wokwi project as the primary Project 1 simulator.
- Added the live project link to the root README, Project 1 guides and Windows PowerShell launcher.
- Updated the pin map, component inventory, simulation instructions, manual run guide and presentation/evidence references to describe the Wokwi circuit.
- Updated the CI Arduino compilation step to compile the synchronized Wokwi sketch.
- Kept the primary Arduino implementation and the uploaded Wokwi sketch unchanged because they already match byte-for-byte.
- Kept live simulation results pending; source compilation and diagram validation are not represented as proof of a live Wokwi run.
- Preserved the existing Git history. Earlier commits are not backdated or rewritten.
