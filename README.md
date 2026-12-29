# atlas-109-spectralharp

**Struck bins** · Strum a hand-drawn bank of harmonics.

![Atlas 109 Struck bins CLAP editor with Sweep, Inharmonic, Sustain and Pluck controls](docs/screenshot.png)

[More in Keys and strings](https://github.com/offlineartisan/gedk-atlas#keys-and-strings) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [ddf/SpectralHarp](https://github.com/ddf/SpectralHarp) (Zlib) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Strum the frequency spectrum like a harp to conjure eerie harmonic/spectral textures

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-109-spectralharp/releases) page:

- **Linux (`x86_64`)**: `atlas-109-spectralharp-linux-x86_64.clap.tar.gz` — extract `atlas-109-spectralharp.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-109-spectralharp-macos-arm64.clap.tar.gz` — extract `atlas-109-spectralharp.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=109 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_109_spectralharp.so` to `atlas-109-spectralharp.clap`.
On macOS, package `target/release/libatlas_109_spectralharp.dylib` into `atlas-109-spectralharp.clap/Contents/MacOS/atlas-109-spectralharp`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
