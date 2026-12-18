# gpui-media

Video frames drawn inside the GPUI scene, decoded on the GPU and imported
without CPU copies. The frames are ordinary scene content: they clip, round,
layer and scroll like images, and GPUI draws on top of them. Audio plays
through the platform and drives the clock the frames follow.

```rust
let video = gpui_media::VideoFrames::open("clip.mp4")?;
// In a canvas's paint callback:
video.paint(bounds, Corners::default(), window);
```

`VideoFrames` also opens URLs (`open_url`), Rust readers (`open_reader`) and
HLS playlists whose bytes Rust fetches (`open_hls`), seeks, loops, changes
speed and volume, and picks audio and subtitle tracks. `Detached` opens a
reader or HLS stream off the main thread. `src/lib.rs` documents each path.

The code was `gpui_mobile::media` in [gpui-mobile](https://github.com/zhu0210/gpui-mobile)
until gpui-pre 0.3.12; only the path changed (`gpui_mobile::media::X` is now
`gpui_media::X`).

## Platforms

| System | Backend | Decoding and drawing |
|---|---|---|
| Android (API 26+) | platform, `ffmpeg` | `AMediaCodec` (or FFmpeg's MediaCodec decoders) into an `AImageReader`, each `AHardwareBuffer` imported into Vulkan; AAudio |
| iOS | platform, `ffmpeg` | `AVPlayer` (or FFmpeg through VideoToolbox), IOSurface pixel buffers wrapped as Metal textures; AudioQueue |
| Linux | `ffmpeg` only | VA-API on the window's GPU, surfaces imported into Vulkan as DMA-BUF planes; cpal |
| macOS | `ffmpeg` only | VideoToolbox pixel buffers drawn as GPUI surfaces (`Window::paint_surface`); cpal |
| Windows | `ffmpeg` only | Direct3D 11 decoding on GPUI's own device, converted to BGRA by the video processor; cpal |

Streams no hardware decoder takes decode in software, their planes converted
on the GPU (or by swscale on macOS and Windows).

On Android and iOS the crate uses [gpui-mobile](https://github.com/zhu0210/gpui-mobile)
(`gpui-mobile`, by `rev`) for the JNI env, the app's visibility and the
window's GPU context. Desktop builds don't depend on it.

## Features

- `ffmpeg` (off by default): FFmpeg as a source (`Backend::Ffmpeg`,
  `Backend::FfmpegSoftware`), and the readers, HLS and track choices that need
  it. The only backend on the desktops: without it `VideoFrames::open` fails
  there. Links FFmpeg's shared libraries (`ffmpeg-next` 9, LGPL, no avdevice or
  avfilter): the system's on Linux and macOS (`pkg-config`), `FFMPEG_DIR` on
  Windows and phones.

## Using it

The atlas of GPUI's renderer has to hand out the current frame's texture for
the placeholder image each frame is drawn through. That needs two patched GPUI
crates, which an application takes through `[patch.crates-io]`: gpui-mobile's
`gpui_renderer_wgpu` (Android, iOS, Linux; the same copy serves gpui-mobile's
`offscreen`) and this repository's `gpui_renderer_d3d11` (Windows). macOS needs
neither.

```toml
[dependencies]
gpui_media = { package = "gpui-media", git = "https://github.com/zhu0210/gpui-media", rev = "<rev>", features = ["ffmpeg"] }

[patch.crates-io]
# Use the gpui-mobile rev gpui-media's Cargo.toml names.
gpui_renderer_wgpu = { git = "https://github.com/zhu0210/gpui-mobile", rev = "<gpui-mobile rev>" }
gpui_renderer_d3d11 = { git = "https://github.com/zhu0210/gpui-media", rev = "<rev>" }
```

An application on phones depends on gpui-mobile itself too; it must be the same
rev as gpui-media's, or the two copies of the platform crate don't share their
state.

## FFmpeg for phones

- Android: `scripts/build-ffmpeg-android.sh` builds LGPL shared libraries for
  arm64-v8a into `target/ffmpeg-android/arm64-v8a`. Set `FFMPEG_DIR` to it,
  `BINDGEN_EXTRA_CLANG_ARGS_aarch64_linux_android="--sysroot=$ANDROID_NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/sysroot"`,
  and put `lib/*.so` in the APK's `jniLibs/arm64-v8a`.
- iOS (macOS with Xcode): `scripts/build-ffmpeg-ios.sh device` (or `simulator`)
  builds dynamic frameworks into `target/ffmpeg-ios/<device|simulator>`. Set
  `FFMPEG_DIR` to it and
  `BINDGEN_EXTRA_CLANG_ARGS_aarch64_apple_ios="-isysroot $(xcrun --sdk iphoneos --show-sdk-path)"`,
  link `-L$FFMPEG_DIR/lib -lavutil -lswresample -lswscale -lavcodec -lavformat`
  and embed `Frameworks/*.framework` in the app.

Ship the libraries unmodified with FFmpeg's licence, the build script and the
source (LGPL 2.1+).

## Building and testing

```sh
cargo test --lib --features ffmpeg                  # Linux: system FFmpeg
cargo run --example desktop_video --features ffmpeg -- [clip|hls] [software|reader]
cargo ndk -t arm64-v8a --platform 26 check --lib    # Android, platform backend
```

`assets/video` holds the test clips. `.github/workflows/desktop-video.yml`
runs the tests and plays the clips on macOS and Windows, uploading screenshots
and logs.

## Moving to a new GPUI

gpui-media follows gpui-mobile, on one GPUI version:

1. Move gpui-mobile first (its `vendor/README.md`) and push it.
2. Here, bump every `=0.3.x` pin in `Cargo.toml`, and the gpui-mobile `rev`
   (both the dependency and the `gpui_renderer_wgpu` patch).
3. Re-vendor `gpui_renderer_d3d11`:

   ```sh
   vendor/update.sh <version>
   ```

   It fetches the published crate into the cargo registry if it isn't there.

   A hunk that no longer applies stops it: fix it by hand in
   `vendor/gpui_renderer_d3d11`, then `vendor/update.sh <version> --repatch`.
4. Run the checks above and the desktop video workflow.

## Licence

GPL-3.0-or-later, AGPL-3.0-or-later or Apache-2.0, at your option, as
gpui-mobile.
