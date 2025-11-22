# Calculator API Contract

**Feature**: 001-basic-calculator
**Date**: 2025-11-22

## Overview

This document defines the public interface for the Calculator module. Since this is a library/CLI application (not a web service), the "API" refers to the Python module interface.

## Module: `calculator`

### Class: `Calculator`

Main entry point for calculator operations.

#### Constructor

```python
def __init__(self) -> None:
    """Initialize a new calculator in default state."""
```

**Post-conditions**:
- Display shows "0"
- State is INPUT
- No pending operations

#### Method: `press(input: CalculatorInput) -> DisplayOutput`

```python
def press(self, input: CalculatorInput) -> DisplayOutput:
    """
    Process a single user input and return the updated display.

    Args:
        input: The user input to process (digit, operator, etc.)

    Returns:
        DisplayOutput with formatted display text

    Raises:
        ValueError: If input is invalid for current state
    """
```

**Behavior by Input Type**:

| Input Type | Behavior |
|------------|----------|
| `DIGIT` | Append digit to input buffer, update display |
| `DECIMAL` | Add decimal point if not present |
| `OPERATOR` | Execute pending operation, set new operator |
| `EQUALS` | Execute pending operation, show result |
| `CLEAR` | Clear current input, preserve operation |
| `ALL_CLEAR` | Reset to initial state |
| `BACKSPACE` | Remove last digit from input |
| `PERCENT` | Convert current value to percentage |
| `NEGATE` | Toggle sign of current value |

#### Method: `get_display() -> DisplayOutput`

```python
def get_display(self) -> DisplayOutput:
    """
    Get the current display state without modifying calculator state.

    Returns:
        Current DisplayOutput
    """
```

#### Method: `reset() -> None`

```python
def reset(self) -> None:
    """Reset calculator to initial state (equivalent to ALL_CLEAR)."""
```

#### Property: `state -> CalculatorState`

```python
@property
def state(self) -> CalculatorState:
    """Current calculator state (INPUT, RESULT, OPERATOR_PENDING, ERROR)."""
```

---

## Module: `calculator.engine`

### Class: `CalculatorEngine`

Low-level calculation engine with state management.

#### Method: `calculate(left: Decimal, right: Decimal, op: Operation) -> CalculationResult`

```python
@staticmethod
def calculate(
    left: Decimal,
    right: Decimal,
    op: Operation
) -> CalculationResult:
    """
    Perform a single arithmetic operation.

    Args:
        left: Left operand
        right: Right operand
        op: Operation to perform

    Returns:
        CalculationResult with value or error
    """
```

**Error Conditions**:

| Condition | Result |
|-----------|--------|
| Division by zero (x/0 where x≠0) | `CalculationResult(value=None, error="Cannot divide by zero", is_error=True)` |
| Undefined (0/0) | `CalculationResult(value=None, error="Undefined", is_error=True)` |
| Overflow (result > MAX_VALUE) | `CalculationResult(value=None, error="Overflow", is_error=True)` |

---

## Module: `calculator.formatter`

### Class: `DisplayFormatter`

Formats numbers for display.

#### Method: `format(value: Decimal) -> str`

```python
@staticmethod
def format(value: Decimal, max_digits: int = 12) -> str:
    """
    Format a decimal value for display.

    Args:
        value: The value to format
        max_digits: Maximum display digits (default 12)

    Returns:
        Formatted string suitable for display

    Examples:
        format(Decimal("2.50")) -> "2.5"
        format(Decimal("0.1") + Decimal("0.2")) -> "0.3"
        format(Decimal("1234567890123")) -> "1.23457e+12"
    """
```

**Formatting Rules**:
1. Remove trailing zeros after decimal point
2. Add leading zero for values < 1 (e.g., .5 → 0.5)
3. Use scientific notation if digits exceed max_digits
4. Truncate to max_digits significant figures

---

## Factory Functions

### `create_input(input_type: InputType, value: str | None = None) -> CalculatorInput`

```python
def create_input(input_type: InputType, value: str | None = None) -> CalculatorInput:
    """
    Factory function to create validated CalculatorInput.

    Args:
        input_type: Type of input
        value: Value for DIGIT or OPERATOR types

    Returns:
        Validated CalculatorInput instance

    Raises:
        ValueError: If value doesn't match input_type requirements
    """
```

---

## Usage Examples

### Basic Calculation

```python
from calculator import Calculator, create_input, InputType

calc = Calculator()

# Calculate 5 + 3
calc.press(create_input(InputType.DIGIT, "5"))
calc.press(create_input(InputType.OPERATOR, "+"))
calc.press(create_input(InputType.DIGIT, "3"))
result = calc.press(create_input(InputType.EQUALS))

assert result.text == "8"
```

### Handling Errors

```python
# Division by zero
calc.reset()
calc.press(create_input(InputType.DIGIT, "5"))
calc.press(create_input(InputType.OPERATOR, "/"))
calc.press(create_input(InputType.DIGIT, "0"))
result = calc.press(create_input(InputType.EQUALS))

assert result.is_error == True
assert result.text == "Cannot divide by zero"
```

### Chained Operations

```python
# Calculate 5 + 3 * 2 (immediate evaluation: (5+3)*2 = 16)
calc.reset()
calc.press(create_input(InputType.DIGIT, "5"))
calc.press(create_input(InputType.OPERATOR, "+"))
calc.press(create_input(InputType.DIGIT, "3"))
calc.press(create_input(InputType.OPERATOR, "*"))  # Shows 8
calc.press(create_input(InputType.DIGIT, "2"))
result = calc.press(create_input(InputType.EQUALS))

assert result.text == "16"
```

---

## Constants

```python
# Maximum displayable value
MAX_DISPLAY_VALUE = Decimal("999999999999")

# Minimum displayable value (before scientific notation)
MIN_DISPLAY_VALUE = Decimal("0.000000000001")

# Maximum input buffer length
MAX_INPUT_LENGTH = 15

# Default display precision
DEFAULT_PRECISION = 12
```
