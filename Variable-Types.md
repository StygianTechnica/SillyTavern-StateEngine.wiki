# Variable Types

The State Engine supports several variable types, each with specific rules for how values are stored, edited, validated, and used.
This page explains every variable type in the system, how they behave, and when to use them.

Understanding variable types is essential for designing clean, predictable world‑state systems.

---

## Variable Names

Every variable's stored/macro name is automatically prefixed with the namespace of the preset it belongs to, joined with a **double underscore** (`__`), not a dot:

    namespace__variableName

For a State Engine preset created in the manager modal, the namespace is `se` (e.g. `se__mood`, `se__hp`). An extension that reaches the State Engine through the [[API Reference]] claims its own namespace and gets its own prefix (e.g. `pp__health`).

The macro form is `{{getvar::namespace__variableName}}`.

(Event names use a different convention — a single dot, e.g. `pp.roll` — see the [[API Reference]].)

## Overview of Variable Types

The State Engine includes the following types:

- string
- number
- boolean
- enum
- array
- datetime
- image
- image list
- image map
- calculated (computed variable)

Each type has its own editing rules, validation rules, and use cases.

### Editability

Not every variable of a given type is manually editable from the Tracker panel. A variable is editable there only when nothing else already owns writing its value:
- **Calculated** variables are never editable — they are read-only, derived automatically.
- **Prompted** variables (the model writes their value from the roleplay) and **incremented** variables (a deterministic tick or model-driven boolean increments them) are not editable either, with one exception below.
- A **flag-mode boolean** (see Boolean, below) is always editable from the Tracker's pencil icon, even when it is also prompted or incremented — it's the only manual override that exists for resetting a one-way flag.
- **Image**, **image list**, and **image map** variables show a thumbnail in the Tracker but have no text-editing surface there at all (see Image types, below).

---

## String

A string stores text.

Examples (value shown in the Tracker):

    se__weather → "foggy"
    se__name → "Arden"
    se__mood → "tired"

### Editing
A static (non-prompted, non-incremented) string can be edited directly in the Tracker.

### Use Cases
- names
- descriptions
- labels
- environmental conditions
- dialogue flags

### Notes
String operations available to calculated variables (see the [[DSL Expression Guide]]):
- `.lower()`
- `.upper()`
- `.trim()`
- `.length`

---

## Number

A number stores numeric values.

Examples:

    se__hp → 12
    se__max_hp → 20
    se__enemy_count → 3

### Editing
A static number can be edited directly in the Tracker. Optional `min`/`max` constraints clamp any write (manual, prompted, or incremented) to that range.

### Use Cases
- health
- scores
- counters
- resource amounts
- difficulty values

### Notes
Numbers support arithmetic in computed variables:
- `+` `-` `*` `/` `%` (remainder)
- comparisons: `==` `!=` `<` `<=` `>` `>=`

---

## Boolean

A boolean stores either `true` or `false`.

Examples:

    se__isNight → true
    se__hasKey → false

### Editing
A static boolean toggles with a click in the Tracker.

**Flag mode** is an optional setting for a boolean: once a flag-mode boolean becomes `true`, only a manual edit in the Tracker can turn it back to `false` — a prompted update, an increment, or a calculated dependency change can never flip it back off on their own. This is for one-way story events ("the door has been opened") that should never silently reset. A flag-mode boolean always starts `false`, regardless of any configured default.

### Use Cases
- one-way story flags (flag mode)
- ordinary conditions and switches
- binary states

### Notes
Booleans support in computed variables:
- `&&` `||` `!`
- comparisons: `==` `!=`
- the ternary operator: `condition ? exprIfTrue : exprIfFalse`

---

## Array

An array stores an ordered list of values.

Examples:

    se__inventory → ["rope", "torch"]
    se__story_flags → ["warning", "fog"]

### Editing
Arrays have a dedicated row editor in the Tracker/manager modal — add, remove, and reorder items directly, rather than typing raw JSON.

Optional constraints on an array's definition:
- **item type** — `any`, `string`, `number`, `boolean`, `enum` (with its own allowed-values list), or `object` (a fixed field schema; object arrays are created through the API only, not the manager modal)
- **max length**
- **unique** — duplicate items are rejected
- **sorted** — items are kept in sorted order automatically

### Use Cases
- inventories
- collections
- lists of flags
- multi‑value states

### Notes
Array operations available to calculated variables:
- `.length`
- `.contains(value)` (strict equality)
- `target[index]` — a whole-number index into an array, or a key into an image map (see Image Map, below)

Arrays output as JSON‑style lists in prompts.

---

## Enum

An enum stores one value chosen from a predefined list.

Example:

    se__dangerLevel → "low"
    (allowed values: "low", "medium", "high")

The allowed-values list is part of the variable's own definition (set in the manager modal's editor, or via the API), not a separate declaration.

### Editing
A static enum uses a dropdown selector in the Tracker, limited to its own allowed values.

### Use Cases
- threat levels
- weather types
- character classes
- modes
- states with limited options

### Notes
Enums are ideal when values must be constrained. A calculated or incremented enum can also **cycle** through its allowed values in order (an "increment" operation for this type).

---

## Datetime

A datetime variable tracks a moment in time — a single scalar (seconds) under the hood, always shown and edited in structured form.

Examples:

    se__clock → "2026-09-18 22:00:00"

### Calendars
Every datetime variable points at a **calendar definition**: the built-in Gregorian calendar (real leap years, twelve months), or a custom/fantasy calendar (any number of months of any length, its own hours-per-day, optional seasons and cycles). Calendars are managed separately from variables and can be shared by several datetime variables.

### Datetime mode
A datetime variable can be restricted to only half of a moment:
- **Full** (default) — both date and time are tracked.
- **Date only** — the time is always normalized to 00:00:00 after every update; the Tracker shows and edits only the date.
- **Time only** — the date is always normalized to a fixed reference day after every update; the Tracker shows and edits only the time (a bare "HH:mm:ss" is accepted).

### Editing
A static datetime is edited in the Tracker as an ISO date/time string (`YYYY-MM-DD HH:mm:ss`), or a plain number of seconds. A prompted datetime is instead updated by the model's own free-text answer ("advance 3 hours," "set time to 2026-09-18 22:00," "the next morning" — see Semantic time of day, below); an unparseable answer is skipped, never guessed at.

An **automatic tick** (advance by a fixed duration every message) uses the same "Incremented Behavior" mechanism every other incrementable type has — there is no separate "automatic time flow" toggle.

### Narrative jump source (deltaSource)
A datetime variable may name another (prompted, string-type) variable in the same preset as its jump source. Whenever that source variable's text changes to something non-blank ("3 days," "advance 1 hour," an absolute date), it's applied to the datetime and the source resets to blank — a convenient way to let the model narrate a time skip in its own words without owning the datetime field directly.

### Semantic time of day
Optionally, a datetime (Full or Time only, not Date only) can understand plain time-of-day words in a prompted answer instead of requiring an exact duration:

    morning → 08:00        dawn / sunrise → 06:00
    noon → 12:00            afternoon → 15:00
    evening → 18:00         sunset → 19:00
    night → 21:00           midnight → 00:00

"The next morning," "the next evening," and "the next night" (or any of the above with "the next" in front) also move to the following day.

### Use Cases
- in-story clocks and calendars
- scene timers
- fantasy-calendar worldbuilding (seasons, cycles, custom months)
- a pure time-of-day mood/schedule variable (Time only mode)

### Notes
A datetime variable defaults into its own "time" batch rather than the main prompt batch — see [[API Reference]] for batching.

---

## Image, Image List, Image Map

These three types hold **references** to images — a URL, an asset path, a resource id, or a base64 data URL — never the pixels themselves. Nothing in the State Engine fetches or validates the reference; it exists for display and extension use, never for narrative logic. Image variables never appear in prompts or World Info conditions, and the model is never asked for their value.

- **Image** — a single reference.
- **Image list** — an ordered list of references (drag-and-drop images onto the editor to add them). Can be incremented (rotated to the next image); an image or image map cannot.
- **Image map** — a set of references keyed by name, plus an optional **current key variable**: another variable in the preset whose current value picks which entry the Tracker shows.

### Editing
The Tracker shows a thumbnail (hover to enlarge) for whichever image is currently active. There is no text-value editor for an image variable in the Tracker — reference lists/maps are edited in the manager modal.

### Use Cases
- character/NPC portraits that change with mood or state (image map, keyed by a mood/emotion variable)
- a gallery or slideshow of scene images (image list)
- a single profile picture or icon (image)

---

## Calculated (Computed Variable)

A calculated variable derives its value from an expression over other variables in the same preset, using the [[DSL Expression Guide]] — a small, deterministic, side-effect-free language (no LLM involvement).

Example:

    se__dangerLevel = (se__enemy_count * 2) + (se__isNight ? 5 : 0)

### Editing
Calculated variables **cannot** be edited manually — the Tracker shows them read-only, with a calculator badge. They recalculate automatically whenever any variable in their `dependencies` list changes, and never accept a prompted or incremented write.

### Use Cases
- derived stats
- dynamic logic
- formatted strings
- conditional values
- dice rolls and random tables (`rand(n)` — the DSL's one deliberately non-deterministic built-in)

### Notes
Every identifier the expression references must be listed in the variable's own `dependencies` — this is what triggers recalculation and is checked at save time. See the full DSL syntax, including array/string operations, indexing (`target[index]`), comparisons, and the ternary operator, in:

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
- (flag mode) the value represents a one-way story event that should never silently reset

### Use an array when:
- multiple values must be stored
- order matters
- you need to track collections

### Use an enum when:
- the value must be one of a fixed set
- you want to prevent invalid input

### Use a datetime when:
- the value is a moment in time, a duration-driven clock, or a calendar date
- you want the model to be able to narrate time passing in its own words

### Use an image / image list / image map when:
- you need to show a picture, gallery, or portrait tied to state — never for logic the model or a calculated variable should read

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
