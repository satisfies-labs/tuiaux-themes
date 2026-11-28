# Contributing a theme

Thanks for making tuiaux prettier. A theme is one TOML file; an owner reviews every pull request.

## 1. Write the file

Create `themes/<id>.toml`. The id is the file name: lowercase letters, digits and dashes
(`solarized-dark`, `my-theme-2`). It's what users put in `theme.name`, so it can't change later.

```toml
name = "Solarized Dark"   # shown in the theme picker
author = "your-github-handle"
variant = "dark"          # "dark", "light", or "auto" if it follows the terminal's colors

[colors]                  # all 11 are required
bg = "#002b36"            # background
surface = "#073642"       # header, dialogs, inputs
selection = "#0a4552"     # selected row
line = "#586e75"          # borders, separators
text = "#eee8d5"          # main text
muted = "#93a1a1"         # secondary text
accent = "#268bd2"        # focus, keys, links
success = "#859900"       # ● success
running = "#b58900"       # ◌ running
failure = "#dc322f"       # ● failure
idle = "#657b83"          # ○ idle, skipped, cancelled
```

A color is `"#rrggbb"`, `"default"` (the terminal's own foreground/background) or `"ansi:0"` to
`"ansi:15"` (the terminal's palette).

## 2. Try it

Copy the file to `~/.config/tuiaux/themes/`, start `tuiaux` and pick it with `Ctrl-K` → **Change theme…**.
Check that the four status colors are easy to tell apart and that `muted` text is still readable.

To run the same check as CI, from a tuiaux checkout: `bun run themes check <path-to-this-repo>/themes`.

## 3. Open a pull request

One theme per pull request, with a screenshot. If the palette comes from an existing theme,
credit its author in the pull request; we add it to the README.

## Review

Owners merge themes that pass CI, are readable, and aren't a near copy of an existing one.
Merged themes ship with the next tuiaux release.
