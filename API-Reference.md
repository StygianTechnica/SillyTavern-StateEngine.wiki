# State Engine API Reference
Version 0.1 — Public API Surface  
Last updated: 2026‑09‑10

The **State Engine API** provides a stable, namespaced interface for SillyTavern extensions and UI modules to read, write, and orchestrate State Engine presets, variables, events, and dependency graphs. It sits between UI code and the core engine modules, enforcing invariants such as synchronous CRUD, namespace isolation, and deterministic state behavior.

---------------------------------------------------------------------

## 1. Overview

UI Layer  
↓  
State Engine API (`src/api/*`)  
↓  
Core Engines (`src/core/*`, `src/events/*`)

The API layer provides:
- Namespaced preset & variable CRUD  
- Namespaced event registration & dispatch  
- Dependency graph introspection  
- Independent preset execution  
- Extension registration & ownership rules  

It delegates to the core engines rather than replacing them.

---------------------------------------------------------------------

## 2. Namespace Model

Everything is addressed as:

namespace.name

Examples:
- se.mood  
- pp.health  
- sb.sceneActive  

Rules:
- Extensions must register a namespace before creating anything.
- Variables inherit the namespace of their preset.
- Write isolation is strict: extensions may only mutate their own namespaces.
- Reads are namespace‑scoped (cross‑namespace reads may be added later).
- Events follow the same namespace rules.

---------------------------------------------------------------------

## 3. Extension Registration API  
`src/api/extension-registry.js`

registerExtension(info)  
Claims a namespace for an extension.

unregisterExtension(id)  
Removes an extension and deletes all presets/variables it owns.

getRegisteredExtensions()  
Returns metadata for all registered namespaces.

---------------------------------------------------------------------

## 4. Preset API  
`src/api/preset-api.js`

createPreset(def)  
Creates a preset under def.namespace.

updatePreset(namespace, name, patch)  
Updates preset metadata. Renaming is routed through renamePreset().

deletePreset(namespace, name)  
Deletes a preset and its variables.

activatePreset(chatId, namespace, name)  
Binds a preset to a chat.

deactivatePreset(chatId, namespace, name)  
Unbinds a preset from a chat.

listPresets(namespace)  
Returns all presets owned by a namespace.

---------------------------------------------------------------------

## 5. Variable API  
`src/api/variable-api.js`

Variables are addressed as:
{ namespace, presetName, variableName }

createVariable(def)  
Creates a variable under a preset. Storage key is the qualified name.

updateVariable(ref, patch)  
Updates a variable definition. Calculated variables cannot be directly set.

deleteVariable(ref)  
Removes a variable and its stored values.

getVariable(ref)  
Returns a variable definition.

listVariables(namespace, presetName)  
Lists variables in a preset.

---------------------------------------------------------------------

## 6. Event API  
`src/api/event-api.js`

registerEventSource(info)  
Registers a namespaced event source.

fireEvent(chatId, "namespace.eventName")  
Dispatches a namespaced event through the event engine.

Events may only mutate state in their own namespace.

---------------------------------------------------------------------

## 7. Dependency Graph API  
`src/api/dependency-graph.js`

getDependencies(ref)  
Returns the variables a calculated variable depends on.

getDependents(ref)  
Returns variables that depend on the given variable. Scoped to the same namespace.

---------------------------------------------------------------------

## 8. Independent Presets API  
`src/api/independent-presets.js`

configureIndependentPreset(namespace, name, config)  
Stores configuration metadata on the preset.

runIndependentPreset(chatId, presetRef)  
Runs the preset’s update pipeline using a background LLM call.

Supports:
- Alternate LLM profiles  
- Sequential dispatch (future)  
- Batching (future)

---------------------------------------------------------------------

## 9. Invariants

- CRUD is synchronous.  
- Calculated variables cannot be externally set.  
- Extensions may only modify their own namespaces.  
- Events may only mutate their own namespaces.  
- Namespace + name is the true storage key.  
- Macro registration must be refreshed after any rename or preset change.

---------------------------------------------------------------------

## 10. Integration Notes

Core Engines  
Delegates to preset-manager, chat-state, calculated-engine, and event-engine.

Macro Registration  
Any variable rename or preset membership change must call refreshVariableMacros().

Persistence  
All data is stored in context.extensionSettings.state_engine.

---------------------------------------------------------------------

## 11. Current Status (2026‑09‑10)

- Full API layer implemented  
- Manager modal rewired to namespaced CRUD  
- Historical migration applied (`se.*`)  
- Qualified variable names displayed in UI  
- Independent preset runner implemented  
- Namespaced event dispatch added  

Known Issues:
- clonePreset() creates duplicate variable names  
- Variable rename does not migrate stored values  
- No caller‑identity enforcement yet

---------------------------------------------------------------------

## 12. Future Extensions

The API is designed to support:
- Pretty Panels  
- Scenario Builder  
- Curator  
- World Info modules  
- External integrations  

These will use the namespaced API surface to read/write State Engine data safely.
