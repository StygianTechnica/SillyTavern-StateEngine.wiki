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

    You reference other variables by their fully‑qualified names:

        se.strength
        se.dangerLevel
        se.storyFlags
        se.weather
        se.hp
        se.inventory

    This is different from prompt macros ({{ se.variableName }}), which are used in your messages.

    ------------------------------------------------------------------------------

    ## Supported Operations

    ### Arithmetic (numbers only)

        se.a + se.b
        se.a - se.b
        se.a * se.b
        se.a / se.b

    ### Boolean

        se.flag && se.otherFlag
        se.flag || se.otherFlag
        !se.flag

    ### Comparison

        se.hp > 10
        se.score == 0
        se.weather == "rainy"
        se.dangerLevel != "low"

    ### Conditional (Ternary)

        condition ? valueIfTrue : valueIfFalse

    Rules:

        • condition must evaluate to a boolean
        • Only the selected branch is evaluated
        • Both branches must be valid expressions
        • Nested ternaries must be parenthesized:

              se.a ? "A" : (se.b ? "B" : "C")

    ### String Methods (only these three)

        se.name.lower()
        se.name.upper()
        se.name.trim()

    ### Array Functions

        length(se.inventory)
        contains(se.storyFlags, "warning")

    These are the only array functions implemented.

    ------------------------------------------------------------------------------

    ## Built‑In Functions

    ### rand(n, trigger?)

    Returns a random integer in the range 1..n.

        rand(20)
        rand(se.diceSize)
        rand(20, se.rollTrigger)
        rand(se.diceSize, se.rollTrigger)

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

        expression: "rand(se.diceSize, se.rollTrigger)"
        dependencies: ["se.diceSize", "se.rollTrigger"]

    The random value re‑rolls when:

        • n changes
        • trigger changes

    #### Examples

        rand(6)
        rand(se.diceSize)
        rand(20, se.rollTrigger)
        rand(20, (se.roundNumber % 2 == 0))
        rand(se.weatherDice, se.weatherPulse)

    ------------------------------------------------------------------------------

    ## Chaining

        se.weather.lower().trim()

        (se.strength + se.dexterity) * 2

        (se.a + se.b) * 2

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

        se.strength + se.dexterity

    ### Health System

        (se.maxHp - se.damageTaken)

    ### Inventory Count

        length(se.inventory)

    ### Danger Level (with ternary)

        se.isNight ? 5 : 0

    ### Nested Ternary (requires parentheses)

        se.tier = se.isOpen ? "A" : (se.isReady ? "B" : "C")

    ### Cleaned Weather String

        se.weather.lower().trim()

    ### Boolean Logic

        se.isNight && se.isRaining

    ### Random Dice Roll

        rand(20)

    ### Random Dice Roll with Trigger

        rand(20, se.rollTrigger)

    ### Every Other Round

        rand(20, (se.roundNumber % 2 == 0))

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

       [[Computed Variables]]
       [[Getting Started with the State Engine]]
       [[Introduction to the State Engine]]
       [[Home]]
