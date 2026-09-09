# Tracker UI

The Tracker UI is the live, real‑time view of your State Engine variables.  
It shows the current values of all variables, updates automatically when state changes, and allows you to edit static variables during a session.

If the Manager is where you *design* your world‑state, the Tracker is where you *use* it.

---

## What the Tracker Does

The Tracker provides:

- A live display of all variables  
- Real‑time updates  
- Manual editing for static variables  
- Automatic evaluation for computed variables  
- Error indicators  
- Dependency visibility  
- Chat‑scoped state separation  

The Tracker is an interface for viewing the variable state logic while using chat.

<img width="293" height="290" alt="image" src="https://github.com/user-attachments/assets/11343288-38a7-44f1-bc62-28015e6fce0b" />

---

## Layout Overview

Each variable appears as a row containing:

- **Name**  
- **Type**  
- **Current Value**  
- **Edit Controls** (for editable types)  
- **Error Indicators** (if applicable)  
- **Dependency Info** (for computed variables)  

Rows are compact and designed for quick scanning.

---

## Editing Static Variables

Static variables (string, number, boolean, array, enum) can be edited directly.

### String
Click the value → type a new value → press Enter.

### Number
Click the value → type a number → press Enter.

### Boolean
Click the toggle to switch between `true` and `false`.

### Array
Click the array editor icon → add/remove items → save.

### Enum
Click the dropdown → select one of the allowed options.

All changes take effect immediately.

---

## Computed Variables in the Tracker

Computed variables:

- cannot be edited  
- show their evaluated value  
- update automatically  
- display dependency information  
- show errors if evaluation fails  

Example:

    dangerLevel = (enemy_count * 2) + (isNight ? 5 : 0)

If `enemy_count` or `isNight` changes, the Tracker updates `dangerLevel` instantly.

---

## Chat‑Scoped Variables

If a variable is chat‑scoped:

- each chat has its own independent value  
- switching chats changes the displayed values  
- the Tracker updates automatically when you switch chats  

This allows multiple sessions to run in parallel without interfering with each other.

---

## Error Indicators

If a variable fails to evaluate or contains invalid data:

- the row displays a red error banner  
- the value may be blank  
- computed variables show the underlying issue  
- static variables show validation errors  

Common causes:

- invalid expression  
- type mismatch  
- missing dependency  
- dependency cycle  

Fix the issue in the Manager, then return to the Tracker.

---

## Dependency Display

Computed variables show their dependencies so you can understand how values relate.

Example:

    dangerLevel depends on: enemy_count, isNight

This helps you debug logic and understand update order.

---

## Refresh Behavior

The Tracker updates automatically:

- when you edit a variable  
- when a computed variable recalculates  
- when you switch chats  
- when presets load  
- when dependencies change  

No manual refresh is required.

---

## Best Practices

- Keep variable names short for readability  
- Use enums for constrained values  
- Use arrays for collections  
- Use computed variables for derived logic  
- Avoid editing variables during evaluation errors  
- Use chat‑scoping for session‑specific state  

---

## When to Use the Tracker

Use the Tracker when:

- actively roleplaying  
- running a game system  
- monitoring dynamic state  
- adjusting values mid‑session  
- debugging computed variables  
- verifying prompt macro output  

Use the Manager when:

- designing presets  
- creating variables  
- editing types  
- writing expressions  
- organizing systems  

---

## Related Pages

[[Manager UI]]  
[[Variable Types]]  
[[Computed Variables]]  
[[Prompt Integration]]  
[[Core Concepts]]  
[[Home]]

---
