# Software Requirements Specification

> **Project:** Dice Roller using the Strategy Pattern | **Language:** C++  
> **Version:** 1.0 | **Status:** Proposed | **Scope:** Console application

## 1. Purpose and scope

Develop a C++ dice-rolling application that demonstrates the Strategy design pattern by allowing the rolling algorithm to be selected and changed at runtime. The application accepts dice parameters, produces valid roll results, and reports outcomes through a command-line interface.

## 2. Assumptions

- A die has an integer number of sides of at least 2; a standard six-sided die is the default.
- The initial implementation includes two interchangeable strategies: pseudo-random rolling and deterministic fixed-value rolling for testing.
- The application is single-user, console-based, and does not require persistence, networking, or a graphical interface.

## 3. Functional requirements

| ID | Requirement |
| --- | --- |
| FR-001 | The system shall accept a die side count from 2 through 1000 inclusive. |
| FR-002 | The system shall accept a requested roll count from 1 through 1000 inclusive. |
| FR-003 | The system shall provide an abstract rolling strategy interface that returns one integer outcome for a die with N sides. |
| FR-004 | The system shall implement a pseudo-random strategy that generates an integer in the inclusive range [1, N]. |
| FR-005 | The system shall implement a fixed-value strategy that returns a configured integer in [1, N] for repeatable tests. |
| FR-006 | The dice roller shall delegate outcome generation to its currently selected strategy rather than implement an algorithm itself. |
| FR-007 | The system shall allow a caller to replace the active strategy at runtime without reconstructing the dice roller. |
| FR-008 | The system shall display each roll result and the sum of all results after a roll request. |
| FR-009 | The system shall reject invalid side counts, roll counts, and fixed values with a clear error message, without producing an invalid roll. |
| FR-010 | The system shall offer a console workflow to select a strategy, configure its parameters, execute rolls, and exit. |

## 4. Design constraints

- **DR-001:** Use C++17 or later and the C++ standard library.
- **DR-002:** Define an abstract interface (for example, `IRollStrategy`) and concrete `RandomRollStrategy` and `FixedRollStrategy` implementations.
- **DR-003:** The `DiceRoller` context shall depend on the strategy abstraction, not concrete implementations.
- **DR-004:** Strategy ownership and lifetime shall be explicit and memory-safe (for example, `std::unique_ptr`).
- **DR-005:** Adding a new rolling strategy shall not require changes to the `DiceRoller` rolling logic.

## 5. Non-functional requirements

- **NFR-001:** The application shall compile with a standards-compliant C++17 compiler without third-party runtime dependencies.
- **NFR-002:** For a request of up to 1000 rolls, the application shall complete without crashes or out-of-range results.
- **NFR-003:** The code shall separate user interaction, rolling context, and rolling algorithms into distinct responsibilities.
- **NFR-004:** Automated unit tests shall cover boundary values, invalid input, deterministic outcomes, and runtime strategy replacement.

## 6. Acceptance criteria and verification

| ID | Test | Expected result |
| --- | --- | --- |
| AC-01 | Roll a 6-sided die 100 times using the random strategy. | Every result is between 1 and 6; exactly 100 values are returned. |
| AC-02 | Set fixed strategy value to 4; roll 5 times. | Results are 4, 4, 4, 4, 4; sum is 20. |
| AC-03 | Switch from fixed to random strategy on the same `DiceRoller` instance. | Subsequent rolls use the newly selected strategy. |
| AC-04 | Try sides 1 and 1001, count 0 and 1001, and fixed value outside [1,N]. | Each request is rejected with an error; no invalid result is emitted. |
| AC-05 | Add an alternative strategy implementing the same interface. | `DiceRoller` rolling logic compiles unchanged. |
| AC-06 | Build with a C++17 compiler and execute unit tests. | Build succeeds and all defined tests pass. |

## 7. Out of scope

Graphical user interface, network multiplayer, statistical fairness certification, cryptographic randomness, and saving roll history.

## 8. Traceability

- **AC-01** verifies FR-001, FR-002, FR-004.
- **AC-02** verifies FR-005 and FR-008.
- **AC-03** verifies FR-006 and FR-007.
- **AC-04** verifies FR-009.
- **AC-05** verifies FR-003 and DR-005.
- **AC-06** verifies DR-001 and NFR-001/NFR-004.
- **FR-010** is verified by manual console workflow testing.
