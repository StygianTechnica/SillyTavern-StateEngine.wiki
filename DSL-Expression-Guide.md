# DSL Expression Guide

The State Engine includes a small, deterministic expression language (DSL) used for computed variables.
This guide documents only the features actually implemented in the current State Engine DSL.

If you are creating calculated variables, this page is essential.

------------------------------------------------------------------------------

## What the DSL Is

The DSL is a minimal expression language designed to be:

    • Deterministic
    • Safe
    • Easy to read
    • Easy to debug
    • Purpose‑built for world‑state logic

It supports arithmetic, boolean logic, comparisons, string methods, array functions,
chaining, conditional expressions, and built‑in functions.

------------------------------------------------------------------------------

## Referencing Variables

You reference other variables by their fully‑qualified names:

    se__strength
    se__dangerLevel
    se__storyFlags
    se__weather
    se__hp
    se__inventory

This is different from prompt macros ({{ se__variableName }}), which are used in your messages.

------------------------------------------------------------------------------

## Supported Operations

### Arithmetic (numbers only)

    se__a + se__b
    se__a - se__b
    se__a * se__b
    se__a / se__b

### Boolean

    se__flag && se__otherFlag
    se__flag || se__otherFlag
    !se__flag

### Comparison

    se__hp > 10
    se__score == 0
    se__weather == "rainy"
    se__dangerLevel != "low"

### Conditional (Ternary)

    condition ? valueIfTrue : valueIfFalse

Rules:

    • condition must evaluate to a boolean
    • Only the selected branch is evaluated
    • Both branches must be valid expressions
    • Nested ternaries must be parenthesized:

            se__a ? "A" : (se__b ? "B" : "C")

### String Methods (only these three)

    se__name.lower()
    se__name.upper()
    se__name.trim()

### Array Functions

    length(se__inventory)
    contains(se__storyFlags, "warning")

These are the only array functions implemented.

------------------------------------------------------------------------------

## Built‑In Functions

### rand(n, trigger?)

Returns a random integer in the range 1..n.

    rand(20)
    rand(se__diceSize)
    rand(20, se__rollTrigger)
    rand(se__diceSize, se__rollTrigger)

#### Rules

    • n must evaluate to a positive integer
    • trigger is optional
    • If provided, trigger must evaluate to a boolean
    • rand() is pure:
        – no side effects
        – re‑evaluates only when its dependencies change
    • If both arguments are literals, the value never changes

#### Dependency Behavior

A variable using rand() must declare all identifiers used inside it:

    expression: "rand(se__diceSize, se__rollTrigger)"
    dependencies: ["se__diceSize", "se__rollTrigger"]

The random value re‑rolls when:

    • n changes
    • trigger changes

#### Examples

    rand(6)
    rand(se__diceSize)
    rand(20, se__rollTrigger)
    rand(20, (se__roundNumber % 2 == 0))
    rand(se__weatherDice, se__weatherPulse)

------------------------------------------------------------------------------

## Chaining

    se__weather.lower().trim()

    (se__strength + se__dexterity) * 2

    (se__a + se__b) * 2

------------------------------------------------------------------------------

## Type Rules

The DSL enforces strict typing:

    • Arithmetic requires numbers
    • Boolean operations require booleans
    • String methods require strings
    • Array functions require arrays
    • Comparisons require compatible types
    • Ternary conditions require booleans
    • rand() requires:
        – n → positive integer
        – trigger → boolean (if provided)

No implicit type coercion is performed.

If types mismatch, evaluation fails.

------------------------------------------------------------------------------

## Error Handling

If an expression fails:

    • The Tracker shows a red error banner
    • The Manager keeps the editor open
    • The console logs the underlying issue

Common errors:

    • Referencing a variable that doesn’t exist
    • Type mismatches
    • Using unsupported operations
    • Dependency cycles
    • Ternary condition not boolean
    • Invalid nested ternary without parentheses
    • rand() argument count not 1 or 2
    • rand() first argument not a positive integer
    • rand() second argument not boolean

Fix the expression and save again.

------------------------------------------------------------------------------

## Examples

### Character Stats

    se__strength + se__dexterity

### Health System

    (se__maxHp - se__damageTaken)

### Inventory Count

    length(se__inventory)

### Danger Level (with ternary)

    se__isNight ? 5 : 0

### Nested Ternary (requires parentheses)

    se__tier = se__isOpen ? "A" : (se__isReady ? "B" : "C")

### Cleaned Weather String

    se__weather.lower().trim()

### Boolean Logic

    se__isNight && se__isRaining

### Random Dice Roll

    rand(20)

### Random Dice Roll with Trigger

    rand(20, se__rollTrigger)

### Every Other Round

    rand(20, (se__roundNumber % 2 == 0))

------------------------------------------------------------------------------

## Best Practices

    • Keep expressions simple
    • Break complex logic into multiple computed variables
    • Use descriptive variable names
    • Avoid circular dependencies
    • Validate expressions in the Manager
    • Use parentheses for clarity
    • Use rand() triggers to control re‑roll timing
    • Avoid placing randomness directly inside deeply nested expressions

------------------------------------------------------------------------------

## Related Pages

[[Introduction to the State Engine]]  
[[Getting Started with the State Engine]]  
[[Computed Variables]]  
[[Home]]

---