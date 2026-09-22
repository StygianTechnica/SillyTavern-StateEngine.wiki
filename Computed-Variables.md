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

    se__strength
    se__dangerLevel
    se__storyFlags
    se__weather

This is different from prompt macros (`{{ se__variableName }}`), which are used in your actual messages.

---

## Expression Syntax

Computed variables use a small, safe DSL (domain‑specific language).  
It supports arithmetic, boolean logic, string operations, array functions, and chaining.

### Arithmetic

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

### String Operations

    se__name.lower()
    se__name.upper()
    se__name.trim()
    concat(se__firstName, " ", se__lastName)

### Array Operations

    length(se__inventory)
    contains(se__inventory, "key")

---

## Chaining

You can chain operations together:

    se__weather.lower().trim()

You can also combine functions:

    concat(se__firstName.trim(), " ", se__lastName.trim())

Parentheses are allowed for grouping:

    (se__a + se__b) * 2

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

    se__strength + se__dexterity

### Health System

    (se__maxHp - se__damageTaken)

### Inventory Count

    length(se__inventory)

### Danger Level

    (se__enemyCount * 2) + (se__isNight ? 5 : 0)

### Full Name

    concat(se__firstName, " ", se__lastName)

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
