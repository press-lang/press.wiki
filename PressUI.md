# pressUI

pressUI is a declarative desktop UI plugin. It is an external plugin executable, not a built-in shim: calls such as `background(1, 2, 3, 0.5)@pressUI` lower through the generic foreign-call path, not a statically linked `press_shim_pressui` getter.

## Installing and pinning

- Install the plugin from the `manage` view of the no-argument `rho` chooser menu (the plugin manager asks before installing and runs a hello handshake).
- You can pin it in `press-plugins.json`:
  ```json
  { "plugins": { "pressui": { "version": "<version>", "sha256": "<digest>" } } }
  ```
- `rho build` compiles explicit `@tag` calls for tags of installed plugins, pinned or not. A pin fixes the version and checks the digest.

## Declarative view

A view is a zero-argument Press function. It returns a block of UI calls:

```
def (view())(
  (
    background(9, 14, 28, 0.96)@pressUI,
    panel("main", 32, 28, 780, 520, 34, 58, 96, 0.58)@pressUI,
    heading("pressUI", 68, 58, 420, 48, 210, 230, 255, 0.95)@pressUI,
    label("Declarative crystal glass", 70, 108, 420, 32, 150, 185, 220, 0.72)@pressUI,
    button("ok", "Continue", 70, 180, 190, 52, 42, 126, 190, 0.72)@pressUI
  )
)

window("pressUI", 860, 600)@pressUI
run("view")@pressUI
```

The runtime preserves control state between frames. Coordinates are `(x, y, width, height)` in egui points. Colors are `(red, green, blue, alpha)` with RGB `0..=255` and alpha `0..=1`.

## Functions

| Function | Purpose |
|----------|---------|
| `window(title, width, height)` | Configure the native window |
| `background(r, g, b, a)` | Set the transparent backdrop |
| `theme(r, g, b, a)` | Set the default element color |
| `panel(id, x, y, w, h, r, g, b, a)` | Crystal glass panel |
| `heading(text, x, y, w, h, r, g, b, a)` | Large title |
| `label(text, x, y, w, h, r, g, b, a)` | Body text |
| `number(value, x, y, w, h, r, g, b, a)` | Formatted numeric text |
| `button(id, text, x, y, w, h, r, g, b, a)` | Button; returns click state |
| `text_input(id, initial, x, y, w, h, r, g, b, a)` | Editable text field |
| `slider(id, initial, min, max, x, y, w, h, r, g, b, a)` | Numeric slider |
| `checkbox(id, text, initial, x, y, w, h, r, g, b, a)` | Checkbox |
| `progress(value, x, y, w, h, r, g, b, a)` | Progress indicator, `0..=1` |
| `separator(x, y, w, h, r, g, b, a)` | Separator rule |
| `store(key, value)` / `load(key, default)` | Persist numeric state |
| `run("view")` | Start the UI event loop |
| `quit()` | Close the application |

Colors are optional on elements that inherit the current theme color.

## Compile-time checks

`source_uses_press_ui` uses the real parser to detect any `@pressUI` (case-insensitive) call anywhere in definitions, blocks, branches or calls.

When a program uses pressUI, `validate_press_ui_runs` checks every `run(...)` call:

- `run()` accepts zero arguments or one view name.
- A named view must be defined in the same program.
- The named view must take zero arguments.
- The view must contain at least one UI call (a numeric-only function uses a different ABI and is rejected).

These are compile-time errors with messages naming the problem.

## Rendering

Interactive surfaces have four outward-sloping crystal facets. The plugin uses `egui` for input and layout and `egui-wgpu` for the crystal surface shader. The WGSL shader refracts a directional light field through each facet with slight per-channel dispersion, so opposite edges bend light in opposing directions.
