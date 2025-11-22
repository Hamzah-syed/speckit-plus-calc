# Quickstart: Basic Calculator

**Feature**: 001-basic-calculator
**Date**: 2025-11-22

## Prerequisites

- Python 3.12+
- UV package manager

## Project Setup

```bash
# Clone and navigate to project
cd speckit-calculator

# Initialize UV project (if not already done)
uv init

# Install dependencies
uv sync

# Verify setup
uv run python --version
```

## Project Structure

```
speckit-calculator/
├── src/
│   └── calculator/
│       ├── __init__.py       # Public exports
│       ├── engine.py         # Core calculation logic
│       ├── state.py          # State machine
│       ├── formatter.py      # Display formatting
│       └── models.py         # Data models
├── tests/
│   ├── unit/
│   │   ├── test_engine.py
│   │   ├── test_state.py
│   │   └── test_formatter.py
│   └── integration/
│       └── test_calculator.py
├── pyproject.toml
└── specs/
    └── 001-basic-calculator/
        └── [planning docs]
```

## Development Workflow (TDD)

Following the constitution's TDD mandate:

### 1. Red Phase: Write Failing Test

```python
# tests/unit/test_engine.py
import pytest
from decimal import Decimal
from calculator.engine import CalculatorEngine
from calculator.models import Operation

def test_addition():
    """FR-001: System MUST perform addition"""
    result = CalculatorEngine.calculate(
        Decimal("5"),
        Decimal("3"),
        Operation.ADD
    )
    assert result.value == Decimal("8")
    assert not result.is_error
```

Run test (should fail):
```bash
uv run pytest tests/unit/test_engine.py -v
```

### 2. Green Phase: Implement Minimal Code

```python
# src/calculator/engine.py
from decimal import Decimal
from .models import Operation, CalculationResult

class CalculatorEngine:
    @staticmethod
    def calculate(
        left: Decimal,
        right: Decimal,
        op: Operation
    ) -> CalculationResult:
        if op == Operation.ADD:
            return CalculationResult(value=left + right)
        # ... other operations
```

Run test (should pass):
```bash
uv run pytest tests/unit/test_engine.py -v
```

### 3. Refactor Phase

Clean up while keeping tests green:
```bash
uv run pytest tests/ -v  # All tests still pass
```

## Running Tests

```bash
# All tests
uv run pytest

# With coverage
uv run pytest --cov=src/calculator --cov-report=term-missing

# Specific test file
uv run pytest tests/unit/test_engine.py -v

# Run only tests matching pattern
uv run pytest -k "division" -v
```

## Type Checking

```bash
# Run mypy
uv run mypy src/

# Run pyright (if installed)
uv run pyright src/
```

## Linting

```bash
# Run ruff
uv run ruff check src/ tests/

# Auto-fix issues
uv run ruff check --fix src/ tests/
```

## Quick API Usage

```python
from calculator import Calculator, create_input, InputType

# Create calculator
calc = Calculator()

# Basic calculation: 5 + 3 = 8
calc.press(create_input(InputType.DIGIT, "5"))
calc.press(create_input(InputType.OPERATOR, "+"))
calc.press(create_input(InputType.DIGIT, "3"))
result = calc.press(create_input(InputType.EQUALS))
print(result.text)  # "8"

# Chain operations: 8 * 2 = 16
calc.press(create_input(InputType.OPERATOR, "*"))
calc.press(create_input(InputType.DIGIT, "2"))
result = calc.press(create_input(InputType.EQUALS))
print(result.text)  # "16"

# Clear and start fresh
calc.reset()
```

## Key Files to Implement (in TDD order)

1. **models.py** - Data classes (InputType, Operation, CalculatorState, etc.)
2. **formatter.py** - Display formatting logic
3. **engine.py** - Calculation logic
4. **state.py** - State machine transitions
5. **__init__.py** - Public Calculator class

## Quality Gates (from Constitution)

Before committing, ensure:

| Check | Command | Requirement |
|-------|---------|-------------|
| Tests | `uv run pytest` | All pass |
| Coverage | `uv run pytest --cov` | ≥80% |
| Types | `uv run mypy src/` | Zero errors |
| Lint | `uv run ruff check` | Zero violations |

## Next Steps

1. Run `/sp.tasks` to generate implementation tasks
2. Follow TDD cycle for each task
3. Commit when quality gates pass
