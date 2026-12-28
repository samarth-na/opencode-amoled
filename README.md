# OpenCode AMOLED

A theme for **OpenCode Desktop** that combines:

- **Colors from the default OpenCode theme (`oc-2`)** — text, icons, borders, syntax highlighting, accents, diff and state colors
- **Backgrounds from the built-in AMOLED theme** — pure black base (`#000000`) with a graded surface hierarchy (`#0e0e0e` → `#191919` → `#282828` → `#414141`) and subtle non-black hover highlights (`#111111` / `#191919`)

Resting surfaces are black while elevated panels, popovers, inputs, and hover states stay distinguishable. Light mode matches the default OpenCode light theme.

## Install

```sh
opencode plugin add opencode-amoled
```

Then open **Settings → Appearance → Theme** and choose **OpenCode AMOLED**.

You can also add it to `opencode.json(c)`:

```jsonc
{
  "plugins": ["opencode-amoled"]
}
```

### Manual install

Copy `themes/opencode-amoled.json` into `~/.config/opencode/themes/` and pick **OpenCode AMOLED** in the theme picker.

## Requirements

OpenCode Desktop with the GUI plugin API (contract `1.23`, OpenCode 2.6.7+).

## License

MIT
