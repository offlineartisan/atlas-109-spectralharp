# atlas-109-spectralharp

**Struck bins** · Strum a hand-drawn bank of harmonics.

![Atlas 109 Struck bins Playroom CLAP editor with Sweep, Inharmonic, Sustain and Pluck controls](docs/screenshot.png)

[More in Keys and strings](https://github.com/offlineartisan/gedk-atlas#keys-and-strings) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [ddf/SpectralHarp](https://github.com/ddf/SpectralHarp) (Zlib) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Playroom UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Strum the frequency spectrum like a harp to conjure eerie harmonic/spectral textures

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-109-spectralharp/releases) page:

- **Linux (`x86_64`)**: `atlas-109-spectralharp-linux-x86_64.clap.tar.gz` — extract `atlas-109-spectralharp.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-109-spectralharp-macos-arm64.clap.tar.gz` — extract `atlas-109-spectralharp.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Playroom** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
