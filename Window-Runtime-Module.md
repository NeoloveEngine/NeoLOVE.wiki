# Window Runtime Module (`window.rs`)

This page documents internal runtime behavior implemented in `src/window.rs`.

> This is an engine-internals page. Most game scripts should use the Lua-facing module pages instead.

## Responsibilities
`window.rs` owns the runtime loop bridge between Rust + Lua:
- Lua state creation and startup
- Global/module registration
- Entity/system storage and bookkeeping
- Transform math helpers
- Per-frame scheduling for systems/components/rendering

## Runtime struct
`Runtime` stores:
- entity registry map
- system registry key list
- project environment root path
- Lua state
- current entity ID allocator
- max-FPS cap storage

## Startup (`Runtime::start`)
Startup registers:
- `require`
- globals: `mouse`, `window`, `app`, `die`
- modules: `input`, `audio`, `assets`, `core`, `ecs`, `transform`

Then loads and executes project `main.luau`.

## Update (`Runtime::update(dt)`)
Frame stages:
1. refresh input/window globals
2. clear background (`app.bg`)
3. run system updates
4. sort entities by `z`
5. run non-rendering component updates
6. run rendering component updates

## Transform math
Public helpers:
- `get_global_transform(entity) -> (x, y, r)`
- `get_global_position(entity) -> (x, y)`
- `get_global_rotation(entity) -> r`
- `get_global_rotation_pivot(entity) -> (x, y)`
- `uses_middle_pivot(entity) -> bool`

Rotation pivot compatibility:
- `rotation_pivot`
- `rotationPivot`
- `rotation_pivot_middle`

## Entity creation defaults
`create_entity_table(...)` initializes fields and hierarchy linkage.

Defaults include:
- position, rotation, size
- component list table
- children table
- parent linkage (if given)

## System/component execution details
- Systems are any tables with `update` function.
- Components without `NEOLOVE_RENDERING` run in logic phase.
- Components with `NEOLOVE_RENDERING` are deferred to render phase.
- Component update signature: `(entity, component, dt)`.

## Error handling style
Runtime logs Lua errors to stderr and continues where possible.
Examples:
- missing component `update`
- system retrieval failures
- component iteration errors
