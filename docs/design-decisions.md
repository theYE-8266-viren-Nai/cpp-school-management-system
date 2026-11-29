# Design decisions

## Evidence and interpretation

Observed design prioritizes direct console interaction and basic file I/O. Retrospective trade-off: straightforward for learning, but poor separation of persistence and identity controls.

## Source anchors

- [diceRolling.cpp](../diceRolling.cpp) — Console workflows and persistence.
- [diceRolling.vcxproj](../diceRolling.vcxproj) — Visual Studio build project.
- [timetable.bin](../timetable.bin) — Tracked timetable artifact.

## Trade-offs visible in the implementation

- Credentials are stored in plaintext files; their values were not copied into documentation.
- Visual Studio caches, object files and executables are tracked.
- The monolithic source demonstrates coursework; it is not an appropriate school records system for real users.

## Proposed improvement

Document the educational scope and contribution; exclude tracked records and generated outputs in a separately approved cleanup.

This proposal is retrospective reviewer analysis, not an accepted roadmap or an implemented feature. No record proving a comparison with unspecified alternative technologies was found in the reviewed material. Existing project guides remain the source for any explicitly documented original rationale.
