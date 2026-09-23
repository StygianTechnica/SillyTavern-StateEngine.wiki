# State Engine Variable Macros

## Overview
The State Engine extension allows you to define variables that track the state of your story, game, or roleplay session. These variables can be:

- Static  
- Calculated  
- Boolean  
- Number  
- String  
- Array  
- Enum  

You can insert these variable values directly into your prompts using **macros**. This page explains how macros work, how to use them, and how they interact with SillyTavern’s built‑in macro system.

---

## 1. What Are Macros?
Macros are placeholders inside your prompt text that get replaced with live variable values when you send a message.

Example:

    The current weather is {{ se__weather }}.

If your `weather` variable is `"GUSTY"`, the prompt becomes:

    The current weather is GUSTY.

Macros allow your prompts to dynamically reflect the current state of your world.

---

## 2. Two Macro Systems (Important!)

To understand how macros work, you need to know that SillyTavern uses **two different systems**:

### A. State Engine Variable Store (Extension)
This is where your variables actually live.

It handles:

- storing values  
- updating values  
- calculated variable evaluation  
- dependency tracking  
- persistence  
- chat‑specific state  
- hydration  
- tracker UI  
- manager UI  

This system **does not parse macros**.  
It simply holds the data.

### B. SillyTavern’s Built‑In Macro Engine
This is the system that actually expands macros in prompts.

It:

- scans your prompt for `{{ se__identifier }}`  
- calls a function registered for that identifier  
- replaces the macro with the returned value  
- runs automatically before sending the prompt  

This is the system the State Engine now uses for prompt interpolation.

---

## 3. Recommended Macro Syntax

### ✔ Use this syntax:

    {{ se__variableName }}

This is the official SillyTavern macro format.  
The State Engine registers a macro for **every variable name**, so this works for all variables.

### ✘ Do NOT use this anymore:

    {{getvar::variableName}}

This older notation only works if SillyTavern itself registers a `getvar` macro, which the State Engine does not do.  
It is deprecated and should not be used.

---

## 4. How Macros Work Internally

When the State Engine is enabled:

1. Every variable name is registered as a macro using SillyTavern’s API:

       context.registerMacro(name, () => currentValue)

2. When you write a prompt containing `{{ name }}`, SillyTavern calls the macro function.

3. The macro function returns the current value from your State Engine.

4. SillyTavern replaces the macro with that value.

5. The final prompt is sent to the model.

Macros always reflect the **latest** variable values.

---

## 5. Examples

### Static variable

    {{ se__weather }}

→ `GUSTY`

### Calculated variable

    {{ se__total_score }}

→ `17`

### Boolean

    {{ se__is_indoor }}

→ `true`

### Array

    {{ se__story_flags }}

→ ["warning", "fog"]

### Enum

    {{ se__threat_level }}

→ `high`

---

## 6. Macro Behavior Details

### Whitespace
Whitespace inside the braces is ignored:

    {{   se__strength   }}

works exactly the same as:

    {{ se__strength }}

### Case sensitivity
Variable names are **case‑sensitive**:

    {{ se__Strength }}   ❌ does not work
    {{ se__strength }}   ✔ works

### Live updates
If you edit a variable in the tracker or manager:

- the macro value updates immediately  
- no reload required  
- no refresh required  

### Chat‑specific values
If a variable is chat‑scoped:

- macros reflect the value for the current chat  
- switching chats updates macro values automatically  

---

## 7. What Macros Cannot Do (Yet)

Macros currently support **variable names only**.

These do **not** work:

    {{ se__strength + se__dexterity }}
    {{ se__weather.lower() }}
    {{ se__story_flags.length }}

These expressions are supported in **calculated variables**, but not in prompt macros.

Expression support may be added later.

---

## 8. Troubleshooting

### Macro shows “unknown”
This usually means:

- the variable name is misspelled  
- the variable name conflicts with another variable  
- the variable name was duplicated across presets  

The State Engine enforces **unique variable names** to prevent this.

### Macro doesn’t expand
Check:

- Is the State Engine enabled?  
- Is the variable name spelled exactly?  
- Are you using `{{ se__name }}` and not `{{getvar::name}}`?

### Macro expands to empty
This is normal if the variable value is:

- an empty string  
- an empty array  
- `false`  
- `0`  

---

## 9. Best Practices

✔ Use short, descriptive variable names  
✔ Use macros sparingly in long prompts  
✔ Use calculated variables for complex logic  
✔ Keep variable names unique  

---

## 10. Summary

- Use `{{ se__variableName }}` to insert variable values into prompts.  
- Do not use `{{getvar::variableName}}`.  
- The State Engine stores your variables.  
- SillyTavern’s macro engine expands them.  
- Everything updates live and automatically.  

This gives you a clean, powerful, and intuitive way to integrate world state directly into your prompts.
