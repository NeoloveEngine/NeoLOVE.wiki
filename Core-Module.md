# Core Module (`core`) and `Color4`

The `core` module provides built-in components.

`Color4` is a global helper function used by core and other APIs.

## Global helper: `Color4(r, g, b, a?)`
Returns a color table:
```luau
local white = Color4(255, 255, 255)
-- => { r=255, g=255, b=255, a=255 }
```

Values are clamped to `0..255`.

## `core` components

### `core.Rect2D`
Basic rectangle renderer.

Default state set in `awake`:
- `component.color = Color4(255,255,255,255)`
- `component.NEOLOVE_RENDERING = true`

Uses entity fields:
- `x`, `y`, `size_x`, `size_y`, `rotation`
- pivot behavior from `rotation_pivot` options

Example:
```luau
local e = ecs.newEntity("box", ecs.root, 100, 100)
e.size_x = 64
e.size_y = 64

local rect = ecs.addComponent(e, core.Rect2D)
rect.color = Color4(30, 180, 255)
```

### `core.RudimentaryTextLabel`
Simple text renderer.

Default state:
- `text = "Text Label"`
- `scale = 32`
- `dx = 0` (rendered width)
- `dy = 0` (rendered height)
- `color` is initialized in `awake`

Per update:
- Draws `component.text` at entity position/rotation.
- Stores measured text size back into `component.dx`, `component.dy`.

Example:
```luau
local label = ecs.newEntity("label", ecs.root, 24, 40)
local text = ecs.addComponent(label, core.RudimentaryTextLabel)
text.text = "Hello NeoLOVE"
text.scale = 42
text.color = Color4(0, 0, 0)
```

### `core.Image2D`
Texture renderer using an image handle from `assets`.

Required component field:
- `component.image` must be an `Image` userdata from `assets.loadImage(...)` or `assets.newImage(...)`.

Optional fields:
- `component.color` for tint (default white from `awake`).

Per update:
- Uploads image if dirty.
- Draws image at entity transform.
- Scales image to `entity.size_x`, `entity.size_y`.
- Supports pivot-aware rotation.

Example:
```luau
local sprite = ecs.newEntity("sprite", ecs.root, 140, 120)
sprite.size_x = 96
sprite.size_y = 96

local img = assets.loadImage("player.png")
local render = ecs.addComponent(sprite, core.Image2D)
render.image = img
render.color = Color4(255, 255, 255)
```

## Rendering flag
Core drawable components set `NEOLOVE_RENDERING = true`, so they are executed in the rendering phase (after non-render logic components).
