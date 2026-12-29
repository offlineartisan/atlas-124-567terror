# atlas-124-567terror

**Decoder sputter** · Break up a signal with a tracking decoder circuit.

![Atlas 124 Decoder sputter CLAP editor with Centre, Lock, Starve and Blend controls](docs/screenshot.png)

[More in Saturation and distortion](https://github.com/offlineartisan/gedk-atlas#saturation-and-distortion) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [jdg511/567Terror](https://github.com/jdg511/567Terror) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Circuit sim of the Glitchwave 567 pedal (LM567 tone-decoder IC mistracking into square-wave sputters)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-124-567terror/releases) page:

- **Linux (`x86_64`)**: `atlas-124-567terror-linux-x86_64.clap.tar.gz` — extract `atlas-124-567terror.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-124-567terror-macos-arm64.clap.tar.gz` — extract `atlas-124-567terror.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=124 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_124_567terror.so` to `atlas-124-567terror.clap`.
On macOS, package `target/release/libatlas_124_567terror.dylib` into `atlas-124-567terror.clap/Contents/MacOS/atlas-124-567terror`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
