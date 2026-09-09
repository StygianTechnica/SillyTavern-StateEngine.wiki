# DSL Expression Guide

The State Engine includes a small, safe, deterministic expression language (DSL) used exclusively for **computed variables**.  
This guide explains the syntax, supported operations, functions, rules, and best practices for writing expressions.

If you are creating calculated variables, this page is essential.

---

## What the DSL Is

The DSL is a minimal expression language designed to be:

- Deterministic  
- Side‑effect‑free  
- Easy to read  
- Easy to debug  
- Safe (no arbitrary code execution)  
- Purpose‑built for world‑state logic  

It supports arithmetic, boolean logic, comparisons, string operations, array functions, and chaining.

---

## Referencing Variables

Use the `$variableName` syntax to reference other variables.

Examples:

    $strength
    $dangerLevel
    $story_flags
    $weather

This is different from prompt macros (`{{ variableName }}`), which are used in your messages.

---

## Supported Operations

### Arithmetic

    $a + $b
    $a - $b
    $a * $b
    $a / $b

### Boolean

    $flag && $otherFlag
    $flag || $otherFlag
    !$flag

### Comparison

    $hp > 10
    $score == 0
    $weather == "rainy"
    $dangerLevel != "low"

### String Operations

    $name.lower()
    $name.upper()
    $name.trim()
    concat($firstName, " ", $lastName)

### Array Operations

    length($inventory)
    contains($inventory, "key")

---

## Chaining

You can chain operations:

    $weather.lower().trim()

You can also combine functions:

    concat($firstName.trim(), " ", $lastName.trim())

Parentheses are allowed:

    ($a + $b) * 2

---

## Functions

### concat(a, b, ...)
Concatenates strings.

Example:

    concat($firstName, " ", $lastName)

### length(array)
Returns the number of elements.

Example:

    length($inventory)

### contains(array, value)
Checks whether an array contains a value.

Example:

    contains($story_flags, "warning")

### lower(), upper(), trim()
String methods applied to a variable.

Examples:

    $weather.lower()
    $name.trim()

---

## Type Rules

The DSL enforces strict typing:

- Arithmetic requires numbers  
- Boolean operations require booleans  
- String methods require strings  
- Array functions require arrays  
- Comparisons require compatible types  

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

Fix the expression and save again.

---

## Examples

### Character Stats

    $strength + $dexterity

### Health System

    ($max_hp - $damage_taken)

### Inventory Count

    length($inventory)

### Danger Level

    ($enemy_count * 2) + ($isNight ? 5 : 0)

### Full Name

    concat($firstName, " ", $lastName)

### Cleaned Weather String

    $weather.lower().trim()

---

## Best Practices

- Keep expressions simple  
- Break complex logic into multiple computed variables  
- Use descriptive variable names  
- Avoid circular dependencies  
- Validate expressions in the Manager  
- Prefer `concat()` for building strings  
- Use parentheses for clarity  

---

## Related Pages

[[Computed Variables]]  
[[Getting Started with the State Engine]]  
[[Introduction to the State Engine]]  
[[Home]]

---
