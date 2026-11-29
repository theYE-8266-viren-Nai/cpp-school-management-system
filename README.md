# C++ school-management learning project

A Windows C++ console school-management exercise using flat files for registration data and a binary timetable.

**Status:** Learning repository. Source reviewed on 29 November 2026 at `893bb7a98a82`. This status does not imply production readiness.

[Architecture](docs/architecture.md) · [Development log](docs/development-log.md) · [Design decisions](docs/design-decisions.md) · [Security](docs/security.md)

## What is implemented

| Location | Responsibility |
|---|---|
| [diceRolling.cpp](diceRolling.cpp) | Console workflows and persistence |
| [diceRolling.vcxproj](diceRolling.vcxproj) | Visual Studio build project |
| [timetable.bin](timetable.bin) | Tracked timetable artifact |

**Stack:** C++, Windows API, Visual Studio/MSVC, local text and binary files.

## Setup and run

Commands below start in the repository root unless an explicit directory change is shown.

The source includes Windows.h. Inspect the project configuration before building; use synthetic local files and do not execute the tracked prebuilt binaries for verification.

```powershell
# In a Visual Studio Developer Command Prompt with C++ desktop tools:
msbuild diceRolling.vcxproj /p:Configuration=Debug /p:Platform=Win32
# Run only the executable just rebuilt, with disposable data:
.\Debug\diceRolling.exe
```

## Verification

No automated tests are tracked on the default branch. A README exists on another remote branch, not the inspected master.

Runtime tests were not rerun for this repository during the documentation audit. Commands and source paths were checked against the snapshot; environment-dependent behavior remains unverified.

## Known limitations

- Credentials are stored in plaintext files; their values were not copied into documentation.
- Visual Studio caches, object files and executables are tracked.
- The monolithic source demonstrates coursework; it is not an appropriate school records system for real users.

## Proposed next step

Document the educational scope and contribution; exclude tracked records and generated outputs in a separately approved cleanup.

## License

No project license file is present at the repository root in this snapshot. No new license has been selected; retain all existing third-party notices.
