# ui

Immediate-mode UI for Velocodex, in pure Velo. Declare a frame with
text, buttons and toggles; a native host presents it in one call.

![velo-ui showcase](assets/showcase.gif)

*The D3D12 showcase: counter, form, list, toggles and chart in one
frame. [Poster](assets/showcase.png) · [MP4](assets/showcase.mp4)*

## Requirements

Velocodex **0.3.0 Alpha or newer**.

## Installation

```sh
velocodex add velo-ui
```

or in your project's `velo.toml`:

```toml
[dependencies]
velo-ui = "github:velocodex-dev/velo-ui"
```

`velo-gpu` comes with it: it is a dependency of this package, so it
is installed and pinned alongside with no separate
`velocodex add velo-gpu`. The GPU contract is in scope from
`pkg:velo-ui/ui`, and each window/text host imports its platform
backend (Vulkan on Linux, D3D12 on Windows) for you.

## Quick start

```velo
import "pkg:velo-ui/ui"

var u = ui_new(320.0)
var count = 0

ui_begin(u)
ui_text(u, "Count: " + str(count), 20.0)
if ui_button(u, ui_key(0, "inc"), "+1"):
    count = count + 1

println(frame_summary(u.frame))
```

`ui_button` returns true on the frame it is clicked, so state lives
in your code and every frame is declared fresh. A host presents the
finished frame with `frame_instances(u.frame)` through the bundled
`velo-gpu` backend: Vulkan on Linux, D3D12 on Windows. The GPU
contract core is imported by `pkg:velo-ui/ui` itself, so its types
and the sim backend are already in scope.

## Modules

| import | contents |
|---|---|
| `pkg:velo-ui/ui` | widgets, rows, keyed state, frame lanes, software rasterizer |
| `pkg:velo-ui/text_host` | shaped, hinted text on Linux |
| `pkg:velo-ui/text_win` | native Windows text |
| `pkg:velo-ui/glyph_atlas` | glyph cache and text lane for GPU hosts |
| `pkg:velo-ui/window_linux` | X11 window host |
| `pkg:velo-ui/window_wayland` | Wayland window host with pointer, keyboard and touch input |
| `pkg:velo-ui/window_win` | Windows window host (D3D12 swapchain, input) |

## pkg:velo-ui/ui

- **Widgets**: `ui_text`, `ui_button`, `ui_toggle`, `ui_rect`,
  `ui_space`, and rows with `ui_row_begin` / `ui_row_end`.
- **Frames**: `ui_new(width)` creates the UI, `ui_begin(u)` starts a
  frame, `ui_begin_frame(u, width)` starts one after a resize.
- **State**: `ui_key(parent, name)` gives a widget a stable identity
  across frames; `ui_state_get` / `ui_state_set` keep per-widget
  values, `ui_inject_click` feeds a host click in, and
  `ui_request_quit` asks the host to close.
- **Present**: `frame_instances(frame)` packs the frame for a GPU
  host, `frame_summary` describes it in one line.
- **Colors**: `color_rgb`, `color_rgba`, `color_pack`.
- **Headless**: `rasterize`, `raster_pixel` and `raster_count_not`
  render a frame to pixels, so UI logic is testable with no window
  and no GPU, on every target including wasm.

## pkg:velo-ui/text_host

Real text on Linux: shaping with ligatures, kerning and complex
scripts, rendered sharp at fractional positions.

- `text_host_open(font_path)` opens a font; `host.ok` is false when
  it cannot, so missing fonts fail cleanly.
- `text_measure(host, s, size)` is the width layout should use.
- `text_draw_frame` draws a frame's text over its rasterized quads.
- `atlas_add_frame` fills a glyph atlas and text lane for GPU hosts.
- `text_host_close(host)` releases the font.

## pkg:velo-ui/text_win

Native Windows text with the system UI font, filling the same glyph
atlas the D3D12 host presents.

- `win_text_open()` opens the text host.
- `win_text_measure(host, s, size)` measures a string.
- `win_text_add` adds a string to a glyph atlas and text lane.

## pkg:velo-ui/glyph_atlas

The text cache GPU hosts draw from: each glyph is rasterized once
and reused every frame after.

- `atlas_new(w, h)` creates the atlas, `atlas_version(atlas)` tells
  the host when to re-upload it.
- `glyph_lane_instances(lane)` packs the text lane for present.

## pkg:velo-ui/window_linux

An X11 window that presents frames through `velo-gpu` Vulkan and
reports clicks back for `ui_inject_click`.

- `x11_open`, `x11_present`, `x11_poll`, `x11_close`.
- Without a display it fails cleanly instead of crashing.

## pkg:velo-ui/window_win

The Windows window: a D3D12 swapchain that presents the frame lanes
and reports clicks and keys back. Importing it brings the D3D12
backend into scope; off Windows it fails cleanly.

- `d3d12_swapchain_open(w, h, title)`, `d3d12_present_quads`,
  `d3d12_present_quads_glyphs`, `d3d12_poll_input`,
  `d3d12_swapchain_close`.

## pkg:velo-ui/window_wayland

A Wayland window for the `velo-gpu` swapchain, with pointer,
keyboard and touch input.

- `wl_open(w, h, title)`, `wl_poll`, `wl_close`.
- Read events with `wl_event_count`, `wl_event_kind`, `wl_event_x`,
  `wl_event_y`, `wl_event_text`, then `wl_events_clear` each frame.
- Key events carry translated text, ready to type into a field.

## Scope

- The engine declares frames; presentation belongs to a native host
  (Vulkan on Linux, D3D12 on Windows, via the bundled `velo-gpu`
  dependency).
- Pure Velo throughout: no JavaScript, no C shim, no extra toolchain.
- More controls (field, slider, dialog) are planned; the frame
  format hosts present does not change when they land.

## Testing

Tests are plain Velo programs in `tests/`, run from the package
directory:

```sh
velocodex run tests/test_ui.velo
velocodex run tests/test_text_host.velo
velocodex run tests/test_glyph_atlas.velo
velocodex run tests/test_wayland_input.velo
```

## License

Dual MIT OR Apache-2.0: see [LICENSE-MIT](LICENSE-MIT) and
[LICENSE-APACHE](LICENSE-APACHE).
