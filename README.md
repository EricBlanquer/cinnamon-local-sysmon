# Local System Monitor - Cinnamon Applet

A Cinnamon panel applet that monitors CPU, RAM and temperature of the local machine, displayed as sparkline graphs.

## Features

- **Sparkline graphs** for CPU, RAM and temperature in the panel with customizable colors and widths
- **Color-coded tooltip** on hover: CPU %, temperature, memory breakdown (used, cached, buffers, free, swap)
- **Auto-detection** of CPU thermal zone (configurable)
- **Configurable label** displayed next to the graphs

## Installation

```bash
git clone https://github.com/EricBlanquer/cinnamon-local-sysmon.git ~/.local/share/cinnamon/applets/local-sysmon@eric.blanquer
```

Then add it via **System Settings > Applets**.

## Configuration

Right-click the applet > Configure:

| Setting | Default | Description |
|---------|---------|-------------|
| Label | *(empty)* | Text shown in the panel and tooltip |
| Update Interval | 5s | Polling frequency (1-120s) |
| CPU graph color | `#3399ff` (blue) | Color of the CPU sparkline graph |
| Memory graph color | `#33cc66` (green) | Color of the Memory sparkline graph |
| Temperature graph color | `#ff5050` (red) | Color of the Temperature sparkline graph |
| Thermal zone | *(empty)* | Thermal zone name (empty = auto-detect CPU) |
| CPU graph width | 40px | Width of the CPU graph (10-200px) |
| Memory graph width | 40px | Width of the Memory graph (10-200px) |
| Temperature graph width | 40px | Width of the Temperature graph (10-200px) |

## How it works

The applet reads `/proc/stat`, `/proc/meminfo` and `/sys/class/thermal/` directly from the local filesystem. CPU usage is computed as a delta between two successive reads. Temperature is auto-detected from thermal zones (prefers `x86_pkg_temp`, `TCPU`, `coretemp`). No external dependencies needed.
