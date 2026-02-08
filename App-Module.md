# App Module (`app`)

The `app` table controls global runtime settings.

## Fields and functions

### `app.bg`
Background color used when clearing the screen each frame.

Format:
```luau
app.bg = Color4(255, 255, 255, 255)
-- equivalent table form:
app.bg = { r = 255, g = 255, b = 255, a = 255 }
```

All components should be in range `0..255`.

### `app.setMaxFps(fps: number?)`
Sets runtime FPS cap.

Behavior:
- `fps > 0` and finite: enables cap at that value.
- `nil`, `<= 0`, NaN/Inf: disables cap.

Examples:
```luau
app.setMaxFps(144)
app.setMaxFps(30)
app.setMaxFps(nil) -- uncapped
```

### `app.getMaxFps() -> number?`
Returns current cap or `nil` when uncapped.

## Notes
- Engine default is `60` FPS cap.
- VSync is disabled at window config level, so `setMaxFps` is the primary frame limiter.

## Example
```luau
app.bg = Color4(20, 24, 30)
app.setMaxFps(120)

print("Current cap:", app.getMaxFps())
```
