# Input Module (`input` / `userInput`)

NeoLOVE exposes input via two global aliases pointing to the same table:
- `input`
- `userInput`

## API
- `input.isKeyDown(key) -> boolean`
- `input.isKeyPressed(key) -> boolean`
- `input.isKeyReleased(key) -> boolean`
- `input.isMouseDown(button?) -> boolean`
- `input.isMousePressed(button?) -> boolean`
- `input.isMouseReleased(button?) -> boolean`
- `input.getMouseWheel() -> (x, y)`
- `input.getLastKeyPressed() -> string?`
- `input.getCharPressed() -> string?`

## Keyboard functions

### `isKeyDown(key)`
True while key is held.

### `isKeyPressed(key)`
True only on the press frame.

### `isKeyReleased(key)`
True only on the release frame.

### Key name normalization
Key names are normalized before lookup:
- lowercase conversion
- non-alphanumeric characters removed

So these are equivalent:
- `"LeftShift"`
- `"left_shift"`
- `"left-shift"`
- `"LEFT SHIFT"`

Unknown key names raise an error.

### Common aliases
- `esc` -> `Escape`
- `return` -> `Enter`
- `ctrl` / `control` -> `LeftControl`
- `shift` -> `LeftShift`
- `alt` / `option` -> `LeftAlt`
- `super` / `meta` / `cmd` / `win` -> `LeftSuper`
- Arrow names like `leftarrow`, `arrowleft` -> `Left`

### Canonical key names (recommended)
Use these names for best clarity:

- Letters: `A`..`Z`
- Number row: `0`..`9`
- Function: `F1`..`F25`
- Arrows: `Left`, `Right`, `Up`, `Down`
- Navigation: `Home`, `End`, `PageUp`, `PageDown`, `Insert`, `Delete`
- Modifiers: `LeftShift`, `RightShift`, `LeftControl`, `RightControl`, `LeftAlt`, `RightAlt`, `LeftSuper`, `RightSuper`
- Locks/system: `CapsLock`, `NumLock`, `ScrollLock`, `PrintScreen`, `Pause`, `Menu`, `Back`
- Symbols: `Space`, `Tab`, `Enter`, `Backspace`, `Apostrophe`, `Comma`, `Minus`, `Period`, `Slash`, `Semicolon`, `Equal`, `LeftBracket`, `Backslash`, `RightBracket`, `GraveAccent`
- Numpad: `Kp0`..`Kp9`, `KpDecimal`, `KpDivide`, `KpMultiply`, `KpSubtract`, `KpAdd`, `KpEnter`, `KpEqual`
- International: `World1`, `World2`

## Mouse functions

### `isMouseDown(button?)`
### `isMousePressed(button?)`
### `isMouseReleased(button?)`

`button` defaults to `"left"` when omitted.

Accepted names:
- Left: `left`, `lmb`, `mouseleft`
- Right: `right`, `rmb`, `mouseright`
- Middle: `middle`, `mmb`, `mousemiddle`, `wheel`

Unknown button names raise an error.

## Other input helpers

### `getMouseWheel()`
Returns wheel delta tuple `(x, y)` for the current frame.

### `getLastKeyPressed()`
Returns canonical key name string or `nil`.

### `getCharPressed()`
Returns next typed character as string or `nil`.

This consumes from the text input queue, so call repeatedly to drain typed characters.

## Example: movement + actions + text input
```luau
local typed = ""

ecs.addSystem({
    update = function(self, dt)
        if input.isKeyDown("a") then player.x -= 200 * dt end
        if input.isKeyDown("d") then player.x += 200 * dt end

        if input.isKeyPressed("Space") then
            print("Jump")
        end

        if input.isMousePressed("left") then
            print("Fire")
        end

        local ch = input.getCharPressed()
        while ch do
            typed ..= ch
            ch = input.getCharPressed()
        end
    end
})
```
