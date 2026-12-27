# Local modifications

This is a vendored copy of [`wry`](https://github.com/tauri-apps/wry) v0.53.5 by
the Tauri Programme, used under its MIT OR Apache-2.0 license (see
`LICENSE-MIT` / `LICENSE-APACHE`). It is embedded in Stalagmight via
`[patch.crates-io]` in `src-tauri/Cargo.toml` so we can carry two small fixes
the upstream release lacks.

## Why

On Linux (webkitgtk), the WebKit web process (`WebKitWebProcess`) grows its RSS
well past its live memory and, absent memory pressure, never returns freed pages
to the OS. With a large project open we measured 3.8-5.4 GB RSS against roughly
450-700 MB live. WebKit already knows how to reclaim this: its
`MemoryPressureHandler` releases caches and runs `malloc_trim`-style compaction
when it thinks memory is tight. It just never fires on a normal desktop because
nothing signals pressure. `WebKitMemoryPressureSettings` lets us give the web
process an explicit soft budget so the handler fires on our terms (GC-style
pauses of tens of ms), with no kernel cgroup throttling.

## Measured effect (webkitgtk-6.0 2.52.4, 75k-shot project, software GL)

Driving the real app (open 92.stalx, then a repeated-reload churn loop) and
sampling the web process RSS, with the settings applied vs disabled:

- The settings ARE reached by the web process: a low `kill_threshold` reliably
  terminated `WebKitWebProcess` once it crossed the budget, proving the
  construct-only property took effect.
- Under reload churn the handler keeps RSS bounded and stall-free: peak fell from
  ~3.8 GB (off) to ~2.9 GB (on), and the working floor from ~2.7 GB to ~2.2 GB,
  reached in one cycle instead of ratcheting. Post-load reclaim is ~9x faster
  (~10 s vs ~90 s of natural bmalloc scavenging).
- It does NOT drive RSS down to the ~700 MB "live" figure. That level was only
  reached under a cgroup `memory.high` limit, i.e. kernel paging of the live
  working set, which is exactly the 60s-stall behavior we must avoid. The
  residual (JS survey geometry + software-GL buffers + `MADV_FREE` pages that the
  kernel only reclaims under real pressure) is not returnable from user space
  without that pressure. So this is a meaningful, safe reduction and a cap on
  churn-driven growth, not a full RSS-tracks-live-memory fix.

## Change from upstream v0.53.5

Two files are modified, both clearly marked with `STALAGMIGHT LOCAL MODIFICATION`
comments:

### 1. Linux WebKit memory-pressure settings (`src/webkitgtk/web_context.rs`)

- A free function `stalagmight_memory_pressure_settings()` that builds a
  `webkit2gtk::MemoryPressureSettings` from `STALAGMIGHT_WEBKIT_MEM_*`
  environment variables, returning `None` (upstream behavior) when
  `STALAGMIGHT_WEBKIT_MEM_LIMIT_MB` is unset, empty, or `0`.
- A single call site inside `WebContextImpl::new` that, when the function
  returns settings, applies them to the `WebContext` builder via
  `.memory_pressure_settings(&settings)` before `.build()`.

`memory-pressure-settings` is a **construct-only** GObject property on
`WebKitWebContext`, read when the web process is spawned, so it can only be set
at builder time. wry creates the `WebContext` internally (Tauri calls
`WebContext::new`), so there is no public hook to set it from the application;
patching this constructor is the least-invasive option. Stalagmight sets the
environment variables (Linux only, default on) in `src-tauri/src/lib.rs`
`run()` before the Tauri builder starts.

### 2. Windows WebView2 pinch-zoom override (`src/webview2/mod.rs`)

On Windows, upstream wry passes `attributes.zoom_hotkeys_enabled` (which Tauri
defaults to `false`) to both `SetIsZoomControlEnabled` and
`SetIsPinchZoomEnabled`. Neither macOS (`wkwebview`) nor Linux (`webkitgtk`)
disables pinch zoom when `zoom_hotkeys_enabled` is `false`. On Windows
Precision Touchpads, Chromium/WebView2 routes pinch gestures through
DirectManipulation and synthesizes `wheel` events with `ctrlKey: true`; setting
`IsPinchZoomEnabled(false)` suppresses pinch at the WebView2 layer before
MapLibre sees those events. Enabling `zoom_hotkeys_enabled` in Tauri is not
viable because it also enables `SetIsZoomControlEnabled(true)` on Windows and
injects Tauri's `zoom-hotkey.js` on macOS/Linux (fighting Stalagmight's own
`useUiScale` handler).

`ICoreWebView2Settings5::SetIsPinchZoomEnabled` applies to the next navigation,
so it must be set inside `set_webview_settings()` before `webview.Navigate()`.

- A free function `stalagmight_pinch_zoom_override()` reads
  `STALAGMIGHT_WEBVIEW2_PINCH_ZOOM` (`"1"` / `"true"` -> `Some(true)`,
  `"0"` / `"false"` -> `Some(false)`, unset or other -> `None`).
- A single call site inside `set_webview_settings()` uses
  `stalagmight_pinch_zoom_override().unwrap_or(attributes.zoom_hotkeys_enabled)`
  for `settings5.SetIsPinchZoomEnabled(...)`, leaving `SetIsZoomControlEnabled`
  untouched.

Stalagmight sets `STALAGMIGHT_WEBVIEW2_PINCH_ZOOM=1` (Windows only) at the top
of `src-tauri/src/lib.rs` `run()` before the Tauri builder starts, and guards
against unintended page-scale zoom outside map canvases in the frontend.

Environment variables (see the doc comments on both functions):

| Variable | Type | Default | Meaning |
|----------|------|---------|---------|
| `STALAGMIGHT_WEBKIT_MEM_LIMIT_MB` | u32 | (off) | Memory limit in MB. Unset/0 disables the feature. |
| `STALAGMIGHT_WEBKIT_MEM_CONSERVATIVE` | f64 | 0.33 | Fraction of the limit for the first, gentle release. |
| `STALAGMIGHT_WEBKIT_MEM_STRICT` | f64 | 0.5 | Fraction for the aggressive, synchronous release. |
| `STALAGMIGHT_WEBKIT_MEM_KILL` | f64 | 0.0 | Fraction at which the web process is killed. 0 = never. |
| `STALAGMIGHT_WEBKIT_MEM_POLL` | f64 (s) | 3.0 | Poll interval for the pressure handler. |
| `STALAGMIGHT_WEBVIEW2_PINCH_ZOOM` | bool (`1`/`0`/`true`/`false`) | (unset) | Overrides WebView2 `IsPinchZoomEnabled` independently of `zoom_hotkeys_enabled`. |

With the variables unset, both functions return `None` and this copy behaves
byte-for-byte like upstream wry 0.53.5 (verify with a diff against the crates.io
source for that version).
