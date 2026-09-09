# FAQ — State Engine

This FAQ answers common questions about how the State Engine works, how variables behave, how prompts integrate with state, and how to troubleshoot issues.

If you're new or stuck, start here.

---

## General Questions

### **What is the State Engine?**
The State Engine is a deterministic world‑state system for SillyTavern.  
It stores variables, evaluates logic, and keeps your story or game consistent.

### **How is this different from the model’s memory?**
The model’s memory is unreliable and can drift.  
The State Engine is explicit, structured, and predictable.

### **Do variables persist across chats?**
Yes — unless they are marked **chat‑scoped**, in which case each chat has its own value.

### **Can I use State Engine variables in prompts?**
Yes. Use macros:

    {{ variableName }}

They update automatically.

---

## Variables

### **What types of variables can I create?**
Supported types:

- string  
- number  
- boolean  
- array  
- enum  
- calculated (computed)

### **Can I rename a variable?**
No. Variable names must remain unique and stable once created.

### **Can I delete a variable?**
Yes — delete it from the Manager.  
It will disappear from the Tracker immediately.

### **Can I edit computed variables?**
No. Computed variables are read‑only and derive their value from an expression.

### **Why does my variable show an error?**
Common causes:

- invalid expression  
- type mismatch  
- missing dependency  
- dependency cycle  
- unsupported operation  

Fix the issue in the Manager.

---

## Computed Variables

### **How do I reference other variables in expressions?**
Use the variable name directly:

    strength + dexterity

### **What functions does the DSL support?**
Only the following:

- lower()  
- upper()  
- trim()  
- length(array)  
- contains(array, value)

### **Can I concatenate strings?**
Yes — using `+`:

    firstName + " " + lastName

### **Can I use parentheses?**
Yes:

    (a + b) * 2

### **Why isn’t my computed variable updating?**
Check:

- the expression is valid  
- dependencies exist  
- types match  
- no cycles  
- the variable is saved  

---

## Presets

### **What are presets?**
Presets are collections of variables you can save, load, and reuse.

### **Can I have multiple presets?**
Yes — each preset is independent.

### **Can I load a preset into any chat?**
Yes. Loading a preset populates the Tracker with its variables.

### **Do presets store chat‑scoped values?**
No. Chat‑scoped values belong to the chat, not the preset.

---

## Tracker & Manager

### **What’s the difference between the Tracker and the Manager?**

**Tracker:**  
- live values  
- editing static variables  
- monitoring state  
- debugging computed output  

**Manager:**  
- creating variables  
- editing definitions  
- writing expressions  
- organizing presets  

### **Why does the Tracker show different values in different chats?**
Because the variable is **chat‑scoped**.

### **Why does the Manager show a dependency list?**
To help you understand how computed variables relate to others.

---

## Prompt Integration

### **How do I insert variable values into prompts?**
Use:

    {{ variableName }}

### **Why is my macro blank?**
Possible reasons:

- the variable is empty  
- the variable is false  
- the variable is 0  
- the variable is an empty array  
- the variable is in error state  

### **Can I format arrays in prompts?**
Yes — either use them directly:

    {{ inventory }}

Or create a computed variable that formats them.

---

## Troubleshooting

### **My computed variable shows an error. What do I do?**
Check:

- spelling  
- types  
- missing variables  
- unsupported operations  
- dependency cycles  

Fix the expression in the Manager.

### **My macro doesn’t update. Why?**
Check:

- the variable is not in error  
- the variable is chat‑scoped and you’re in the correct chat  
- the variable name is spelled correctly  
- the preset is loaded  

### **The Tracker shows values but the prompt doesn’t.**
Make sure your prompt actually contains macros.

### **The Manager won’t save my variable.**
The definition is invalid — check the error banner.

---

## Related Pages

[[Core Concepts]]  
[[Variable Types]]  
[[Tracker UI]]  
[[Manager UI]]  
[[Computed Variables]]  
[[DSL Expression Guide]]  
[[Prompt Integration]]  
[[Getting Started with the State Engine]]  
[[Introduction to the State Engine]]  
[[Home]]

---
