# Changelog

All notable changes to the **Keel Bar Plugin (`io.github.fieldnote-ops.keel`)** are documented in this file.

## [0.1.1] - 2026-11-28

### Changed
- Updated `preview.png` to a `1600×1000` (1.60 marketplace ratio) native English dual-pane showcase featuring `1 · Pulse` (Linux PSI & 22-thread field) and `3 · Trace` (zero-root kernel flame graph & `perf`/`eBPF` profiling).
- Sharpened `manifest.json` description, aliases, and `README.md` positioning around Keel's rare native diagnostics capabilities (PSI, flame graph profiler, port/cgroup tracer, USB4/NVMe audit, Btrfs reclaim, and headless JSON CLI).
- Simplified installation to 2 lines using the prebuilt Arch Linux `x86_64` `.pkg.tar.zst` package published on `fieldnote-ops/keel` GitHub Releases.

## [0.1.0] - 2026-11-28

### Added
- Initial Omarchy 4.5 (Quattro) bar widget (`io.github.fieldnote-ops.keel`) for [Keel (龙骨)](https://github.com/fieldnote-ops/keel).
- Live zero-fork sync via owner-private `$XDG_RUNTIME_DIR/keel/bar.json` while the workbench is open, plus adaptive 30s fallback read-only probe (`keel status --bar-json`) when closed.
- Compact headroom popup card with RAM & root storage usage micro-bars, power/thermal summary, and 3-up quick jump buttons (`Entities`, `Trace`, `Reclaim`).
- Bilingual English (`en`) and Simplified Chinese (`zh-CN`) localization and honest missing-binary guidance when `keel` is not yet installed.
