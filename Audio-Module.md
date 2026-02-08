# Audio Module (`audio`)

`audio` controls playback of `Sound` handles from the `assets` module.

## API
- `audio.play(sound, looped?, volume?)`
- `audio.playOnce(sound, volume?)`
- `audio.stop(sound)`
- `audio.setVolume(sound, volume)`

All functions expect `sound` as userdata returned by:
- `assets.loadSound(...)`
- `assets.newSound(...)`

## `audio.play(sound, looped?, volume?)`
Starts playback.

Parameters:
- `looped` default `false`
- `volume` default `1.0`, clamped to `[0.0, 1.0]`

Example:
```luau
local music = assets.loadSound("music.wav")
audio.play(music, true, 0.4)
```

## `audio.playOnce(sound, volume?)`
Convenience one-shot playback (`looped = false`).

Example:
```luau
local click = assets.loadSound("ui_click.wav")
audio.playOnce(click, 0.9)
```

## `audio.stop(sound)`
Stops playback for that sound instance.

## `audio.setVolume(sound, volume)`
Adjusts playback volume for that sound instance.

- `volume` is clamped to `[0.0, 1.0]`.

## Sound readiness
Before playback/volume operations, NeoLOVE ensures sound data is uploaded.

If sound cannot be prepared, functions error with messages like:
- `sound is unloaded`
- `sound is not ready`

## Example
```luau
local laser = assets.loadSound("laser.wav")

ecs.addSystem({
    update = function(self, dt)
        if input.isMousePressed("left") then
            audio.playOnce(laser, 0.6)
        end
    end
})
```
