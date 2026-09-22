# Prompt Integration

This page explains how State Engine variables are inserted into prompts, how macros work, how values update, and how to structure your prompts so the model receives accurate, deterministic world‑state information.

Prompt Integration is how your variables become visible to the model.

---

## What Prompt Integration Is

Prompt Integration is the process of embedding State Engine variable values directly into your prompt text using **macros**.

When you write:

    {{ se__variableName }}

The State Engine replaces that macro with the **current value** of the variable at the moment the prompt is sent.

This allows your prompts to reflect live world‑state.

---

## Macro Syntax

Macros use the standard SillyTavern format:

    {{ se__variableName }}

Examples:

    The weather is {{ se__weather }}.
    Your current HP is {{ se__hp }}.
    You are carrying {{ se__inventory_count }} items.

Macros work for **all variable types**:

- string  
- number  
- boolean  
- array  
- enum  
- calculated  

---

## How Macro Expansion Works

When you send a message:

1. SillyTavern scans your prompt for `{{ se__variableName }}`  
2. The State Engine provides the current value of that variable  
3. SillyTavern replaces the macro with the value  
4. The final prompt is sent to the model  

This happens **every time** you send a message.

---

## Live Updating

Macros always reflect the **latest** variable values.

If you change a variable in the Tracker:

- the macro output updates immediately  
- no refresh required  
- no reload required  

If a computed variable changes:

- its macro output updates automatically  
- dependencies are evaluated first  
- the final value is inserted into the prompt  

---

## Using Arrays in Prompts

Arrays are inserted as JSON‑style lists:

    {{ se__inventory }}

Example output:

    ["rope", "torch", "map"]

If you want a formatted list, create a computed variable that produces a string:

    se__inventory_string = se__inventory.join(", ")

Then use:

    {{ se__inventory_string }}

---

## Using Booleans in Prompts

Booleans output as:

    true
    false

Example:

    Nighttime: {{ se__isNight }}

---

## Using Enums in Prompts

Enums output their selected value:

    se__dangerLevel = "high"

Prompt:

    Danger Level: {{ se__dangerLevel }}

---

## Using Calculated Variables in Prompts

Calculated variables behave exactly like static variables:

    {{ se__totalScore }}
    {{ se__dangerLevel }}
    {{ se__inventory_count }}

Their values are evaluated **before** macro expansion.

---

## Macro Best Practices

### Keep variable names simple

    se__hp
    se__weather
    se__dangerLevel

### Avoid long or complex names

    se__currentEnvironmentalThreatLevelStatusValue

### Use computed variables for formatting

Instead of:

    The danger level is {{ se__dangerLevel }} and the weather is {{ se__weather.lower().trim() }}.

Use:

    se__dangerString = se__dangerLevel
    se__weatherString = se__weather.lower().trim()

Then:

    The danger level is {{ se__dangerString }} and the weather is {{ se__weatherString }}.

### Keep macros out of system prompts unless necessary

Macros are best used in:

- character cards  
- scenario descriptions  
- world‑state blocks  
- user messages  
- system‑level logic blocks  

---

## Troubleshooting Macro Issues

### Macro shows nothing
The variable value may be:

- empty string  
- empty array  
- false  
- 0  

This is normal.

### Macro shows “unknown”
Usually caused by:

- misspelled variable name  
- variable not defined  
- variable name conflict  
- preset not loaded  

### Macro doesn’t update
Check:

- Is the variable chat‑scoped?  
- Are you editing the correct chat?  
- Is the variable computed and failing?  

### Computed variable errors
If a computed variable fails:

- the macro will output nothing  
- the Tracker will show an error  
- fix the expression in the Manager  

---

## Example Prompt Block

Here is a typical world‑state block using macros:

    World State:
    - Weather: {{ se__weather }}
    - Time of Day: {{ se__timeOfDay }}
    - Danger Level: {{ se__dangerLevel }}
    - Inventory: {{ se__inventory }}
    - HP: {{ se__hp }}

This block will always reflect the latest state.

---

## Example Character Card Integration

    Character Status:
    Name: {{ se__name }}
    Age: {{ se__age }}
    Health: {{ se__hp }}/{{ se__max_hp }}
    Mood: {{ se__mood }}
    Flags: {{ se__story_flags }}

This keeps the model aligned with your structured state.

---

## Related Pages

[[Computed Variables]]  
[[Core Concepts]]  
[[DSL Expression Guide]]  
[[Getting Started with the State Engine]]  
[[Introduction to the State Engine]]  
[[Home]]

---
