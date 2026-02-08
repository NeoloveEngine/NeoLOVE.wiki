# ECS Module (`ecs`)

NeoLOVE uses an Entity-Component-System runtime.

`ecs` exposes entity creation, component attachment, and system registration.

## Quick API list
- `ecs.root`
- `ecs.newEntity(name, parent?, x?, y?) -> entity`
- `ecs.deleteEntity(entity)`
- `ecs.duplicateEntity(targetEntity, parent) -> entity`
- `ecs.findFirstChild(parent, name) -> entity?`
- `ecs.addComponent(entity, componentTemplate) -> component`
- `ecs.addSystem(systemTable)`

## `ecs.root`
The root entity created by the engine at startup.

- `name = "root"`
- `id = 0`
- Parent is `nil`.

Use it as default parent for top-level entities.

## `ecs.newEntity(name, parent?, x?, y?)`
Creates a new entity and inserts it into the hierarchy.

Parameters:
- `name: string`
- `parent: entity?` (optional)
- `x: number?` default `0`
- `y: number?` default `0`

Returns: the new entity table.

Default fields on new entity:
- `name`, `id`
- `x`, `y`
- `rotation = 0`
- `rotation_pivot = "topleft"`
- `z = 0`
- `size_x = 32`
- `size_y = 32`
- `components = {}`
- `children = {}`
- `parent` (if provided)

Example:
```luau
local player = ecs.newEntity("player", ecs.root, 100, 200)
player.size_x = 48
player.size_y = 48
```

## `ecs.deleteEntity(entity)`
Recursively deletes the entity and all descendants from runtime storage.

Behavior:
- Walks entity subtree and removes all IDs.
- Removes the entity from its parent's `children` array if parent exists.

Use with care: this is immediate for current runtime structures.

## `ecs.duplicateEntity(targetEntity, parent)`
Deep-copies an entity table and reparents it.

Behavior:
- Deep-copies nested tables.
- Assigns a new `id`.
- Sets `parent` to provided parent.
- Pushes clone into `parent.children`.
- Resets clone `children` to a new empty table.
- For each copied component:
  - sets `component.entity = newEntity`
  - calls `component.awake(newEntity, component)` if present

Returns: cloned entity.

## `ecs.findFirstChild(parent, name)`
Searches direct children only (not recursive).

Returns:
- matching child entity
- `nil` if not found

## `ecs.addComponent(entity, componentTemplate)`
Attaches a component to an entity.

Behavior:
- Deep-copies `componentTemplate`.
- Sets `component.entity` to target entity.
- Requires `component.awake` function; errors if missing.
- Calls `component.awake(entity, component)`.
- Pushes component into `entity.components`.

Returns: the attached component instance (the copy).

### Component shape
A component is a table, typically:
```luau
local MyComponent = {
    awake = function(entity, component)
        -- initialize state
    end,
    update = function(entity, component, dt)
        -- per-frame logic
    end,
}
```

`update` is strongly recommended; missing `update` will produce runtime errors when the engine tries to run component updates.

## `ecs.addSystem(systemTable)`
Registers a system object.

Expected system shape:
```luau
local mySystem = {
    update = function(self, dt)
        -- per-frame global logic
    end
}
```

Behavior:
- Systems are stored and their `update` function is called each frame.
- If `update` is missing, that system is skipped.

## Frame ordering summary
For each frame:
1. all systems run
2. all non-rendering components run
3. all rendering components run

Rendering components are those containing `NEOLOVE_RENDERING = true` (e.g., core draw components).

## Example
```luau
local mover = {
    awake = function(entity, component)
        component.speed = 140
    end,
    update = function(entity, component, dt)
        entity.x += component.speed * dt
    end,
}

local e = ecs.newEntity("runner", ecs.root, 40, 80)
ecs.addComponent(e, mover)

ecs.addSystem({
    update = function(self, dt)
        if e.x > window.x then
            e.x = -e.size_x
        end
    end,
})
```
