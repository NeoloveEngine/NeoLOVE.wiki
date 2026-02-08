# CLI Reference

This page documents NeoLOVE's command-line behavior.

## Commands

### `neolove new <project_name>`
Creates a new project folder in the current directory.

Created files/folders:
- `./<project_name>/neolove.toml`
- `./<project_name>/main.luau`
- `./<project_name>/assets/`

Default `main.luau` content:
```luau
print("Hello, <project_name>!")
```

Notes:
- Fails if the target folder already exists.
- `project_name` is interpreted relative to the current working directory unless you pass an absolute path.

### `neolove run`
Runs the project in the current directory.

Expected layout:
- A `main.luau` file in the current directory.

Runtime behavior:
- Initializes Lua runtime and built-in modules.
- Executes `main.luau`.
- Updates systems/components every frame.
- Draws an FPS number in the top-left corner.

### `neolove setup-path`
Forces a PATH setup/update for global `neolove` usage.

## Startup PATH behavior
NeoLOVE also attempts PATH setup automatically when the binary starts.

- If PATH was updated: prints a message asking you to open a new terminal.
- If PATH was already correct: no update message.
- If setup fails: prints a warning but continues.

## PATH update details

### Linux/macOS
NeoLOVE writes a managed section marked by:
```sh
# neolove path setup
```

Then writes the correct path line beneath it:
- fish: `set -gx PATH "<binary_dir>" $PATH`
- bash/zsh/profile: `export PATH="<binary_dir>:$PATH"`

If you rebuild/move NeoLOVE, this managed line is updated to the latest binary directory.

### Windows
NeoLOVE updates the user PATH via PowerShell:
- Removes stale NeoLOVE executable entries from old locations.
- Appends the current binary directory.

## Error outputs and fallback behavior
- Unknown command: prints `unrecognized`.
- No command provided: prints `no arguments provided`.
- Project creation/write failures are printed with explicit error messages.

## Minimal workflows

Create + run:
```bash
neolove new my_game
cd my_game
neolove run
```

Force PATH refresh:
```bash
neolove setup-path
```
