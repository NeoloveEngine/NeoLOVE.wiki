# Hierarchy Module (`hierarchy.rs`)

This page documents the internal hierarchy structures used by runtime bookkeeping.

> This is an internal data model. Game logic usually works with Lua entity tables from `ecs` APIs.

## Types

### `type EntityId = usize`
Numeric ID for entities.

### `struct Entity`
Fields:
- `components: Vec<Component>`
- `children: Vec<EntityId>`
- `parent: Option<EntityId>`
- `id: EntityId`
- `luau_key: RegistryKey`

`luau_key` points to the Lua table instance for the entity.

### `struct Component`
Fields:
- `name: String`
- `this: mlua::Table`

## Notes
- Current runtime behavior is driven mostly by Lua-side component tables and registry values.
- The internal structs exist for Rust-side indexing and references.
