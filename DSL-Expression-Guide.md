    # DSL Expression Guide

    The State Engine includes a small, deterministic expression language (DSL) used for computed variables.
    This guide documents only the features actually implemented in the current State Engine DSL.

    If you are creating calculated variables, this page is essential.

    ------------------------------------------------------------------------------

    ## What the DSL Is

    The DSL is a minimal expression language designed to be:

        • Deterministic
        • Safe
        • Easy to read
        • Easy to debug
        • Purpose‑built for world‑state logic

    It supports arithmetic, boolean logic, comparisons, string methods, array functions,
    chaining, conditional expressions, and built‑in functions.

    ------------------------------------------------------------------------------

    ## Referencing Variables

    You reference other variables directly by name, with no prefix.

        strength
        dangerLevel
        story_flags
        weather
        hp
        inventory

    This is different from prompt macros ({{ variableName }}), which are used in your messages.

    ------------------------------------------------------------------------------

    ## Supported Operations

    ### Arithmetic (numbers only)

        a + b
        a - b
        a * b
        a / b

    ### Boolean

        flag && otherFlag
        flag || otherFlag
        !flag

    ### Comparison

        hp > 10
        score == 0
        weather == "rainy"
        dangerLevel != "low"

    ### Conditional (Ternary)

        condition ? valueIfTrue : valueIfFalse

    Rules:

        • condition must evaluate to a boolean
        • Only the selected branch is evaluated
        • Both branches must be valid expressions
        • Nested ternaries must be parenthesized:

              a ? "A" : (b ? "B" : "C")

    ### String Methods (only these three)

        name.lower()
        name.upper()
        name.trim()

    ### Array Functions

        length(inventory)
        contains(story_flags, "warning")

    These are the only array functions implemented.

    ------------------------------------------------------------------------------

    ## Built‑In Functions

    ### rand(n, trigger?)

    Returns a random integer in the range 1..n.

        rand(20)
        rand(diceSize)
        rand(20, rollTrigger)
        rand(diceSize, rollTrigger)

    #### Rules

        • n must evaluate to a positive integer
        • trigger is optional
        • If provided, trigger must evaluate to a boolean
        • rand() is pure:
            – no side effects
            – re‑evaluates only when its dependencies change
        • If both arguments are literals, the value never changes

    #### Dependency Behavior

    A variable using rand() must declare all identifiers used inside it:

        expression: "rand(diceSize, rollTrigger)"
        dependencies: ["diceSize", "rollTrigger"]

    The random value re‑rolls when:

        • n changes
        • trigger changes

    #### Examples

        rand(6)
        rand(diceSize)
        rand(20, rollTrigger)
        rand(20, (roundNumber % 2 == 0))
        rand(weatherDice, weatherPulse)

    ------------------------------------------------------------------------------

    ## Chaining

        weather.lower().trim()

        (strength + dexterity) * 2

        (a + b) * 2

    ------------------------------------------------------------------------------

    ## Type Rules

    The DSL enforces strict typing:

        • Arithmetic requires numbers
        • Boolean operations require booleans
        • String methods require strings
        • Array functions require arrays
        • Comparisons require compatible types
        • Ternary conditions require booleans
        • rand() requires:
            – n → positive integer
            – trigger → boolean (if provided)

    No implicit type coercion is performed.

    If types mismatch, evaluation fails.

    ------------------------------------------------------------------------------

    ## Error Handling

    If an expression fails:

        • The Tracker shows a red error banner
        • The Manager keeps the editor open
        • The console logs the underlying issue

    Common errors:

        • Referencing a variable that doesn’t exist
        • Type mismatches
        • Using unsupported operations
        • Dependency cycles
        • Ternary condition not boolean
        • Invalid nested ternary without parentheses
        • rand() argument count not 1 or 2
        • rand() first argument not a positive integer
        • rand() second argument not boolean

    Fix the expression and save again.

    ------------------------------------------------------------------------------

    ## Examples

    ### Character Stats

        strength + dexterity

    ### Health System

        (max_hp - damage_taken)

    ### Inventory Count

        length(inventory)

    ### Danger Level (with ternary)

        isNight ? 5 : 0

    ### Nested Ternary (requires parentheses)

        tier = isOpen ? "A" : (isReady ? "B" : "C")

    ### Cleaned Weather String

        weather.lower().trim()

    ### Boolean Logic

        isNight && isRaining

    ### Random Dice Roll

        rand(20)

    ### Random Dice Roll with Trigger

        rand(20, rollTrigger)

    ### Every Other Round

        rand(20, (roundNumber % 2 == 0))

    ------------------------------------------------------------------------------

    ## Best Practices

        • Keep expressions simple
        • Break complex logic into multiple computed variables
        • Use descriptive variable names
        • Avoid circular dependencies
        • Validate expressions in the Manager
        • Use parentheses for clarity
        • Use rand() triggers to control re‑roll timing
        • Avoid placing randomness directly inside deeply nested expressions

    ------------------------------------------------------------------------------

    ## Related Pages

        Computed Variables
        Getting Started with the State Engine
        Introduction to the State Engine
        Home
