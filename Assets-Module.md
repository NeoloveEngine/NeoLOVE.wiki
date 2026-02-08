# Assets Module (`assets`)

`assets` provides image and sound loading/creation, handle-level editing, unloading, and cache garbage collection.

## API
- `assets.loadImage(path) -> Image`
- `assets.newImage(width, height, color?) -> Image`
- `assets.loadSound(path) -> Sound`
- `assets.newSound(sampleRate, channels, len, fill?) -> Sound`
- `assets.unloadImage(pathOrImage) -> boolean`
- `assets.unloadSound(pathOrSound) -> boolean`
- `assets.gc() -> (imagesCollected, soundsCollected)`

## Path resolution rules
For `loadImage`/`loadSound`:

1. Absolute paths are used directly.
2. Paths starting with `./`, `../`, `assets/`, or `assets\\` are resolved from project root.
3. All other relative paths are resolved under `<project_root>/assets/`.

Examples:
- `assets.loadImage("player.png")` -> `<project_root>/assets/player.png`
- `assets.loadImage("assets/ui/panel.png")` -> `<project_root>/assets/ui/panel.png`
- `assets.loadImage("./textures/p.png")` -> `<project_root>/./textures/p.png`

## Caching behavior
- `loadImage(path)` and `loadSound(path)` cache by canonicalized path.
- Re-loading same path returns existing handle when possible.
- If cached handle was unloaded, loading again restores data.

## Image handles
`assets.loadImage(...)` and `assets.newImage(...)` return `Image` userdata.

### Image methods
- `image:width() -> number`
- `image:height() -> number`
- `image:size() -> (width, height)`
- `image:getPixel(x, y) -> Color4 table`
- `image:setPixel(x, y, color)`
- `image:setPixel(x, y, r, g, b)`
- `image:setPixel(x, y, r, g, b, a)`
- `image:fill(color)`
- `image:fill(r, g, b)`
- `image:fill(r, g, b, a)`
- `image:upload()`
- `image:unload()`
- `image:isUnloaded() -> boolean`

Notes:
- Pixel bounds are checked; out-of-range errors.
- `setPixel`/`fill` mark the image dirty.
- `upload()` syncs dirty image data to GPU texture.
- `core.Image2D` also auto-uploads when rendering.

### Example: procedural checker texture
```luau
local img = assets.newImage(64, 64, Color4(255, 255, 255))

for y = 0, 63 do
    for x = 0, 63 do
        local odd = ((x // 8) + (y // 8)) % 2 == 1
        if odd then
            img:setPixel(x, y, 30, 30, 30)
        end
    end
end

img:upload()
```

## Sound handles
`assets.loadSound(...)` and `assets.newSound(...)` return `Sound` userdata.

### Sound format support
- Loading currently expects WAV data (`hound` reader).
- Samples are normalized to `[-1.0, 1.0]` internally.

### Sound methods
- `sound:sampleRate() -> number`
- `sound:channels() -> number`
- `sound:len() -> number` (sample count, interleaved)
- `sound:getSample(index) -> number`
- `sound:setSample(index, value)`
- `sound:upload()`
- `sound:unload()`
- `sound:isUnloaded() -> boolean`

Notes:
- `setSample` clamps to `[-1.0, 1.0]` and marks dirty.
- `upload()` re-encodes and prepares playback data.
- Indices are zero-based in runtime checks.

### `assets.newSound(sampleRate, channels, len, fill?)`
Creates a generated sound buffer.

- `fill` defaults to `0.0`.
- If length is not divisible by channel count, engine pads to a valid interleaved length.

## Unloading and GC

### `assets.unloadImage(pathOrImage)`
- Accepts a string path or image handle.
- Returns `true` if unloaded successfully, else `false`.

### `assets.unloadSound(pathOrSound)`
- Accepts a string path or sound handle.
- Returns `true` if unloaded successfully, else `false`.

### `assets.gc()`
Runs cache GC for dropped handles.

Returns:
```luau
local imagesCollected, soundsCollected = assets.gc()
```

## Error behavior
Common errors include:
- File read/decode failure.
- Out-of-bounds pixel/sample access.
- Using unloaded handles.

## Example: load, play, unload
```luau
local sfx = assets.loadSound("sfx.wav")
audio.playOnce(sfx, 0.8)

-- later
assets.unloadSound(sfx)
assets.gc()
```
