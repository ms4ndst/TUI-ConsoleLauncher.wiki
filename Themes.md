Themes have been introduced in the version 6.3d (beta).

As of **v6.18 (ms4ndst fork)**, themes are available in two ways:

1) **Local palette (offline)**
- `theme -view` lists built-in themes **alphabetically** and **numbered** (1-based).
- `theme -apply <number>` applies the selected theme from that list and **reloads** the UI.
- `theme -viewe` is kept as an alias for `theme -view`.

2) **Online themes (legacy)**
- `theme -apply <string>` still supports the legacy online theme id/name behavior (requires internet).
  - It fetches from `https://tui.tarunshankerpandey.com/` (theme database).

## Commands

### View local themes
`theme -view`

### Apply a local theme
`theme -apply <number>`

Example:
`theme -apply 3`

### Apply a legacy online theme
`theme -apply <themeIdOrName>`

### Reset/revert
- `theme -standard` → reset to the standard theme
- `theme -old` → revert to the previously active theme/suggestions

### Create a theme (web)
`theme -create`

This opens the theme creator webpage:
- `https://tui.tarunshankerpandey.com/create.php`

### Tutorial
`theme -tutorial`

## Notes
- Local palette selection is **1-based** and follows the ordering shown by `theme -view`.
- Online themes are still supported, but local themes are the recommended default for fast/offline use.
