# Runtime and Globals

This page describes runtime initialization order, frame order, and built-in globals.

## Initialization order
When `neolove run` starts:

1. `require` is installed (`TextRequirer`-based).
2. `mouse` and `window` globals are initialized.
3. `app` global is created.
4. Built-in modules are installed:
   - `input` / `userInput`
   - `audio`
   - `assets`
5. Engine API tables are created:
   - `ecs`
   - `transform`
   - `core` and global `Color4`
6. `die()` function is installed.
7. `main.luau` is loaded and executed.

## Per-frame update order
Each frame:

1. Refreshes:
   - `mouse = { x, y }`
   - `window = { x, y }`
2. Clears background using `app.bg`.
3. Runs all systems (`system.update(system, dt)`).
4. Collects entities and sorts by `z` ascending.
5. Runs non-rendering component updates (`component.update(entity, component, dt)`).
6. Runs rendering component updates after non-rendering components.

This means logic components are evaluated before rendering components in the same frame.

## Global tables and functions

### `mouse`
Updated each frame:
- `mouse.x: number`
- `mouse.y: number`

These are current mouse coordinates in window pixel space.

### `window`
Updated each frame:
- `window.x: number` (width)
- `window.y: number` (height)

### `app`
- `app.bg: Color4 table`
- `app.setMaxFps(fps: number?)`
- `app.getMaxFps() -> number?`

`setMaxFps` behavior:
- Positive finite number: enables FPS cap.
- `nil`, non-finite, or `<= 0`: disables cap.

Default cap is `60`.

### `die()`
Immediately exits the process with status code `1`.

### `require(...)`
Enabled for loading Luau modules from project files.

Example:
```luau
local playerController = require("./components/player")
```

### `Color4(r, g, b, a?)`
Global helper that returns a color table:
```luau
{ r = 255, g = 255, b = 255, a = 255 }
```

If `a` is omitted, alpha defaults to `255`.

## Entity defaults
`ecs.newEntity(...)` creates entities with these default fields:

- `name: string`
- `x: number`
- `y: number`
- `rotation: number = 0`
- `rotation_pivot: string = "topleft"`
- `z: number = 0`
- `size_x: number = 32`
- `size_y: number = 32`
- `components: {}`
- `children: {}`
- `parent` (if provided)
- `id` (assigned by engine)

## Rotation pivot compatibility
Middle pivot detection accepts any of:
- `entity.rotation_pivot = "middle"`
- `entity.rotation_pivot = "center"`
- `entity.rotationPivot = "middle" | "center"`
- `entity.rotation_pivot_middle = true`

Anything else uses top-left pivot.

## Related pages
- [App Module (`app`)](App-Module)
- [ECS Module (`ecs`)](ECS-Module)
- [Transform Module (`transform`)](Transform-Module)
- [Core Module (`core`) and `Color4`](Core-Module)
