# Keel Bar Widget (`io.github.fieldnote-ops.keel`)

Quiet, zero-daemon **Omarchy 4.5 (Quattro)** bar posture indicator and headroom popup card for [**Keel · 龙骨**](https://github.com/fieldnote-ops/keel) — the native C++20 + Qt6 Quick system steward, entity locator, flame graph profiler, peripheral governor, and Btrfs storage curator.

<p align="center">
  <img src="preview.png" alt="Keel Bar Widget & Workbench preview" width="100%" />
</p>

## Features

- **Calm Exception-First Bar Mark**: Quiet monochrome icon (`󰘚`) under nominal posture; shifts to theme accent on `Watch` and urgent color on `Action`.
- **Instant Headroom Popup (Left-Click)**: Shows live CPU/PSI load, available RAM with usage bar, root storage headroom with usage bar, AC/battery thermal summary, and quick jumps straight into `Entities [2]`, `Trace [3]`, or `Reclaim [5]`.
- **Right-Click Shortcut**: Opens the full `keel` workbench immediately.
- **Zero Background Daemon**: While `keel` is open, reads owner-private `$XDG_RUNTIME_DIR/keel/bar.json` with zero forks; when closed, runs a lightweight unprivileged `keel status --bar-json` snapshot every 30s (configurable `10–300s`).
- **Bilingual (`en` + `zh-CN`)**: Automatically follows Omarchy's active shell language and theme (dark & light).

---

## External Dependency (Manual Setup Required)

> **Important:** Omarchy shell plugins do not run install hooks and cannot compile native binaries automatically. This bar widget requires the **`keel`** binary from [**fieldnote-ops/keel**](https://github.com/fieldnote-ops/keel) to be installed on your `PATH` (for example `~/.local/bin/keel` or `/usr/bin/keel`). If `keel` is missing, the popup clearly displays a reminder instead of failing silently.

### Step 1 — Install the `keel` Binary

```bash
sudo pacman -S --needed cmake ninja pkgconf qt6-base qt6-declarative qt6-svg systemd-libs
git clone https://github.com/fieldnote-ops/keel.git
cd keel
./scripts/install.sh --no-plugin
```

*(Alternatively, build and install via `cd packaging && makepkg -si` inside the `fieldnote-ops/keel` repository.)*

### Step 2 — Install & Enable This Bar Plugin

```bash
omarchy plugin add https://github.com/fieldnote-ops/keel-bar.git --enable
```

### Removal

```bash
omarchy plugin disable io.github.fieldnote-ops.keel
omarchy plugin remove io.github.fieldnote-ops.keel
```

To also remove the `keel` workbench binary, run `./scripts/uninstall.sh` from your `fieldnote-ops/keel` checkout (or `sudo pacman -Rns keel` if installed via package).

---

## Configuration (`shell.json`)

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `refreshSec` | integer (`10–300`) | `30` | Fallback probe interval (seconds) when the Keel workbench window is closed. |
| `glyph` | string | `󰘚` | Nerd Font glyph displayed in the bar. |

## Security & Privacy

- **100% Unprivileged**: Never invokes `sudo`, `pkexec`, or writes to system or user configuration files.
- **Zero Network & Zero Credentials**: Reads only local kernel posture via `keel status --bar-json` and owner-private `$XDG_RUNTIME_DIR/keel/bar.json` (never falls back to shared `/tmp`).
- **Plain-Text Escaping**: All dynamic text rendered in QML enforces `textFormat: Text.PlainText` and input sanitization.

## License

MIT License — see [LICENSE](LICENSE).
