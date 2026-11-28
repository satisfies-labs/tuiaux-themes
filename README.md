# tuiaux-themes

Color themes for [tuiaux](https://github.com/satisfies-labs/tuiaux), the TUI for GitHub Actions and
GitLab CI. Every theme here ships inside tuiaux: no download, nothing to install.

## Use a theme

In tuiaux, press `Ctrl-K` and choose **Change theme…**: themes preview as you move, `⏎` keeps one.
Or set it in `~/.config/tuiaux/config.toml`:

```toml
[theme]
name = "tokyo-night"
```

Your own themes go in `~/.config/tuiaux/themes/<id>.toml`, in the same format as the files here. A file
named like a theme of this repo replaces it.

## Themes

| Id | Name | Variant | Author | Original palette |
| --- | --- | --- | --- | --- |
| `terminal` | Terminal | auto | satisfies-labs | your terminal's colors |
| `tuiaux-dark` | tuiaux Dark | dark | satisfies-labs | — |
| `tuiaux-light` | tuiaux Light | light | satisfies-labs | — |
| `catppuccin-latte` | Catppuccin Latte | light | satisfies-labs | [Catppuccin](https://github.com/catppuccin/catppuccin) |
| `catppuccin-mocha` | Catppuccin Mocha | dark | satisfies-labs | [Catppuccin](https://github.com/catppuccin/catppuccin) |
| `dracula` | Dracula | dark | satisfies-labs | [Dracula](https://github.com/dracula/dracula-theme) |
| `gruvbox-dark` | Gruvbox Dark | dark | satisfies-labs | [gruvbox](https://github.com/morhetz/gruvbox) by morhetz |
| `kanagawa` | Kanagawa | dark | satisfies-labs | [kanagawa.nvim](https://github.com/rebelot/kanagawa.nvim) by rebelot |
| `night-shift` | Night Shift | dark | estxbxn | — |
| `nord` | Nord | dark | satisfies-labs | [Nord](https://github.com/nordtheme/nord) by Arctic Ice Studio |
| `rose-pine` | Rosé Pine | dark | satisfies-labs | [Rosé Pine](https://github.com/rose-pine/rose-pine-theme) |
| `tokyo-night` | Tokyo Night | dark | satisfies-labs | [tokyonight.nvim](https://github.com/folke/tokyonight.nvim) by folke |

## Add yours

See [CONTRIBUTING.md](CONTRIBUTING.md). One file, one pull request, reviewed by the owners.

## License

[MIT](LICENSE). Original palettes belong to their authors.
