# Mercury Extended

<img src="browser/branding/mercury/default256.png" width="96" alt="Mercury Extended logo">

*Native support for AMD (Zen 4 / Radeon).*

A Windows x64 fork of [Mercury](https://github.com/gz83/Mercury) (originally by [Alex313031](https://github.com/Alex313031/Mercury)), rebased onto **Firefox 153.8.0esr** (`7a005ddca7c1e2b14706aca399520a822055164a`) and compiled natively for **AMD Zen 4** with Full LTO and PGO.

> **CPU requirement:** The `--win-zen4` release binaries are compiled with `-march=znver4` and Rust `-C target-cpu=znver4` (AVX-512, FMA, BMI2, VAES, SHA). They require an **AMD Zen 4 or newer CPU** (Ryzen 7000/8000/9000 series) and will crash with an illegal instruction error on older x64 processors. For older CPUs, build with `--win-avx2`.

## Changes over upstream Mercury

- **Base version:** Upgraded from Firefox `153.0.3` to `153.8.0esr` (`release.json`, `release_config.py`).
- **Zen 4 build profile (`mozconfigs/mozconfig-win-zen4`):**
  - C/C++: `/O2 /clang:-O3 -march=znver4 -mtune=znver4 /clang:-ffp-contract=off`
  - Rust: `-C target-cpu=znver4 -C llvm-args=-fp-contract=off`
  - Linking & profiling: `--enable-lto=full` + `MOZ_PGO=1`
  - Local build cache: `sccache` configured via `--with-ccache`
- **Build fixes:**
  - `patches/firefox/mercury-snappy-clang-cl-bmi2.patch` — fixes `snappy` BMI2 macro detection under `clang-cl`.
  - `build.py` — clobbers stale `obj-*` directories before PGO starts so `AUTOCLOBBER` does not wipe `instrumented/merged.profdata` between PGO passes.
- **Preferences (`patches/firefox/mercury-extended-preferences.patch`):**
  - Keeps WebGPU, WebRender hardware compositor, AV1/HEVC hardware decode, and WMF zero-copy NV12 enabled.
  - Enables `toolkit.legacyUserProfileCustomizations.stylesheets` (`userChrome.css` / `userContent.css`).
  - Disables Firefox 153 AI/ML features (`browser.ml.*`, AI chat sidebar, AI link preview, smart tab groups) while leaving offline Firefox Translations intact.
  - Re-enables DNS prefetch, link prefetch, and speculative parallel connections (`6`) for lower link-click latency.
  - Enables Cookie Banner auto-reject (mode `2`), URL query stripping, DNS-over-HTTPS (mode `2`, native fallback), and disables URL bar search suggestions.
- **Branding:** Displays as **Mercury Extended** in UI and the Windows installer while keeping `mercury.exe` and existing Mercury profile paths compatible for in-place upgrades.

## Speedometer 3.0 (measured)

Tested on **AMD Ryzen 7 8845H + Radeon 780M (32 GB RAM, Windows 11)** using the in-tree Speedometer 3.0 suite (10 iterations, real GPU/WebRender, clean profiles):

| Metric | Mercury 153.8.0esr (`--win-avx2`, ThinLTO + PGO) | Mercury Extended (`--win-zen4`, Full LTO + PGO) | Delta |
| --- | ---: | ---: | ---: |
| Score (higher is better) | `17.16 ± 1.25` | `17.53 ± 0.95` | `+2.16%` |
| Geomean (lower is better) | `58.93 ms` | `57.37 ms` | `-2.65%` |
| Cold iteration 1 | `12.98` | `14.76` | `+13.7%` |
| Suites won | `4 / 20` | `16 / 20` | — |

## Building on Windows

Requires MozillaBuild and a pinned Firefox checkout prepared via `bootstrap.py`. See [docs/BUILDING.md](docs/BUILDING.md) for prerequisites.

```powershell
py -3 bootstrap.py --win
py -3 setup.py --win-zen4 --check
py -3 setup.py --win-zen4
py -3 build.py
py -3 package.py
```

## Documentation & Credits

- Patch list and build docs: [docs/PATCHES.md](docs/PATCHES.md), [docs/BUILDING.md](docs/BUILDING.md), [docs/PREFERENCES.md](docs/PREFERENCES.md), [docs/README.md](docs/README.md).
- Upstream projects: [Mercury](https://github.com/Alex313031/Mercury) ([gz83 fork](https://github.com/gz83/Mercury)), [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/), LibreWolf, Waterfox, and Betterfox.
- License: [LICENSE.md](LICENSE.md) (MPL-2.0 / upstream terms).
