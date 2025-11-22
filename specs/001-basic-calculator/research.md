# Research: Basic Calculator

**Feature**: 001-basic-calculator
**Date**: 2025-11-22

## Research Tasks

### 1. Calculator Architecture Pattern

**Question**: What architecture pattern is best for a calculator with state management?

**Decision**: State Machine pattern with Calculator Engine

**Rationale**:
- Calculator has clear states: input mode, result mode, error mode
- Operations depend on current state (e.g., pressing operator after result vs after number)
- State machine makes edge case handling explicit and testable

**Alternatives Considered**:
- Simple procedural: Rejected - hard to test, state scattered across variables
- Event-driven: Rejected - overkill for single-user calculator
- Expression parser: Rejected - doesn't match standard calculator UX (immediate evaluation)

### 2. Floating-Point Precision Handling

**Question**: How to handle floating-point precision issues (e.g., 0.1 + 0.2)?

**Decision**: Use Python's `decimal.Decimal` for internal calculations, convert to float for display with rounding

**Rationale**:
- `Decimal` provides exact decimal arithmetic
- Avoids classic floating-point artifacts (0.30000000000000004)
- Python's `decimal` module is built-in, no external dependencies
- Can control precision explicitly (10-12 significant digits per spec)

**Alternatives Considered**:
- Native float with post-hoc rounding: Rejected - error-prone, edge cases accumulate
- `fractions.Fraction`: Rejected - doesn't handle all decimals naturally
- Third-party libraries (mpmath): Rejected - unnecessary dependency for basic calc

### 3. Input Handling Strategy

**Question**: How to handle user input and button presses?

**Decision**: Command pattern with explicit input types (Digit, Operator, Function, Clear)

**Rationale**:
- Each button press is a command with well-defined behavior
- Easy to test each command type independently
- Supports undo/history if needed in future
- Aligns with TDD - each command is a testable unit

**Alternatives Considered**:
- String parsing: Rejected - mixes concerns, harder to test state transitions
- Direct method calls: Rejected - tight coupling, harder to extend

### 4. Display Formatting

**Question**: How to format numbers for display (scientific notation, trailing zeros)?

**Decision**: Custom formatter with configurable precision (12 significant digits)

**Rationale**:
- Need to handle: trailing zero removal, scientific notation for large/small numbers
- Python's string formatting supports this but needs wrapper for edge cases
- Encapsulate formatting logic for consistent display across all operations

**Implementation Notes**:
- Use `Decimal.normalize()` to remove trailing zeros
- Switch to scientific notation when digits exceed display width
- Handle special cases: "Error", "Infinity", "-Infinity"

### 5. Project Structure

**Question**: How should the Python project be organized?

**Decision**: Single project with src/ layout per constitution

**Rationale**:
- Calculator is a single-concern application
- No need for web/mobile separation
- Follows constitution's recommended structure

**Structure**:
```
src/
├── calculator/
│   ├── __init__.py
│   ├── engine.py      # Core calculation logic
│   ├── state.py       # State machine implementation
│   ├── formatter.py   # Display formatting
│   └── models.py      # Data models (Input, Operation, etc.)
tests/
├── unit/
│   ├── test_engine.py
│   ├── test_state.py
│   └── test_formatter.py
└── integration/
    └── test_calculator.py
```

## Technology Decisions Summary

| Component | Choice | Justification |
|-----------|--------|---------------|
| Architecture | State Machine | Clear state transitions, testable |
| Precision | decimal.Decimal | Exact arithmetic, no floating-point artifacts |
| Input Model | Command Pattern | Testable, extensible |
| Formatting | Custom Formatter | Control over edge cases |
| Structure | Single project (src/) | Matches scope and constitution |

## Open Questions (None)

All technical decisions resolved. Ready for Phase 1 design.
