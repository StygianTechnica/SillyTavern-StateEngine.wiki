# DSL Expression Guide

The State Engine includes a small, deterministic expression language (DSL) used for **computed variables**.  
This guide documents **only the features actually implemented** in the current State Engine DSL.

If you are creating calculated variables, this page is essential.

---

## What the DSL Is

The DSL is a minimal expression language designed to be:

- Deterministic  
- Safe  
- Easy to read  
- Easy to debug  
- Purpose‑built for world‑state logic  

It supports arithmetic, boolean logic, comparisons, string methods, array functions, chaining, and conditional expressions.

---

## Referencing Variables

You reference other variables **directly by name**, with **no prefix**.

Examples:

    strength
    dangerLevel
    story_flags
    weather
    hp
    inventory

This is different from prompt macros (`{{ variableName }}`), which are used in your messages.

---

## Supported Operations

### Arithmetic (numbers only)

    a + b
    a - b
    a * b
    a / b

### Boolean

    flag && otherFlag
    flag || otherFlag
    !flag

### Comparison

    hp > 10
    score == 0
    weather == "rainy"
    dangerLevel != "low"

### Conditional (Ternary)

    condition ? valueIfTrue : valueIfFalse

Rules:

- `condition` must evaluate to a boolean  
- Only the selected branch is used as the final value  
- Both branches must be valid expressions  
- Nested ternaries are supported, but **inner ternaries must be parenthesized**:

      a ? "A" : (b ? "B" : "C")

### String Methods (only these three)

    name.lower()
    name.upper()
    name.trim()

### Array Functions

    length(inventory)
    contains(story_flags, "warning")

These are the **only** array functions implemented.

---

## Chaining

You can chain string methods:

    weather.lower().trim()

You can also combine operations:

    (strength + dexterity) * 2

Parentheses are allowed for grouping:

    (a + b) * 2

---

## Type Rules

The DSL enforces strict typing:

- Arithmetic requires numbers  
- Boolean operations require booleans  
- String methods require strings  
- Array functions require arrays  
- Comparisons require compatible types  
- Ternary conditions require booleans  

No implicit type coercion is performed.

If types mismatch, evaluation fails.

---

## Error Handling

If an expression fails:

- The Tracker shows a red error banner  
- The Manager keeps the editor open  
- The console logs the underlying issue  

Common errors:

- Referencing a variable that doesn’t exist  
- Type mismatches  
- Using unsupported operations  
- Dependency cycles  
- Ternary condition not boolean  
- Invalid nested ternary without parentheses  

Fix the expression and save again.

---

## Examples

### Character Stats

    strength + dexterity

### Health System

    (max_hp - damage_taken)

### Inventory Count

    length(inventory)

### Danger Level (with ternary)

    isNight ? 5 : 0

### Nested Ternary (requires parentheses)

    tier = isOpen ? "A" : (isReady ? "B" : "C")

### Cleaned Weather String

    weather.lower().trim()

### Boolean Logic

    isNight && isRaining

---

## Best Practices

- Keep expressions simple  
- Break complex logic into multiple computed variables  
- Use descriptive variable names  
- Avoid circular dependencies  
- Validate expressions in the Manager  
- Use parentheses for clarity, especially with nested ternaries  

---

## Related Pages

[[Computed Variables]]  
[[Getting Started with the State Engine]]  
[[Introduction to the State Engine]]  
[[Home]]

---
