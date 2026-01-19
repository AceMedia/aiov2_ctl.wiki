# Installation

## Requirements

- Debian Trixie (recommended)
- Python 3.10+
- sudo access
- uConsole with AIO v2 board

## Install

```bash
sudo python3 aiov2_ctl.py --install
```

This will:
- Install Python dependencies
- Copy aiov2_ctl to /usr/local/bin
- Install icons to /usr/local/share/aiov2_ctl
- Enable bash tab completion

Open a new shell after install.

---

## Updating

```bash
aiov2_ctl --update
```

---

## Autostart

```bash
aiov2_ctl --autostart
aiov2_ctl --no-autostart
```
