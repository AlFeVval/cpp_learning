# C++ Project Hub

> A central index for learning, building, and maintaining C++ projects.

**Repository branch:** `projects`  
**Language:** C++17 or newer  
**Purpose:** Keep independent projects discoverable, consistently structured, and easy to build and test.

## Project catalog

| Project | Focus | Standard | Status | Location |
|---|---|---|---|---|
| Dice Roller | Strategy pattern, polymorphism, dependency injection | C++17 | Planned | [`dice-roller/`](./dice-roller/) |

**Status values:** Planned · In progress · Testing · Complete · Archived

## Repository layout

```text
projects/                         # Git branch: projects
├── README.md                     # This hub (rename this file to README.md)
├── dice-roller/
│   ├── README.md                 # Goals, usage, and design decisions
│   ├── docs/
│   │   └── requirements.md       # Functional and testable requirements
│   ├── include/
│   ├── src/
│   ├── tests/
│   └── CMakeLists.txt
└── .gitignore
```

Each project is self-contained. Avoid placing project-specific source files at the repository root.

## Start a new project

1. Create a descriptive, lowercase directory, such as `command-parser/`.
2. Add `README.md`, `CMakeLists.txt`, `src/`, `include/`, and `tests/`.
3. Document the purpose, requirements, dependencies, build instructions, and design decisions.
4. Add the project to the catalog above and set its status to **Planned**.
5. Implement a small working version, add tests, and update the status as it progresses.

### Project README template

```md
# Project name

## Goal
What problem does this project solve?

## Requirements
- REQ-001: The application shall ...

## Design
- Main components:
- Design patterns:
- Important trade-offs:

## Build and run
See commands below; adjust target names as needed.

## Tests
List automated tests and expected behavior.

## Status
Planned
```

## Common build workflow

For a project using CMake with a configured executable target:

```sh
cmake -S dice-roller -B dice-roller/build
cmake --build dice-roller/build
ctest --test-dir dice-roller/build --output-on-failure
```

> Tests run through `ctest` only after the project's `CMakeLists.txt` enables testing and registers tests. Keep generated `build/` directories out of Git.

## Dice Roller: first project

**Objective:** Implement a configurable dice roller using the Strategy design pattern.

**Proposed components:**
- `IRollStrategy`: abstract rolling interface.
- `RandomRollStrategy`: generates valid pseudo-random results.
- `FixedRollStrategy`: returns a configured value for deterministic tests.
- `DiceRoller`: holds and delegates to the active strategy, which can be replaced at runtime.
- `main.cpp`: console input and output, separate from rolling logic.

**Definition of done:**
- [ ] Accept 2–1000 sides and 1–1000 rolls.
- [ ] Return values in `[1, sides]`.
- [ ] Allow switching strategies without rebuilding the roller.
- [ ] Reject invalid input clearly.
- [ ] Unit-test fixed outcomes, boundaries, and strategy switching.
- [ ] Build with C++17 and document commands in the project README.

## Git workflow

If you want a dedicated branch named `projects`:

```sh
git switch -c projects
# Save this document as README.md at the branch root.
git add README.md
git commit -m "docs: add C++ project hub"
```

**Important:** A Git branch is an alternate history, not a directory. If you want all projects available on your main branch, prefer a `projects/` directory on `main` instead. A dedicated `projects` branch is useful only if you intentionally want a separate workspace/history.

## Conventions

- Use `PascalCase` for types and `snake_case` or a consistently chosen style for functions and variables.
- Prefer RAII and standard-library ownership types such as `std::unique_ptr`.
- Keep interfaces small and separate business logic from console I/O.
- Build with warnings enabled (`-Wall -Wextra -Wpedantic` on GCC/Clang; `/W4` on MSVC).
- Add unit tests for edge cases and error paths.
- Keep generated binaries and build artifacts out of version control.

## Backlog

- [ ] Dice Roller: Strategy pattern
- [ ] Command Parser: parsing and error handling
- [ ] State Machine: State pattern
- [ ] Event Dispatcher: Observer pattern
- [ ] Memory Pool: allocation and lifetime management

---

_Last updated: 2026-12-16. Update the catalog whenever a project is added or changes status._

