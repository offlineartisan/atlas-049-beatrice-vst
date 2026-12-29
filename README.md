# atlas-049-beatrice-vst

**Vocal double** · Double a vocal with moving pitch and formants.

![Atlas 049 Vocal double CLAP editor with Pitch, Vowel, Breath and Blend controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [prj-beatrice/beatrice-vst](https://github.com/prj-beatrice/beatrice-vst) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Beatrice real-time neural voice-conversion VST3

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-049-beatrice-vst/releases) page:

- **Linux (`x86_64`)**: `atlas-049-beatrice-vst-linux-x86_64.clap.tar.gz` — extract `atlas-049-beatrice-vst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-049-beatrice-vst-macos-arm64.clap.tar.gz` — extract `atlas-049-beatrice-vst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=49 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_049_beatrice_vst.so` to `atlas-049-beatrice-vst.clap`.
On macOS, package `target/release/libatlas_049_beatrice_vst.dylib` into `atlas-049-beatrice-vst.clap/Contents/MacOS/atlas-049-beatrice-vst`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
