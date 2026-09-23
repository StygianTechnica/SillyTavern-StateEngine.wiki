# State Engine API Reference
Version 0.3 — Public API Surface
Last updated: 2026‑09‑22

The **State Engine API** provides a stable, namespaced, identity‑checked interface for SillyTavern extensions and UI modules to read, write, and orchestrate State Engine presets, variables, calendars, events, notifications, and dependency graphs. It sits between UI code and the core engine modules, enforcing invariants such as synchronous CRUD, namespace isolation, caller‑identity checking, and deterministic state behavior.

If you would like to write an extension that makes use of the State Engine's API, feel free to make use of the boilerplate code [here](https://github.com/StygianTechnica/SillyTavern-StateEngine-ExtensionTemplate).

---------------------------------------------------------------------

## 1. Overview

UI Layer
↓
State Engine API (`src/api/*`)
↓
Core Engines (`src/core/*`, `src/events/*`)

The API layer provides:
- Namespaced preset & variable CRUD
- Calendar definition & formatting
- Namespaced event registration & dispatch
- Dependency graph introspection
- Automatic prompt chunking (no manual scoping to configure)
- Extension registration, discovery & capability graph
- A shared notification surface
- Independent preset execution & scheduling

It delegates to the core engines rather than replacing them. Every exported function is reachable through `stateEngine.*` (`src/api/index.js` re-exports every module below onto one object) via an ES module import of that file; the World Info surface (Section 16) is additionally exposed globally as `window.StateEngineWI` once the extension has loaded, for callers that cannot import its source path directly.

---------------------------------------------------------------------

## 2. Namespace Model

Everything is addressed as:

namespace + name

but the DELIMITER differs by what's being addressed:
- **Variables** are stored under `namespace__name` (double underscore) — e.g. `se__mood`, `pp__health`, `sb__sceneActive`. A dot is deliberately never used here: a calculated variable's expression treats `.` as property access (`arr.length`), so a dotted identifier would never tokenize as a single variable reference.
- **Events** are addressed as `namespace.eventName` (a single dot) — e.g. `pp.rollDice`.

Rules:
- Extensions must claim a namespace (`createNamespace`, Section 3) before creating anything.
- Variables and presets inherit the namespace of whoever created them.
- Write isolation is strict: extensions may only mutate their own namespace's presets, variables, capabilities, and notifications — enforced by the caller‑identity check (Section 3.1) on every write, not just documented as a convention.
- Reads of your own namespace's presets/variables (`getVariable`, `listVariables`, `listPresets`) are also identity‑checked. A handful of read-only surfaces are deliberately open to ANY caller regardless of namespace: `getNamespaces`, `getCapabilityGraph`/`getExtensionsProviding`, `getRegisteredExtensions`/`getExtensionRegistration`, `getDependencies`/`getDependents`, `getNotifications`, and `getIndependentPresetStatus` — these exist for cross-extension discovery and necessarily expose the target namespace's data.
- Events follow the namespace rule too: `fireEvent`'s target namespace is read off the event name's own prefix.

---------------------------------------------------------------------

## 3. Caller Identity
`src/api/identity.js` — imported directly (it is not part of the `stateEngine.*` façade object in Section 1)

Every namespaced write in this API takes `(extensionId, instanceId, ...)` as its first two arguments and validates them BEFORE doing anything else — a wrong instance or a namespace you don't own throws immediately, it never silently no‑ops.

ensureInstanceId()
Returns this browser tab's instance token (`settings.extensions.se.instanceId`), creating it on first use. Not a security boundary against hostile code in the same page — it catches wrong‑instance/wrong‑namespace mistakes (stale references, mismatched wiring), nothing more.

createNamespace(extensionId, instanceId, namespace)
`src/api/namespace-manager.js`. Claims `namespace` for `extensionId`. Idempotent for the SAME extension re‑claiming the same namespace (returns the existing record); throws if the namespace is taken by someone else, or if this extension already owns a different one. Call this once, every load, before anything else. A namespace must start with a letter and contain only letters/digits (no `_`, no `.`).

getNamespaces()
Every currently‑claimed namespace (including the built‑in `se`). No identity required.

validateNamespace(namespace) / ownsNamespace(extensionId, namespace)
Existence and per‑caller‑ownership checks, used internally by every other module — exported for callers that want to check before attempting a write.

### 3.1 What gets checked, exactly

- A function whose signature carries an explicit namespace (`createPreset`, `createVariable`, `registerEventSource`, ...) checks that `extensionId` owns THAT namespace.
- A function with no namespace argument (`declareCapabilities`, `notify`, `registerNotificationCallback`, ...) resolves the caller's OWN namespace via `resolveCallerRecord(extensionId, instanceId)` and scopes the write to it — you cannot act on someone else's namespace through these at all.

---------------------------------------------------------------------

## 4. Extension Registration API
`src/api/extension-registration.js`, `src/api/extension-registry.js`

Namespace claiming (`createNamespace`, Section 3) and registration (below) are two separate steps: claiming gets you a namespace to write into; registering DECLARES what you provide there, for discovery by other extensions. Pure metadata — registering creates no presets or variables.

registerExtension(extensionId, instanceId, metadata)
`metadata: { namespace, variables?, capabilities?, dependsOn?, description? }`. `variables` must be fully‑qualified names in your own namespace (`pp__mood`, not `mood`). Replaces (does not merge with) any previous registration — omitting a field clears it.

unregisterExtension(id)
Removes an extension's namespace record and every preset/variable it owns.

getRegisteredExtensions()
`{ [extensionId]: registration }` for every extension that has called `registerExtension`. No identity required.

getExtensionRegistration(extensionId)
One extension's registration, or `null`.

---------------------------------------------------------------------

## 5. Preset API
`src/api/preset-api.js`

Presets are addressed as `(namespace, name)`.

createPreset(extensionId, instanceId, def)
`def: { namespace, name, description?, triggers?, showInTracker? }`. Returns the created preset (with its internal `id`), or `null` on a duplicate name/bad namespace (logged, never thrown for an ordinary validation failure — only an identity failure throws).

updatePreset(extensionId, instanceId, namespace, name, patch)
Renaming is routed through the core rename path so it stays in one place; `namespace`/`id` cannot be changed via patch.

deletePreset(extensionId, instanceId, namespace, name)
Deletes the preset AND every stored value for its variables (`deleteVariableValueEverywhere`), then refreshes macro registration.

activatePreset(extensionId, instanceId, chatId, namespace, name) / deactivatePreset(...)
Binds/unbinds a preset to a chat. Activating seeds default values, recalculates calculated variables, and refreshes macros for you — nothing further to call.

listPresets(extensionId, instanceId, namespace)
Every preset owned by `namespace`.

---------------------------------------------------------------------

## 6. Variable API
`src/api/variable-api.js`

Variables are addressed as `{ namespace, presetName, variableName }` (the LOCAL name — the qualified form `namespace__variableName` is what's actually stored).

createVariable(extensionId, instanceId, def)
`def` is a full variable definition (see field list below); the qualified name is derived, not passed directly. Never pass `def.value` — a variable's value is never set through its definition. Returns the created definition or `null`.

updateVariable(extensionId, instanceId, ref, patch)
Merges `patch` onto the existing definition and re‑validates. Renaming (`patch.name`) re‑qualifies into the SAME namespace only — you cannot move a variable to another namespace this way. `patch.value` is rejected the same as `createVariable`.

deleteVariable(extensionId, instanceId, ref)
Removes the definition and its stored value everywhere.

getVariable(extensionId, instanceId, ref) / listVariables(extensionId, instanceId, namespace, presetName)
Reads, identity‑checked to your own namespace.

### 6.1 Definition fields (every type)

    name, label, description
    scope                "chat" | "global"
    type                  string | number | boolean | enum | array
                          | calculated | datetime | image | imageList | imageMap
    defaultValue
    resetOnNewChat        boolean
    showInTracker         boolean, default true
    behaviors             { increment, prompted }  (booleans)
    increment             { delta, triggers, tick_mode, tick_on, tick_every,
                             operation, operand }
    prompted              { instructions }

### 6.2 Type‑specific fields

    number      min, max
    boolean     flagMode  — a one-way flag: once true, only a manual
                Tracker edit can set it back to false
    enum        enumValues: [...]
    array       itemType, itemEnumValues, itemSchema, maxLength, unique, sorted
    calculated  dependencies: [...], expression (Tiny Expression DSL —
                see the DSL spec)
    image /
    imageList /
    imageMap    currentKeyVariable (imageMap only — another variable in the
                preset whose value picks the map's current key)
    datetime    calendar (an id from the Calendar API, below), unit ("seconds"),
                deltaSource, timeSemanticMode, datetimeMode — see 6.3

### 6.3 Datetime‑specific fields

    calendar            calendar id; defaults to "gregorian"
    deltaSource          '' | a fully-qualified type:'string' variable name in
                          the SAME preset. Whenever that variable's value
                          changes to non-blank text, it is parsed as a time
                          instruction and applied to this datetime, then reset
                          to ''.
    timeSemanticMode      'none' (default) | 'semanticTimeOfDay' — recognizes
                          plain time-of-day words ("morning", "the next
                          evening") in a PROMPTED answer to this variable.
                          Never affects deltaSource text. Forced to 'none'
                          when datetimeMode is 'dateOnly'.
    datetimeMode          'full' (default) | 'dateOnly' | 'timeOnly' — which
                          half of the moment is meaningful; the other half is
                          normalized away after every write.

A datetime's own automatic ticking is not a separate field — it's the same `behaviors.increment` / `increment.delta` every other incrementable type uses, with `delta` as a duration string (`"1h"`, `"1d"`, `"1mo"`, `"1y"`) instead of a number.

### 6.4 Calendar API
`src/api/variable-api.js` — identity via `resolveCallerRecord` (no namespace argument; calendar data itself is not namespaced)

getCalendarDefinitions(extensionId, instanceId) / getCalendarDefinition(extensionId, instanceId, calendarId)
Every calendar, or one by id.

createCalendarDefinition(extensionId, instanceId, def) / updateCalendarDefinition(..., calendarId, patch) / deleteCalendarDefinition(..., calendarId)
Custom/fantasy calendars (arbitrary months, hours‑per‑day, optional seasons and cycles). The built‑in `"gregorian"` calendar cannot be changed or deleted. These THROW on an invalid definition, a duplicate id, or (delete) a calendar still in use by a variable — the caller needs the reason.

listCalendarDefinitions(extensionId, instanceId)
Every calendar as an array.

generateRandomCalendarDefinition(extensionId, instanceId, options)
A random, valid, NOT‑yet‑stored fantasy calendar — pass its result to `createCalendarDefinition` to keep it.

formatDateTime(extensionId, instanceId, calendarId, scalarTime, options) / formatDateTimePartial(..., fields)
Format a stored scalar through a calendar's own rules (full/date/time/custom pattern styles, or individual fields like `month`/`season`/`cycle`).

assignCalendarToVariable(extensionId, instanceId, ref, calendarId)
Points an existing datetime variable at a different calendar. Stored values are NOT converted — they're simply read through the new calendar from then on.

---------------------------------------------------------------------

## 7. Event API
`src/api/event-api.js`

registerEventSource(extensionId, instanceId, info)
`info: { namespace, eventName, ... }`. Purely a declaration (for discovery) — it does not itself attach a listener.

fireEvent(extensionId, instanceId, chatId, "namespace.eventName")
Dispatches a namespace‑qualified event through the event engine's shared bus. Any code — including another extension — can listen for it via `SillyTavern.getContext().eventSource.on(eventName, ...)`; only DISPATCHING it is namespace‑restricted to its owner.

---------------------------------------------------------------------

## 8. Dependency Graph API
`src/api/dependency-graph.js` — read-only, no identity required

getDependencies(ref)
`ref: { namespace, presetName, variableName }`. The variables a calculated variable's expression depends on.

getDependents(ref)
Every variable (in the same namespace) whose `dependencies` list includes this one.

---------------------------------------------------------------------

## 9. Automatic Prompt Chunking
`src/core/prompt-chunking.js`

There used to be a manual, named-batch system here (`assignBatch`/`removeBatch`/`getBatch`/`getBatches`/`batchPrompt`, a `batch` field on every variable definition) — it's gone. It was built to solve context-size overload, but it actually shipped as a manual per-variable tagging system with no relationship to how large a prompt actually was, which was never the intent it was asked to serve. It has been replaced with what was actually wanted: fully automatic splitting, with nothing to call or configure per variable.

Every prompted/incrementable variable now simply participates in whichever prompted update reads it — the main per‑message update reads every one across every active preset for the chat; an independent preset (Section 12) reads every one in its own preset. Neither needs any per-variable scoping any more. When that variable pool would produce a single LLM call too large for the model's context, it is automatically split into several right‑sized, SEQUENTIAL calls instead (never in parallel) — governed by a plain settings field, `maxPromptedVariableChars` (a character budget per call, auto‑derived from SillyTavern's configured context size if left unset), not part of the namespaced `stateEngine.*` surface. There is nothing for a caller to do differently: an oversized variable set just works, split behind the scenes.

---------------------------------------------------------------------

## 10. Extension Capability Graph
`src/api/capability-graph.js`

A lightweight discovery layer, separate from registration (Section 4): what an extension PROVIDES and what it DEPENDS ON, as plain capability strings (`"ui.panel"`, `"data.inventory"`) — nothing here checks that a dependency's provider actually exists; that's for a consumer to resolve.

declareCapabilities(extensionId, instanceId, capabilities) / declareDependencies(extensionId, instanceId, capabilityList)
REPLACE (not merge) your own extension's list. Identity via your own namespace.

getCapabilityGraph()
`{ [extensionId]: { capabilities, dependsOn } }` for every extension that has claimed a namespace.

getExtensionsProviding(capability) / getExtensionCapabilities(extensionId) / getExtensionDependencies(extensionId)
Targeted lookups over the same data. No identity required — discovery is open.

---------------------------------------------------------------------

## 11. Notification API
`src/api/notification-api.js`

One shared surface for an extension to show an actionable message to the user (behind a single button in the chat UI, and in a panel) without building its own UI for it.

registerNotificationCallback(extensionId, instanceId, callbackId, fn) / unregisterNotificationCallback(...)
Registers the function to run when the user clicks a notification naming `callbackId`. Functions are NOT persisted — register again on every load.

notify(extensionId, instanceId, notification)
`notification: { message, severity?, callbackId?, id? }` — `severity` is `"info"` (default) / `"success"` / `"warning"` / `"error"`; `message` up to 500 characters. Reusing the same `id` REPLACES that notification instead of stacking a duplicate. Returns the notification's stored id.

clearNotification(extensionId, instanceId, id)
Removes one of YOUR OWN notifications.

getNotifications()
Every current notification, oldest first. No identity required.

invokeNotificationCallback(id)
What the notification panel calls when clicked — open to any caller, returns a Promise. Use `clearNotification` for your own cleanup instead of calling this directly.

---------------------------------------------------------------------

## 12. Independent Presets API
`src/api/independent-presets.js`

An "independent" preset runs its own prompted update on demand (or on a schedule) instead of participating in the standard per‑message flow — its own connection profile, temperature, header/rules text, and context. It always operates on every prompted/incrementable variable in its own preset (Section 9) — there is no separate scoping to configure.

createIndependentPreset(extensionId, instanceId, def) / updateIndependentPreset(..., namespace, name, patch) / deleteIndependentPreset(..., namespace, name) / listIndependentPresets(..., namespace) / toggleIndependentPreset(..., namespace, name, enabled)
CRUD built on top of the ordinary Preset API (Section 5) plus the independent‑preset config merge below. Update/delete/toggle all require the preset to already be an independent preset (`preset.independentPreset === true`).

configureIndependentPreset(extensionId, instanceId, namespace, name, config)
`config: { connectionProfileId?, temperature?, maxTokens?, promptedHeader?, promptedRules?, enabled?, historyLimit? }`. Merges into the existing config.

### 12.1 Context modes

updateIndependentPresetContext(extensionId, instanceId, namespace, name, context)
Its own entry point (not part of `configureIndependentPreset`'s generic merge), because `context` is never interpreted, validated, or mutated — it's handed to the model as-is.

independentContextMode(config) / isEmptyIndependentContext(context)
Resolves which of the three modes applies: `'extension'` (a non-empty `context` was set — used verbatim as the prompt context), `'chat-history'` (the default — the ordinary recent‑messages transcript is used, same as the main prompted update), or `'empty'` (`context` was explicitly set to `null`/`{}` — no context section at all).

### 12.2 Scheduling

updateIndependentPresetSchedule(extensionId, instanceId, namespace, name, schedule)
`schedule: { enabled, mode, value, calendar?, repeat? }`. `mode` is `"interval"` (repeats every duration), `"atTime"` (a specific moment, once unless `repeat: true`), `"delay"` (once, after a duration), or `"repeat"` (always recomputes the next future occurrence). `value` is a natural‑language time expression through the same parser datetime variables use — including semantic time‑of‑day words. `nextRun` is engine‑managed and never accepted from a caller. A real 30‑second timer plus a per‑message check run due schedules automatically; nothing further to call once a schedule is enabled. (A fifth mode from the original design, "threshold" — run when a variable crosses a value — remains unimplemented; it needs a comparison expression language this schema doesn't define yet.)

### 12.3 Status and execution

getIndependentPresetStatus(namespace, name)
`{ enabled, contextMode, lastRunAt, lastOutcome, lastError, changedVariables }`, or `null`. No identity required — read‑only, and the preset must already be visible via `listIndependentPresets`.

runIndependentPreset(extensionId, instanceId, chatId, presetRef)
Runs the update pipeline now, against a background LLM call. Returns a Promise (awaited internally, unlike the main prompted update's fire‑and‑forget). Deliberately NOT restricted to presets flagged `independentPreset: true` — this dispatcher works on any preset, by design, for backward compatibility; only the CRUD/status/schedule functions above require the flag.

---------------------------------------------------------------------

## 13. Invariants

- CRUD is synchronous (except `runIndependentPreset`, which is async by nature — it calls an LLM).
- Calculated variables cannot be externally set — their value is only ever produced by evaluating `expression`.
- A flag‑mode boolean can only be reset to `false` by a manual (Tracker) write, never a prompted/incremented one.
- Extensions may only modify their own namespace's presets, variables, events, and notifications — enforced by identity checks, not just convention.
- Namespace + qualified name is the true storage key (`namespace__localName` for variables).
- Macro registration is refreshed automatically by every write path that needs it (rename, preset delete, ...) — an extension does not need to call it itself.
- A variable's `def.value` is never accepted through `createVariable`/`updateVariable` — values flow through chat state, not the definition.

---------------------------------------------------------------------

## 14. Integration Notes

Core Engines
Delegates to `preset-manager.js`, `chat-state.js`, `calculated-engine.js`, `calendar-engine.js`, `schedule-engine.js`, and `event-engine.js` — this layer adds namespaced addressing and identity checking on top, it does not reimplement engine logic.

Persistence
All data is stored in `context.extensionSettings.state_engine` (no server, no filesystem — this is a browser extension).

---------------------------------------------------------------------

## 15. Current Status (2026‑09‑22)

- Full API layer implemented across presets, variables, calendars, events, capabilities, notifications, and independent presets (including scheduling)
- The earlier named-batch scoping system has been removed entirely and replaced with automatic prompt chunking (Section 9) — no manual per-variable configuration needed
- Caller‑identity enforcement is live on every namespaced write (Section 3) — no longer a known gap
- Nine variable types: string, number, boolean, enum, array, calculated, datetime, image, imageList, imageMap
- Independent presets support three context modes and four scheduling modes, running on a real timer
- World Info integration (conditional entry display, lorebook↔preset bindings, preset/lorebook-bundle export-import) is implemented — no longer a "future extension"

Known limitations:
- Threshold‑mode scheduling ("run when a variable crosses a value") is not implemented — it needs a comparison expression language this schema doesn't define yet
- Event‑driven independent‑preset triggers (run on any variable change) are not implemented
- `runIndependentPreset` is intentionally not restricted to presets flagged as independent — see 12.3

---------------------------------------------------------------------

## 16. World Info API
`src/world-info/wi-api.js` — exposed globally as `window.StateEngineWI` once the extension loads

A separate, already‑implemented surface for conditionally showing World Info/lorebook entries based on State Engine variable values, and for import/export. Every function takes `(extensionId, instanceId, ...)` first, checked the exact same way as `stateEngine.*` (Section 3) — World Info data itself is not namespaced, so no further ownership is checked (the same as the Calendar API, Section 6.4).

getWIConditions(extensionId, instanceId, entryKey) / setWICondition(..., entryKey, condition) / deleteWICondition(..., entryKey, index)
`entryKey` is `"<world>.<uid>"`. `condition: { variable, operator, value }` — operators include `equals`, `not_equals`, `greater_than`, `less_than`, `greater_or_equal`, `less_or_equal`, `contains`, `not_contains`, and array-aware `length_gt`/`length_eq`/`index_eq`. `setWICondition` APPENDS a condition (an entry can have several, all must pass); `getWIConditions` falls back to a legacy key for a condition saved before world names were normalized.

shouldDisplayWIEntry(extensionId, instanceId, entryKey)
Evaluates all of an entry's stored conditions against the current chat's variable values — what actually gates the entry's visibility.

getPresetsForLorebook(extensionId, instanceId, world, lorebookId) / bindPresetToLorebook(..., world, lorebookId, presetId) / unbindPresetFromLorebook(...)
Which State Engine preset(s) are bound to a given lorebook — binding a preset is what makes its variables available to that lorebook's WI conditions.

exportPreset(extensionId, instanceId, presetId) / importPreset(extensionId, instanceId, presetData)
A single preset as portable JSON (name, variables, prompt/model overrides, triggers, schedule, context — never `independentStatus`, which describes a specific install's run history) and back.

exportLorebookBundle(extensionId, instanceId, world, lorebookId?) / importLorebookBundle(extensionId, instanceId, bundle, options?)
Both async. Bundles a lorebook together with the State Engine preset(s) bound to it (and their WI conditions) into one portable object, and restores that bundle — for sharing a lorebook that depends on State Engine state without asking the recipient to separately import a matching preset.

---------------------------------------------------------------------

## 17. Future Extensions

The API is designed to support:
- Pretty Panels
- Scenario Builder
- Curator
- External integrations

These will use the namespaced, identity‑checked API surface (and the World Info surface, Section 16) to read/write State Engine data safely.
