# Data Model: Basic Calculator

**Feature**: 001-basic-calculator
**Date**: 2025-11-22

## Entities

### 1. CalculatorState (Enum)

Represents the current operational mode of the calculator.

| Value | Description |
|-------|-------------|
| `INPUT` | User is entering a number |
| `RESULT` | Calculation complete, showing result |
| `OPERATOR_PENDING` | Operator pressed, waiting for next operand |
| `ERROR` | Error state (division by zero, overflow) |

**Transitions**:
- `INPUT` → `OPERATOR_PENDING` (on operator press)
- `INPUT` → `RESULT` (on equals press)
- `OPERATOR_PENDING` → `INPUT` (on digit press)
- `RESULT` → `INPUT` (on digit press)
- `RESULT` → `OPERATOR_PENDING` (on operator press)
- Any → `ERROR` (on error condition)
- `ERROR` → `INPUT` (on clear)

### 2. Operation (Enum)

Represents arithmetic operations.

| Value | Symbol | Description |
|-------|--------|-------------|
| `ADD` | + | Addition |
| `SUBTRACT` | - | Subtraction |
| `MULTIPLY` | × | Multiplication |
| `DIVIDE` | ÷ | Division |

### 3. InputType (Enum)

Categorizes user inputs for command pattern.

| Value | Examples | Description |
|-------|----------|-------------|
| `DIGIT` | 0-9 | Numeric input |
| `DECIMAL` | . | Decimal point |
| `OPERATOR` | +, -, ×, ÷ | Arithmetic operator |
| `EQUALS` | = | Execute calculation |
| `CLEAR` | C | Clear current input |
| `ALL_CLEAR` | AC | Reset entire state |
| `BACKSPACE` | ← | Remove last digit |
| `PERCENT` | % | Percentage conversion |
| `NEGATE` | +/- | Toggle sign |

### 4. CalculatorInput (Dataclass)

Represents a single user input event.

```python
@dataclass(frozen=True)
class CalculatorInput:
    input_type: InputType
    value: str | None = None  # For digits: "0"-"9", for operators: "+", "-", etc.
```

**Validation Rules**:
- `DIGIT`: value must be "0"-"9"
- `OPERATOR`: value must be one of "+", "-", "*", "/"
- Other types: value is None

### 5. CalculatorMemory (Dataclass)

Stores the internal state of the calculator.

```python
@dataclass
class CalculatorMemory:
    display: Decimal           # Current display value
    accumulator: Decimal       # Running total for chained operations
    pending_operation: Operation | None  # Waiting operation
    state: CalculatorState     # Current state
    input_buffer: str          # Raw input string (for display)
    last_operand: Decimal      # For repeated equals
    last_operation: Operation | None  # For repeated equals
```

**Initial State**:
```python
CalculatorMemory(
    display=Decimal("0"),
    accumulator=Decimal("0"),
    pending_operation=None,
    state=CalculatorState.INPUT,
    input_buffer="0",
    last_operand=Decimal("0"),
    last_operation=None
)
```

### 6. CalculationResult (Dataclass)

Result of a calculation operation.

```python
@dataclass(frozen=True)
class CalculationResult:
    value: Decimal | None      # Result value (None if error)
    error: str | None = None   # Error message if applicable
    is_error: bool = False     # Quick check for error state
```

**Error Conditions**:
- Division by zero: `error="Cannot divide by zero"`
- Overflow: `error="Overflow"`
- Undefined (0/0): `error="Undefined"`

### 7. DisplayOutput (Dataclass)

Formatted output for the calculator display.

```python
@dataclass(frozen=True)
class DisplayOutput:
    text: str                  # Formatted display string
    is_error: bool = False     # Whether showing error
    is_negative: bool = False  # Whether value is negative
```

**Formatting Rules**:
- Maximum 12 characters for numeric display
- Trailing zeros removed (2.50 → 2.5)
- Scientific notation for large numbers (>999999999999)
- Leading zero for decimals (.5 → 0.5)

## Relationships

```
┌─────────────────┐     processes      ┌─────────────────┐
│ CalculatorInput │ ─────────────────► │ CalculatorEngine│
└─────────────────┘                    └────────┬────────┘
                                                │
                                                │ updates
                                                ▼
                                       ┌─────────────────┐
                                       │CalculatorMemory │
                                       └────────┬────────┘
                                                │
                                                │ produces
                                                ▼
┌─────────────────┐     formats        ┌─────────────────┐
│  DisplayOutput  │ ◄───────────────── │CalculationResult│
└─────────────────┘                    └─────────────────┘
```

## State Transition Diagram

```
                    ┌─────────────┐
                    │   INPUT     │◄──────────────────────┐
                    └──────┬──────┘                       │
                           │                              │
            operator       │ digit/decimal                │ digit
                           ▼                              │
                    ┌─────────────┐                       │
         ┌─────────►│  OPERATOR   │                       │
         │          │  PENDING    │───────────────────────┘
         │          └──────┬──────┘
         │                 │ equals
         │                 ▼
         │          ┌─────────────┐
         │ operator │   RESULT    │
         └──────────┤             │
                    └──────┬──────┘
                           │
            error          │ clear
                           ▼
                    ┌─────────────┐
                    │   ERROR     │────────────────────────►
                    └─────────────┘                    (back to INPUT)
```

## Validation Constraints

| Entity | Field | Constraint |
|--------|-------|------------|
| CalculatorMemory | display | -999999999999 to 999999999999 |
| CalculatorMemory | input_buffer | Max 15 characters |
| CalculatorMemory | input_buffer | Max 1 decimal point |
| DisplayOutput | text | Max 12 characters (excluding negative sign) |
| CalculatorInput | value | Must match input_type expectations |
