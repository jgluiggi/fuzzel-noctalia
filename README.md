# fuzzel-noctalia

A small wrapper that makes `fuzzel` follow Noctalia's active color scheme.

`fuzzel` does not read Noctalia state directly, so this project does the sync for you by generating a small include file that `fuzzel` reads on launch.

## What it does

- Reads the active Noctalia theme from `qs`
- Resolves the matching predefined color scheme
- Prefers the local Noctalia scheme files when available
- Falls back to the remote color-scheme repo when needed
- Generates a `fuzzel` color include file automatically

## Requirements

- Arch Linux or another Wayland setup with Noctalia installed
- `fuzzel`
- `qs` from Noctalia / Quickshell
- `python3`

## Install step by step

### 1) Clone or copy this repository

If you have not cloned it yet:

```bash
git clone <repo-url> ~/programming/fuzzel-noctalia
```

If you already have the repo, just use the existing folder.

### 2) Install the wrapper script

Copy the wrapper into your local bin directory and make it executable:

```bash
mkdir -p ~/.local/bin
cp ~/programming/fuzzel-noctalia/fuzzel-noctalia ~/.local/bin/fuzzel-noctalia
chmod +x ~/.local/bin/fuzzel-noctalia
```

### 3) Tell `fuzzel` to include the generated color file

Create or edit `~/.config/fuzzel/fuzzel.ini`.

Keep your normal `fuzzel` options there, then add this line in the main section:

```ini
include=~/.cache/fuzzel-noctalia/noctalia-colors.ini
```

Example minimal config:

```ini
[main]
font=monospace:size=12
lines=12
width=35
terminal=foot
include=~/.cache/fuzzel-noctalia/noctalia-colors.ini
```

If you already have a `fuzzel.ini`, you do not need to replace it — just add the `include` line.

### 4) Point your launcher to the wrapper

If you use Hyprland, change your menu launcher to the wrapper script.

In `~/.config/hypr/hyprland.conf`:

```ini
$menu = ~/.local/bin/fuzzel-noctalia
```

If you already have a `$menu` binding, replace the old `fuzzel` command with this wrapper.

### 5) Reload Hyprland

```bash
hyprctl reload
```

### 6) Verify the install

Run the wrapper directly:

```bash
~/.local/bin/fuzzel-noctalia --check-config
```

You should also see these generated files after it runs:

```bash
~/.cache/fuzzel-noctalia/noctalia-colors.ini
~/.cache/fuzzel-noctalia/debug.json
```

If you want to inspect the resolved theme data:

```bash
cat ~/.cache/fuzzel-noctalia/debug.json
```

## How it works

1. The wrapper asks Noctalia for the active state with:
   ```bash
   qs -c noctalia-shell ipc call state all
   ```
2. It resolves the predefined scheme name to the right scheme folder.
3. It reads the matching Noctalia palette.
4. It writes the `fuzzel` color block into:
   ```bash
   ~/.cache/fuzzel-noctalia/noctalia-colors.ini
   ```
5. `fuzzel` reads that file through `include=`.

## Notes

- This project is for a practical sync workflow, not native `fuzzel` integration.
- The wrapper prefers local Noctalia scheme files under:

  ```bash
  /etc/xdg/quickshell/noctalia-shell/Assets/ColorScheme
  ```

- If a local scheme is missing, it can fall back to the remote color-scheme repository.
- The wrapper keeps the last known Noctalia palette so it does not jump back to GTK colors on a temporary lookup failure.

## Uninstall

To remove it:

```bash
rm -f ~/.local/bin/fuzzel-noctalia
rm -f ~/.cache/fuzzel-noctalia/noctalia-colors.ini
rm -f ~/.cache/fuzzel-noctalia/debug.json
```

Then restore your old `fuzzel` config or launcher command if needed.
