# Architecture

Reviewed 29 November 2026 at `893bb7a98a82`.

A Windows C++ console school-management exercise using flat files for registration data and a binary timetable.

## Component and data flow

```mermaid
flowchart LR
  U["Console menus"] --> C["C++ workflow"] --> F["Text records and binary timetable"]
```

- [diceRolling.cpp](../diceRolling.cpp) — Console workflows and persistence.
- [diceRolling.vcxproj](../diceRolling.vcxproj) — Visual Studio build project.
- [timetable.bin](../timetable.bin) — Tracked timetable artifact.

## Runtime and dependencies

C++, Windows API, Visual Studio/MSVC, local text and binary files.

The source includes Windows.h. Inspect the project configuration before building; use synthetic local files and do not execute the tracked prebuilt binaries for verification.

## Boundaries and limitations

- Credentials are stored in plaintext files; their values were not copied into documentation.
- Visual Studio caches, object files and executables are tracked.
- The monolithic source demonstrates coursework; it is not an appropriate school records system for real users.

See [security](security.md) for trust boundaries and [design decisions](design-decisions.md) for trade-offs.
