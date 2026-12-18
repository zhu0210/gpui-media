# Vendored GPUI crate

`gpui_renderer_d3d11`, as published, with a small patch. Applications that build
for Windows take it through `[patch.crates-io]` (see the root `Cargo.toml` and
the README).

| Crate | Why | Patch |
|---|---|---|
| `gpui_renderer_d3d11` | External textures drawn in place of an image's tile in the Direct3D 11 atlas (`set_external_texture`), and the renderer's device handed out (`directx_device`), so video frames decode and draw on GPUI's own device | `gpui_renderer_d3d11.patch` |

The same hook for wgpu (Android, iOS, Linux) is in gpui-mobile's vendored
`gpui_renderer_wgpu`. macOS needs neither: frames are drawn with
`Window::paint_surface`.

`vendor/update.sh <version>` copies the crate from the cargo registry, applies
the patch and writes it again against the new version; the README has the
steps of a version move.
