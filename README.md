# Keel · Native Linux Diagnostics Workbench & Omarchy Bar Widget (`io.github.fieldnote-ops.keel`)

Zero-daemon **Omarchy 4.5 (Quattro)** bar posture mark and quick-jump popup for [**Keel · 龙骨**](https://github.com/fieldnote-ops/keel) — a native **C++20 + Qt6 Quick** Linux diagnostics workbench covering **PSI pressure stalls**, **interactive flame-graph profiling (`perf` / `bpftrace`)**, **port/cgroup/window tracing**, **USB4 & NVMe PCIe link audits**, **Btrfs-safe storage reclaim**, and a **millisecond headless JSON CLI for AI agents**.

<p align="center">
  <img src="preview.png" alt="Keel 1 · Pulse (PSI & 22-Thread Field) and 3 · Trace (Zero-Root Flame Graph Profiler)" width="100%" />
</p>

## Why Keel (Instead of 6 Separate Polling Widgets)?

Most bar monitors only poll `/proc` percentages and run separate background timers. **Keel** collapses six deep diagnostic workflows into a single **zero-daemon** native C++20/Qt6 binary (`0 MB` RSS when closed) fronted by one quiet bar glyph:

- **1 · Pulse (Linux PSI & Compute Field)** — Real `/proc/pressure/{cpu,memory,io}` stall diagnostics, 22-thread P/E/LP-E oscilloscope, and 5-layer memory anatomy (`Anon`, `Zswap`, `Slab`, `PageCache`, `Swap`).
- **2 · Entities (Port / Mount / Cgroup Tracer)** — Reverse-locate `:port`, `/mount`, PID, or Hyprland window; live `sd-journal` tail; `SIGSTOP` freeze and core-session-guarded signal controls.
- **3 · Trace (Interactive Flame Graph & Forensics)** — Zero-root live kernel wait-channel/cgroup flame graph, on-demand Polkit On-CPU `perf` & Off-CPU `bpftrace` profiling, wakeup leaders, boot waterfall, and `coredumpctl` crash forensics.
- **4 · Silicon & Bus (Hardware & Hotplug Audit)** — Battery wear & D-Bus/EPP power profiles, dual NVMe PCIe link-degradation checks, USB4 480 Mbps cable-downgrade alerts, IPU6 V4L2 camera deduplication, safe external drive power-off, and zero-polling `AF_NETLINK` udev hotplug flight recorder.
- **5 · Reclaim (Btrfs-Safe Storage Curator)** — Btrfs CoW snapshot awareness, strict Mesa/Qt shader-cache protection (never runs `drop_caches`), async cleanup with CLI preview, and clickable Disk Lens treemap.
- **6 · Atlas + `I` X-Ray + Agent JSON CLI** — Contextual kernel contract fieldbook and pure-C++ headless CLI (`keel status --json`, `keel who :5432 --json`, `keel silicon --json`, `keel reclaim --dry-run --json`, `keel skill install`).
- **Quiet Bar Widget (`io.github.fieldnote-ops.keel`)** — Monochrome glyph (`󰘚`) under nominal posture; shifts to theme accent on `Watch` and urgent color on `Action`. Left-click opens the live headroom card with instant jumps to `Entities [2]`, `Trace [3]`, and `Reclaim [5]`; right-click opens the full workbench. Bilingual (`en` + `zh-CN`), dark & light theme native.

---

## Installation (2 Lines on Arch Linux / Omarchy `x86_64`)

> **Manual setup notice:** Omarchy shell plugins do not execute install hooks and cannot bundle compiled binaries. Install the native `keel` package first (prebuilt `x86_64` package from GitHub Releases — no compilation required), then enable this bar plugin. If `keel` is missing from `PATH`, the popup displays a clear reminder instead of failing silently.

### Step 1 — Install the Native `keel` Binary

**Fastest — prebuilt Arch Linux `x86_64` package** (built & `ctest`-verified in Arch Linux CI, checksums in [`SHA256SUMS`](https://github.com/fieldnote-ops/keel/releases/latest)):

```bash
sudo pacman -U https://github.com/fieldnote-ops/keel/releases/latest/download/keel-x86_64.pkg.tar.zst
```

<details>
<summary>Alternative: build from source in user-space (x86_64 or aarch64, zero root required)</summary>

```bash
sudo pacman -S --needed cmake ninja pkgconf qt6-base qt6-declarative qt6-svg systemd-libs
git clone https://github.com/fieldnote-ops/keel.git
cd keel
./scripts/install.sh --no-plugin
```

*(Or build an Arch package locally via `cd packaging && makepkg -si`.)*
</details>

### Step 2 — Install & Enable This Bar Plugin

```bash
omarchy plugin add https://github.com/fieldnote-ops/keel-bar.git --enable
```

### Removal

```bash
omarchy plugin disable io.github.fieldnote-ops.keel
omarchy plugin remove io.github.fieldnote-ops.keel
```

To also remove the native `keel` package, run `sudo pacman -Rns keel` (or `./scripts/uninstall.sh` if installed from source).

---

## Configuration (`shell.json`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `refreshSec` | integer (`10–300`) | `30` | Fallback probe interval (seconds) when the Keel workbench window is closed. |
| `glyph` | string | `󰘚` | Nerd Font glyph displayed in the bar. |

## Security & Privacy

- **100% Unprivileged**: Never invokes `sudo`, `pkexec`, or writes to system or user configuration files.
- **Zero Network & Zero Credentials**: Reads only owner-private `$XDG_RUNTIME_DIR/keel/bar.json` (never falls back to shared `/tmp`) while the workbench is open, or runs read-only `keel status --bar-json` when closed.
- **Static Allowlist & Plain-Text Rendering**: Launch actions use a fixed static command allowlist and all dynamic text enforces `textFormat: Text.PlainText`.

## License

MIT License — see [LICENSE](LICENSE).
