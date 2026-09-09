# Manager UI

The Manager UI is the configuration and design interface for the State Engine.  
While the Tracker shows live values during a session, the Manager is where you **define**, **organize**, and **structure** your world‑state.

If you are building presets, creating variables, or editing logic, you will use the Manager.

---

## What the Manager Does

The Manager provides tools for:

- Creating new variables  
- Editing variable definitions  
- Choosing variable types  
- Writing computed expressions  
- Organizing variables into presets  
- Managing chat‑scoping  
- Validating expressions  
- Viewing dependency relationships  
- Saving and loading presets  

The Manager is the “authoring environment” for your state system.

---

## Layout Overview

<img width="824" height="773" alt="image" src="https://github.com/user-attachments/assets/d855cf32-5a84-4815-bc3b-973f89c8b7e3" />

The Manager UI typically includes:

- **Preset Selector** — choose which preset you are editing  
- **Variable List** — all variables in the current preset  
- **Add Variable Button** — create new variables  
- **Variable Editor Panel** — edit the selected variable  
- **Save / Delete Controls** — manage variable definitions  
- **Expression Editor** (for calculated variables)  
- **Chat‑Scoped Toggle**  
- **Type Selector**  
- **Default Value Input**  
- **Dependency Display**  

Each part of the interface is designed for clarity and fast iteration.

---

## Creating a Variable

To create a new variable:

1. Open the Manager  
2. Select a preset (or create a new one)  
3. Click **Add Variable**  
4. Enter a **unique name**  
5. Choose a **type**  
6. Set a **default value**  
7. Save  

The variable immediately appears in the Tracker.

---

## Editing a Variable

When you select a variable, the editor panel shows:

- Name  
- Type  
- Default value  
- Chat‑scoped toggle  
- Expression field (if calculated)  
- Enum options (if enum)  
- Array editor (if array)  

You can modify any part of the definition except:

- Computed variable values (they are derived)  
- Variable names already in use (must remain unique)  

Changes take effect immediately.

---

## Variable Types in the Manager

The Manager supports all variable types:

### String
Text input field.

### Number
Numeric input field.

### Boolean
Toggle switch.

### Array
Dedicated list editor.

### Enum
Dropdown with editable option list.

### Calculated
Expression editor with validation.

Each type has its own editing controls.

---

## Calculated Variables in the Manager

When editing a calculated variable, the Manager shows:

- Expression input  
- Dependency list  
- Validation status  
- Error messages (if any)  

The Manager validates expressions when you save:

- Type mismatches  
- Missing variables  
- Unsupported operations  
- Dependency cycles  

If validation fails, the variable is not updated until the expression is corrected.

---

## Preset Management

Presets allow you to group variables into reusable systems.

The Manager supports:

- Creating new presets  
- Renaming presets  
- Loading presets  
- Saving changes  
- Deleting presets  
- Exporting presets (if implemented)  
- Importing presets (if implemented)  

Presets are ideal for:

- Character sheets  
- Game mechanics  
- Scenario logic  
- Environmental systems  

---

## Chat‑Scoped Variables

The Manager allows you to mark variables as **chat‑scoped**.

When enabled:

- Each chat has its own independent value  
- Switching chats changes the displayed state  
- Global variables remain shared  

Use chat‑scoping for session‑specific values like:

- HP  
- inventory  
- temporary flags  
- encounter state  

Use global variables for persistent world rules.

---

## Dependency Visualization

For calculated variables, the Manager displays:

    depends on: variableA, variableB, variableC

This helps you understand:

- evaluation order  
- logic flow  
- potential cycles  
- how changes propagate  

Dependencies update automatically when expressions change.

---

## Error Handling

If a variable definition is invalid:

- The Manager shows an error banner  
- The Tracker displays the variable in error state  
- The expression editor highlights the issue  
- The console logs details (if enabled)  

Fix the definition and save again.

---

## Best Practices

- Keep variable names short and descriptive  
- Use enums for constrained values  
- Use arrays for collections  
- Use calculated variables for derived logic  
- Avoid circular dependencies  
- Group related variables into presets  
- Validate expressions frequently  
- Use chat‑scoping for session‑specific state  

---

## When to Use the Manager

Use the Manager when:

- designing a preset  
- creating new variables  
- editing types or default values  
- writing expressions  
- organizing systems  
- debugging dependency issues  

Use the Tracker when:

- actively roleplaying  
- monitoring live state  
- adjusting values mid‑session  

---

## Related Pages

[[Tracker UI]]  
[[Variable Types]]  
[[Computed Variables]]  
[[Core Concepts]]  
[[Prompt Integration]]  
[[DSL Expression Guide]]  
[[Home]]

---
