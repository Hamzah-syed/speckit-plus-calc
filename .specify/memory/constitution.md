<!--
Sync Impact Report
==================
Version change: 0.0.0 → 1.0.0
Bump rationale: MAJOR - Initial constitution establishment with full principle set

Added sections:
- I. Test-First Development (TDD)
- II. Type Safety
- III. Clean Code
- IV. Architectural Decision Records
- V. OOP Principles (SOLID, DRY, KISS)
- Technical Stack section
- Quality Requirements section

Templates requiring updates:
- ✅ .specify/templates/plan-template.md - Compatible (Constitution Check section exists)
- ✅ .specify/templates/spec-template.md - Compatible (test-focused structure aligns)
- ✅ .specify/templates/tasks-template.md - Compatible (TDD workflow supported)

Follow-up TODOs: None
-->

# SpecKit Calculator Constitution

## Core Principles

### I. Test-First Development (TDD)

**NON-NEGOTIABLE**: All features MUST follow Test-Driven Development methodology.

- Tests MUST be written before implementation code
- Red-Green-Refactor cycle MUST be strictly followed:
  1. **Red**: Write a failing test that defines expected behavior
  2. **Green**: Write minimal code to make the test pass
  3. **Refactor**: Clean up code while keeping tests green
- No production code may be written without a corresponding failing test first
- Tests serve as living documentation of system behavior

**Rationale**: TDD ensures code correctness, improves design through testability requirements, and provides regression safety for future changes.

### II. Type Safety

All Python code MUST use comprehensive type hints.

- Python 3.12+ features MUST be utilized where beneficial
- Every function MUST have typed parameters and return values
- Complex types MUST use appropriate typing constructs (Generic, Protocol, TypeVar, etc.)
- Type checkers (mypy/pyright) MUST pass without errors
- `Any` type SHOULD be avoided; use specific types or generics instead

**Rationale**: Type hints catch errors at development time, improve IDE support, and serve as inline documentation for expected data shapes.

### III. Clean Code

Code MUST be clean, readable, and maintainable.

- Functions SHOULD do one thing and do it well (Single Responsibility)
- Names MUST be descriptive and reveal intent
- Code SHOULD be self-documenting; comments explain "why", not "what"
- Avoid deep nesting; prefer early returns and guard clauses
- Keep functions and classes small and focused
- Remove dead code; do not comment out unused code

**Rationale**: Clean code reduces cognitive load, speeds up onboarding, and minimizes bugs introduced during maintenance.

### IV. Architectural Decision Records

Significant architectural decisions MUST be documented in ADRs.

- ADRs MUST be created for decisions with long-term consequences
- Each ADR MUST include: context, decision, consequences, and alternatives considered
- ADRs are stored in `history/adr/` directory
- ADRs are immutable once accepted; superseding decisions create new ADRs

**Rationale**: ADRs preserve decision context for future maintainers, prevent re-litigation of settled decisions, and provide audit trail for architectural evolution.

### V. OOP Principles (SOLID, DRY, KISS)

Code MUST follow essential object-oriented programming principles.

**SOLID**:
- **S**ingle Responsibility: Each class/module has one reason to change
- **O**pen/Closed: Open for extension, closed for modification
- **L**iskov Substitution: Subtypes must be substitutable for their base types
- **I**nterface Segregation: Prefer small, specific interfaces over large general ones
- **D**ependency Inversion: Depend on abstractions, not concretions

**DRY** (Don't Repeat Yourself):
- Extract common logic into shared functions/classes
- Single source of truth for business rules and configurations

**KISS** (Keep It Simple, Stupid):
- Prefer simple solutions over clever ones
- Avoid premature optimization and over-engineering
- YAGNI: Don't build features until they're needed

**Rationale**: These principles produce maintainable, extensible, and testable code that stands the test of time.

## Technical Stack

The project uses the following technologies:

| Component | Technology | Notes |
|-----------|------------|-------|
| Language | Python 3.12+ | Latest stable features required |
| Package Manager | UV | Fast, reliable dependency management |
| Testing | pytest | With coverage reporting |
| Version Control | Git | All files tracked |
| Data Structures | dataclasses | For all data models |

**Stack Decisions**:
- UV is preferred over pip/poetry for faster dependency resolution
- pytest fixtures and parametrization SHOULD be used for test organization
- dataclasses with `frozen=True` SHOULD be used for immutable data

## Quality Requirements

All code MUST meet these quality gates before merge:

| Metric | Requirement | Enforcement |
|--------|-------------|-------------|
| Test Status | All tests MUST pass | CI/pre-commit |
| Code Coverage | Minimum 80% | pytest-cov |
| Type Checking | Zero errors | mypy/pyright |
| Linting | Zero violations | ruff/flake8 |

**Quality Processes**:
- Tests run on every commit via pre-commit hooks
- Coverage reports generated with each test run
- Pull requests MUST NOT decrease coverage below threshold
- All quality checks MUST pass before merge

## Governance

This constitution supersedes all other development practices for this project.

**Amendment Process**:
1. Propose amendment with rationale in a PR
2. Amendment requires explicit approval
3. All amendments MUST include migration plan for existing code
4. Version number MUST be updated according to semantic versioning

**Compliance**:
- All PRs MUST be verified against constitution principles
- Violations require explicit justification and approval
- Complexity additions MUST be documented in plan.md Complexity Tracking section

**Version**: 1.0.0 | **Ratified**: 2025-01-22 | **Last Amended**: 2025-01-22
