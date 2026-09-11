# Getting Started with the State Engine

This page is a practical, hands‑on guide to using the State Engine for the first time.  
If you want to learn by doing, this is the place to start.

---

## Step 1 — Enable the Extension

1. Open SillyTavern  
2. Go to **Extensions**  
3. Find **State Engine**  
4. Click **Enable**  
5. Open the **State Engine Manager** panel  

Once enabled, the engine begins tracking state immediately.

---

## Step 2 — Create Your First Variable

To create a variable:

1. Open the **Manager**  
2. Click **Add Variable**  
3. Choose a type (string, number, boolean, array, enum, calculated)  
4. Enter a **unique variable name**  
5. Set a default value  
6. Save  

Your new variable will appear in the **Tracker**.

---

## Step 3 — Understand the Tracker

The **Tracker** is your live view of the current state.

It shows:

- Variable names  
- Current values  
- Types  
- Dependencies  
- Error indicators  
- Hidden/visible status  

You can edit **static** variables directly.  
**Computed** variables update automatically.

---

## Step 4 — Edit Variables During a Session

Static variables can be changed at any time:

- Click the value  
- Type a new one  
- Press Enter  

Arrays and enums have dedicated editors.  
Booleans toggle with a click.

These changes take effect immediately.

---

## Step 5 — Insert Variables into Prompts

Use macros to reference variable values inside your prompts:

    {{ se.variableName }}

Examples:

    The weather is currently {{ se.weather }}.
    Your HP is {{ se.hp }}.
    You are carrying {{ se.inventory_count }} items.

Macros update automatically whenever the variable changes.

---

## Step 6 — Build a Simple Preset

Presets let you group variables into reusable systems.

To create one:

1. Open the **Manager**  
2. Click **New Preset**  
3. Add variables  
4. Save the preset  

Presets are ideal for:

- Character sheets  
- Game mechanics  
- Scenario logic  
- Environmental systems  

You can load presets into any chat.

---

## Step 7 — Use Chat‑Scoped Variables

Some variables should be unique per chat (e.g., HP, inventory, flags).

To make a variable chat‑scoped:

1. Open the variable in the Manager  
2. Enable **Chat‑Scoped**  
3. Save  

Each chat will have its own independent value.

---

## Step 8 — Try a Computed Variable

Computed variables derive their value from other variables.

Example expression:

    $strength + $dexterity

To create one:

1. Add a variable  
2. Choose **calculated**  
3. Enter an expression  
4. Save  

The value updates automatically whenever dependencies change.

---

## Step 9 — Watch for Errors

If something goes wrong:

- The Tracker shows a red error banner  
- The Manager keeps the editor open  
- The console logs details  

Common issues include:

- Missing variables  
- Type mismatches  
- Dependency cycles  

Fix the expression and save again.

---

## Step 10 — Continue Learning

Now that you’ve created variables, used macros, and built a preset, you’re ready for more advanced topics.

Continue with:

[[Computed Variables]]

Or return to:

[[Introduction to the State Engine]]
