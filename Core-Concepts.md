# Core Concepts

This page explains the foundational ideas behind the State Engine.  
These concepts define how the system works, how state is represented, and how different parts of the engine interact.

If you understand these concepts, you will understand the State Engine itself.

---

## What Is “State”?

In the State Engine, **state** refers to any piece of information that describes the current condition of your world, scenario, character, or system.

Examples:

    se__weather = "foggy"
    se__hp = 12
    se__inventory = ["rope", "torch"]
    se__dangerLevel = "high"
    se__isNight = true

State is stored in **variables**, and variables are the building blocks of everything the engine does.

---

## Variables

A variable is a named piece of data with a type and a value.

Every variable has:

- A **name**  
- A **type**  
- A **default value**  
- A **current value**  
- Optional **dependencies** (for computed variables)  
- Optional **chat‑scoping**  

Variables are the core of the engine.  
Everything else exists to manage, update, or reference them.

---

## Variable Types

The State Engine supports several variable types:

- **string**  
- **number**  
- **boolean**  
- **array**  
- **enum**  
- **calculated** (computed variable)

Each type has specific rules for editing, validating, and evaluating.

---

## Static vs Computed Variables

### Static Variables
These variables store a value directly.

Examples:

    se__hp = 12
    se__weather = "rainy"
    se__isNight = false

They can be edited manually in the Tracker.

### Computed Variables
These variables derive their value from other variables using an expression.

Example:

    se__dangerLevel = (se__enemy_count * 2) + (se__isNight ? 5 : 0)

They cannot be edited manually.  
They update automatically whenever dependencies change.

---

## Presets

A **preset** is a saved collection of variables.

Presets allow you to:

- Build reusable systems  
- Organize related variables  
- Load configurations into any chat  
- Share logic modules with others  

Presets are the State Engine’s way of grouping and reusing world‑state definitions.

---

## The Tracker

The **Tracker** is the live view of your current state.

It shows:

- All variables  
- Their current values  
- Their types  
- Their dependencies  
- Errors or warnings  
- Whether they are chat‑scoped  

The Tracker is where you interact with state during a session.

---

## The Manager

The **Manager** is the configuration interface.

You use it to:

- Create variables  
- Edit variable definitions  
- Build presets  
- Organize systems  
- Validate expressions  
- Manage chat‑scoping  

The Manager is where you design your world‑state structure.

---

## Chat‑Scoped vs Global Variables

### Chat‑Scoped Variables
Each chat has its own independent value.

Use chat‑scoping for:

- HP  
- Inventory  
- Story flags  
- Temporary conditions  
- Session‑specific logic  

### Global Variables
Values persist across all chats.

Use global variables for:

- World rules  
- Permanent character traits  
- System‑level configuration  
- Shared mechanics  

---

## Deterministic Updates

The State Engine is **deterministic**, meaning:

- Variables update in a predictable order  
- Computed variables always evaluate the same way  
- No hallucinated state changes occur  
- Logic is explicit and controlled  

This is the core advantage over relying on the model’s memory.

---

## Dependencies

Computed variables depend on other variables.

Example:

    dangerLevel depends on enemy_count and isNight

The engine automatically:

- Tracks dependencies  
- Evaluates in correct order  
- Prevents cycles  
- Updates values when dependencies change  

This ensures consistent logic.

---

## Macros

Macros allow you to insert variable values into prompts:

    {{ variableName }}

Macros reflect the **current** value of the variable at the moment the prompt is sent.

Macros are how your world‑state becomes visible to the model.

---

## Why These Concepts Matter

Understanding these concepts helps you:

- Design better systems  
- Avoid errors  
- Build reusable presets  
- Structure your world logically  
- Keep your stories consistent  
- Create dynamic behavior  
- Integrate state into prompts cleanly  

The State Engine is powerful because it is simple, structured, and predictable.

---

## Related Pages

[[Introduction to the State Engine]]  
[[Getting Started with the State Engine]]  
[[Computed Variables]]  
[[DSL Expression Guide]]  
[[Home]]

---
