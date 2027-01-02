# velo-ui

Window host, text and frame lanes for Velocodex, in pure Velo.
This is the backend layer a UI framework builds on: it opens the
window, shapes and rasterizes text, and presents a frame of quad,
glyph, image and triangle lanes in one instanced draw per lane.
Declare a frame with text, buttons and toggles, or drive the lanes
directly from a framework of your own.

![velo-ui showcase](assets/showcase.gif)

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
is installed and pinned alongside. Requires Velocodex 0.4.0 or
newer.

## Quick start

One import is all user code writes. The compilation target selects
the backend: D3D12 with native text on Windows, a Vulkan swapchain
with X11 or Wayland input and shaped text on Linux, the browser
page over WASI on wasm32.

```velo
import "pkg:velo-ui/ui"

var win = window_open(960, 600, "Velocity UI")
while window_frame(win):
    window_quad(win, 24.0, 24.0, 200.0, 120.0, 16.0, color_rgb(255, 255, 255))
    window_text(win, 48.0, 72.0, 18, "Hello, Velo", color_rgb(52, 61, 82))
    if win.clicked:
        println("click " + str(win.click_x) + "," + str(win.click_y))
    if not window_present(win):
        panic(win.error)
window_close(win)
```

Immediate-mode widgets declare a frame fresh every time; state
lives in your code:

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

`ui_button` returns true on the frame it is clicked. A host
presents the finished frame with `frame_instances(u.frame)`
through the bundled `velo-gpu` backend.

## Modules

| import | contents |
|---|---|
| `pkg:velo-ui/ui` | the one import: unified window API, widgets, rows, keyed state, frame lanes, software rasterizer, plus the text/GPU backend for the compilation target |
| `pkg:velo-ui/window` | the unified window API on its own |
| `pkg:velo-ui/text_host` | shaped, hinted text on Linux |
| `pkg:velo-ui/text_win` | native Windows text |
| `pkg:velo-ui/glyph_atlas` | glyph cache and text lane for GPU hosts |
| `pkg:velo-ui/window_linux` | X11 window host (single import: UI, text, Vulkan) |
| `pkg:velo-ui/window_wayland` | Wayland window host with pointer, keyboard and touch input (single import) |
| `pkg:velo-ui/window_win` | Windows window host, D3D12 swapchain and input (single import: UI, text, D3D12) |

## Window API

One window surface on every target; the backend is chosen by the
compilation target, never by an import in your code.

- `window_open(w, h, title)` opens the window; `win.ok` is false
  and `win.error` says why when no window, device or font is
  available. `win.adapter` names the GPU.
- `window_frame(win)` begins a frame and fills the input fields:
  `win.clicked`, `win.click_x`, `win.click_y`, `win.mouse_x`,
  `win.mouse_y`, `win.keys` (typed text), `win.backspace` and
  `win.closed`. It returns false when the window closes, by the
  close button, Alt+F4, the system menu or the taskbar.
- Declare the frame with `window_quad`, `window_text` (baseline
  at y, returns the advance), `window_text_centered`,
  `window_text_measure` and `window_image` (one RGBA image
  texture, drawn over quads and text).
- `window_present(win)` presents the frame in one instanced draw
  per lane, at native device pixels for the window DPI scale;
  `win.presented` counts frames and `win.error` explains a
  failure. `window_close(win)` releases the window.
- `window_background(win, color)` sets the clear color, and
  `window_read_pixel(win, x, y)` reads a presented pixel back
  where the backend supports it (Linux), for tests.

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
  host into a buffer the frame reuses: copy it if you need it past
  the next `frame_instances` or `frame_clear` call.
  `frame_summary` describes the frame in one line.
- **Colors**: a color is one packed `Int`, so declaring a frame
  never allocates. `color_rgb` and `color_rgba` build one,
  `color_r` / `color_g` / `color_b` / `color_a` read the channels
  back.
- **Headless**: `rasterize`, `raster_pixel` and `raster_count_not`
  render a frame to pixels, so UI logic is testable with no window
  and no GPU, on every target including wasm.

## Text

- **Linux** (`pkg:velo-ui/text_host`): shaping with ligatures,
  kerning and complex scripts, rendered sharp at fractional
  positions. `text_host_open(font_path)`, `text_measure(host, s,
  size)`, `text_draw_frame`, `atlas_add_frame`, `text_host_close`.
- **Windows** (`pkg:velo-ui/text_win`): native text with the system
  UI font, filling the same glyph atlas the D3D12 host presents.
  `win_text_open()`, `win_text_measure(host, size, s)`,
  `win_text_add`.
- **Glyph atlas** (`pkg:velo-ui/glyph_atlas`): each glyph is
  rasterized once and reused every frame after. `atlas_new(w, h)`,
  `atlas_version(atlas)`, `glyph_lane_instances(lane)`.

## Hosts

- **X11** (`pkg:velo-ui/window_linux`): `x11_open`, `x11_present`,
  `x11_poll`, `x11_close`. Without a display it fails cleanly.
- **Wayland** (`pkg:velo-ui/window_wayland`): `wl_open(w, h,
  title)`, `wl_poll`, `wl_close`; read events with
  `wl_event_count`, `wl_event_kind`, `wl_event_x`, `wl_event_y`,
  `wl_event_text`, then `wl_events_clear` each frame.
- **Windows** (`pkg:velo-ui/window_win`): a D3D12 swapchain that
  presents the frame lanes and reports clicks and keys back:
  `d3d12_swapchain_open(w, h, title)`, `d3d12_present_quads`,
  `d3d12_present_quads_glyphs`, `d3d12_poll_input`,
  `d3d12_swapchain_close`. Off Windows it fails cleanly.

## Scope

- This package is the backend: window, text and frame lanes.
  Layout, components and behaviour belong to a framework above
  it, such as CeramicUI (`velo-ceramic`).
- Pure Velo throughout: no JavaScript, no C shim, no extra
  toolchain.

## Testing

Tests are plain Velo programs in `tests/`, run from the package
directory:

```sh
velocodex run tests/test_ui.velo
velocodex run tests/test_text_host.velo
velocodex run tests/test_glyph_atlas.velo
velocodex run tests/test_wayland_input.velo
velocodex run tests/test_window.velo
velocodex run tests/test_glass_live.velo
velocodex run tests/test_input_host.velo
```

## License

Dual MIT OR Apache-2.0: see [LICENSE-MIT](LICENSE-MIT) and
[LICENSE-APACHE](LICENSE-APACHE).
