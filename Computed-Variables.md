# Computed Variables

Computed variables are one of the most powerful features of the State Engine.  
They allow you to define values that are automatically derived from other variables using expressions.  
Unlike static variables, computed variables are **dynamic**, **read‑only**, and **always up‑to‑date**.

This page explains what computed variables are, how they work, how to format expressions, and how to avoid common pitfalls.

---

## What Are Computed Variables?

A computed variable is a variable whose value is determined entirely by an **expression**.  
It is recalculated whenever any of its dependencies change.

Computed variables:

- Have type **calculated**  
- Contain an expression instead of a manual value  
- Cannot be edited directly  
- Cannot be incremented  
- Do not store state  
- Always reflect the latest values of referenced variables  
- Are validated automatically  
- Show errors if the expression fails  

They are ideal for building **derived values**, **game mechanics**, **story logic**, and **dynamic systems**.

---

## Referencing Other Variables

Inside a computed variable expression, you reference other variables using their **fully‑qualified names**:

    namespace.variableName

Examples:

    se.strength
    se.dangerLevel
    se.storyFlags
    se.weather

This is different from prompt macros (`{{ se.variableName }}`), which are used in your actual messages.

---

## Expression Syntax

Computed variables use a small, safe DSL (domain‑specific language).  
It supports arithmetic, boolean logic, string operations, array functions, and chaining.

### Arithmetic

    se.a + se.b
    se.a - se.b
    se.a * se.b
    se.a / se.b

### Boolean

    se.flag && se.otherFlag
    se.flag || se.otherFlag
    !se.flag

### Comparison

    se.hp > 10
    se.score == 0
    se.weather == "rainy"

### String Operations

    se.name.lower()
    se.name.upper()
    se.name.trim()
    concat(se.firstName, " ", se.lastName)

### Array Operations

    length(se.inventory)
    contains(se.inventory, "key")

---

## Chaining

You can chain operations together:

    se.weather.lower().trim()

You can also combine functions:

    concat(se.firstName.trim(), " ", se.lastName.trim())

Parentheses are allowed for grouping:

    (se.a + se.b) * 2

---

## Supported Functions

### concat(a, b, ...)
Concatenates strings.

### length(array)
Returns the number of elements.

### contains(array, value)
Checks whether an array contains a value.

### lower(), upper(), trim()
String methods applied to a variable.

---

## Examples

### Character Stats

    se.strength + se.dexterity

### Health System

    (se.maxHp - se.damageTaken)

### Inventory Count

    length(se.inventory)

### Danger Level

    (se.enemyCount * 2) + (se.isNight ? 5 : 0)

### Full Name

    concat(se.firstName, " ", se.lastName)

---

## Error Handling

If a computed variable fails to evaluate:

- The **Tracker** shows a red error banner  
- The **Manager** keeps the editor open  
- The console logs the underlying issue  

Common errors include:

- Referencing a variable that doesn’t exist  
- Type mismatches (e.g., adding a string to a number)  
- Using unsupported operations  
- Dependency cycles  

Fix the expression and save again.

---

## Best Practices

- Keep expressions simple  
- Break complex logic into multiple computed variables  
- Use descriptive variable names  
- Avoid circular dependencies  
- Validate expressions in the Manager  
- Use `.trim()` only when needed  
- Prefer `concat()` for building strings  

---

## When to Use Computed Variables

Use computed variables when:

- A value depends on other variables  
- You want automatic updates  
- You want deterministic logic  
- You want to avoid manually editing derived values  
- You want to centralize game/story mechanics  

Avoid computed variables when:

- You need to store state  
- You need manual control  
- You need user‑editable values  

---

## Next Steps

Return to:

[[Home]]

Or continue with:

[[Getting Started with the State Engine]]

Or explore:

[[DSL Expression Guide]]
