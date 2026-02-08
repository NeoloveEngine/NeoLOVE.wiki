# Main Module (`main.rs`)

This page documents engine bootstrap and command dispatch in `src/main.rs`.

## Responsibilities
- Defines module declarations.
- Configures Macroquad window settings.
- Handles CLI commands (`new`, `run`, `setup-path`).
- Runs PATH setup/update logic.
- Owns main frame loop and FPS text rendering.

## Window config
`window_conf()`:
- title: `NeoLOVE`
- swap interval: `0` (vsync disabled)

## Command dispatch
Inside `main()`:
- `setup-path`
- `new <project_name>`
- `run`
- fallback: `unrecognized`

No args -> prints `no arguments provided`.

## Frame loop (`run`)
- computes `dt` from `Instant` deltas
- calls `runtime.update(dt)`
- draws FPS text
- applies optional max-FPS sleep based on `runtime.max_fps()`
- awaits next frame

## PATH management
`setup_path_for_neolove()` resolves binary directory and updates user PATH.

Current behavior updates managed PATH entries when binary location changes, so rebuilding/updating NeoLOVE keeps PATH pointing at the latest executable directory.
