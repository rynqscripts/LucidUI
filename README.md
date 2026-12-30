# LucidUI — Naero Custom UI Framework

## Main loader
`main.luau` is the primary entry point. It contains the user's uploaded Naero all-in-one source and preserves both selectable layouts.

## Layout choices
- **Original full window** — the non-floating component GUI (`Classic` layout), including the full component showcase and cards/controls already present in the user's source.
- **Floating elements** — the newer card/slot-based layout adapted from the uploaded WindUI v2 `Example2.client.luau` preview (`Floating` layout).

The layout picker appears on first run. If the executor supports `writefile`/`readfile`, the selected layout is saved in the source's existing config file and reused on later runs. The Settings tab includes a layout reset action.

## Framework name
The public framework global is exposed as `_G.LucidUI`. Naero remains the visible product branding and compatibility alias.

## Project contents
- `main.luau` — primary all-in-one loader/source.
- `components/` — complete uploaded WindUI v2 `src/` component tree.
- `dist/` — bundled upstream distribution reference.
- `examples/` — original and floating example previews from the uploaded archive.
- `client/`, `server/`, `public/` — supporting upstream project assets.

## Notes
This package preserves the source's existing APIs and two layout implementations. The included upstream component tree is provided for modular development/reference; it is not dynamically required by the all-in-one `main.luau`. Runtime compatibility depends on the Roblox executor/environment and was not tested here.
