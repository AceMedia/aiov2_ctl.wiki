# aiov2_ctl

**aiov2_ctl** is a system-level control and telemetry tool for the **HackerGadgets uConsole AIO v2 Upgrade Kit**.

It provides:
- GPIO power control (GPS, LoRa, SDR, USB)
- Battery and power telemetry (truth-sourced from hardware)
- Live power monitoring and measurement
- A system tray GUI
- Turnkey setup for common radio and GNSS applications

This tool is designed to feel like a *first‑class system utility*, not a script.

---

## Quick Start

```bash
git clone https://github.com/AceMedia/aiov2_ctl.git
cd aiov2_ctl
sudo python3 aiov2_ctl.py --install
```

Open a new shell and try:

```bash
aiov2_ctl --status
aiov2_ctl --gui
```

Tab completion is enabled automatically.

---

## Hardware Context

This project targets the **uConsole AIO v2 Upgrade Kit**:

- GPIO‑controlled RF peripherals
- On‑board power monitoring
- Battery‑first power truth
- CM4 / CM5 compatible

Product page:
https://hackergadgets.com/products/uconsole-upgrade-kit

---

## Wiki Structure

- Installation
- CLI Usage
- GUI
- Power & Telemetry
- Applications
- Troubleshooting

