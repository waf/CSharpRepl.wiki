# Themes and Colors

C# REPL highlights syntax using a theme. The default matches Visual Studio dark mode.

## Built-in themes

Pass one with `--theme`:

- `themes/VisualStudio_Dark.json` (default)
- `themes/VisualStudio_Light.json`
- `themes/VisualStudio_BlueExtraContrast.json`
- `themes/dracula.json`

```console
csharprepl --theme themes/VisualStudio_Light.json
```

## Terminal palette

To use your terminal's own colors instead of a theme file:

```console
csharprepl --useTerminalPaletteTheme
```

## Custom themes

Create your own `theme.json` and point `--theme` at it. The [bundled Dracula theme](https://github.com/waf/CSharpRepl/blob/main/CSharpRepl/themes/dracula.json) is a good starting template.

## Disabling color

C# REPL respects the [`NO_COLOR`](https://no-color.org/) standard. Set the `NO_COLOR` environment variable to turn off colors entirely.
