# Transform Module (`transform`)

The `transform` module provides world-space utility functions.

## API
- `transform.getWorldPosition(entity) -> (x, y)`
- `transform.getWorldRotation(entity) -> rotation`
- `transform.doTheyOverlap(entitiesTable) -> boolean`

## `transform.getWorldPosition(entity)`
Returns entity world position, accounting for parent transforms and rotation pivots.

Example:
```luau
local x, y = transform.getWorldPosition(player)
```

## `transform.getWorldRotation(entity)`
Returns accumulated world rotation in radians.

Example:
```luau
local r = transform.getWorldRotation(weapon)
```

## `transform.doTheyOverlap(entitiesTable)`
Checks axis-aligned overlap between every pair of entities in the table.

Input format:
```luau
local colliding = transform.doTheyOverlap({player, enemy, wall})
```

Returns:
- `true` if any two entities overlap
- `false` otherwise

### Overlap model
Current implementation:
- Uses global position (`transform.getWorldPosition`)
- Uses `size_x` and `size_y`
- Axis-aligned rectangle overlap test

Notes:
- Rotation is not applied to collision bounds in this helper.
- This is a convenience broad-phase style check, not a full physics system.

## Pivot behavior
World transform math supports center pivot through any of:
- `entity.rotation_pivot = "middle"`
- `entity.rotation_pivot = "center"`
- `entity.rotationPivot = "middle" | "center"`
- `entity.rotation_pivot_middle = true`

Default is top-left pivot.
