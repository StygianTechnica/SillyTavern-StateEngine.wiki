# Variable Types

The State Engine supports several variable types, each with specific rules for how values are stored, edited, validated, and used.  
This page explains every variable type in the system, how they behave, and when to use them.

Understanding variable types is essential for designing clean, predictable world‑state systems.

---

## Variable Names

Ids for variables will automatically be prefixed by a namespace which is defined by the preset it is a part of.  The default prefix for state engine presets is 'se'.  Extensions that access the state engine through the API may have different prefixes.  Refer to the [[API Reference]] for more detail.

    namespace.variableName

## Overview of Variable Types

The State Engine includes the following types:

- string  
- number  
- boolean  
- array  
- enum  
- calculated (computed variable)

Each type has its own editing rules, validation rules, and use cases.

---

## String

A string stores text.

Examples:

    se.weather = "foggy"
    se.name = "Arden"
    se.mood = "tired"

### Editing
Strings can be edited directly in the Tracker.

### Use Cases
- names  
- descriptions  
- labels  
- environmental conditions  
- dialogue flags  

### Notes
String methods available in computed variables:
- lower()  
- upper()  
- trim()  

---

## Number

A number stores numeric values.

Examples:

    se.hp = 12
    se.max_hp = 20
    se.enemy_count = 3

### Editing
Numbers can be edited directly in the Tracker.

### Use Cases
- health  
- scores  
- counters  
- resource amounts  
- difficulty values  

### Notes
Numbers support arithmetic in computed variables:
- +  
- -  
- *  
- /  

---

## Boolean

A boolean stores either `true` or `false`.

Examples:

    se.isNight = true
    se.hasKey = false

### Editing
Booleans toggle with a click in the Tracker.

### Use Cases
- conditions  
- switches  
- flags  
- binary states  

### Notes
Booleans support:
- &&  
- ||  
- !  

---

## Array

An array stores a list of values.

Examples:

    se.inventory = ["rope", "torch"]
    se.story_flags = ["warning", "fog"]

### Editing
Arrays have a dedicated editor in the Tracker.

### Use Cases
- inventories  
- collections  
- lists of flags  
- multi‑value states  

### Notes
Array functions available in computed variables:
- length(array)  
- contains(array, value)  

Arrays output as JSON‑style lists in prompts.

---

## Enum

An enum stores one value chosen from a predefined list.

Example definition:

    se.dangerLevel = "low"
    enum se.options: ["low", "medium", "high"]

### Editing
Enums use a dropdown selector in the Tracker.

### Use Cases
- threat levels  
- weather types  
- character classes  
- modes  
- states with limited options  

### Notes
Enums are ideal when values must be constrained.

---

## Calculated (Computed Variable)

A calculated variable derives its value from an expression.

Example:

    se.dangerLevel = (se.enemy_count * 2) + (se.isNight ? 5 : 0)

### Editing
Calculated variables **cannot** be edited manually.  
They update automatically whenever dependencies change.

### Use Cases
- derived stats  
- dynamic logic  
- formatted strings  
- counters  
- conditional values  

### Notes
See the full DSL syntax in:

[[DSL Expression Guide]]

---

## Choosing the Right Type

### Use a string when:
- the value is text  
- the value is descriptive  
- the value is not numeric  

### Use a number when:
- the value is numeric  
- arithmetic is required  

### Use a boolean when:
- the value is binary  
- the value represents a condition  

### Use an array when:
- multiple values must be stored  
- order matters  
- you need to track collections  

### Use an enum when:
- the value must be one of a fixed set  
- you want to prevent invalid input  

### Use a calculated variable when:
- the value depends on other variables  
- the value should update automatically  
- the value should not be manually edited  

---

## Related Pages

[[Core Concepts]]  
[[Computed Variables]]  
[[Prompt Integration]]  
[[DSL Expression Guide]]  
[[Getting Started with the State Engine]]  
[[Introduction to the State Engine]]  
[[Home]]

---
