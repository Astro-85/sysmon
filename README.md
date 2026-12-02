# sysmon

A compact terminal monitor for Linux workstations with NVIDIA GPUs. One screen shows
CPU, RAM, GPU and VRAM usage, CPU and GPU temperature and power, and the processes
using the most CPU and each GPU. It leaves out clock speeds, fan curves, disks and
network, so the numbers that matter while a job runs are easy to find.

```
 sysmon   gpubox  ·  up 18h 13m  ·  load 1.27  0.97  0.77  ·  power 82 W                               c cpu   m mem   +/- 1s   q quit

 CPU     ▍░░░░░░░░░░░░░░░░░░░░░░░    1%    45°C     39 W   RAM   █▏░░░░░░░░░░░░░░░░░░░░░░    5%    5.9 / 125.7 GiB   AMD Ryzen 9 5950X
 Threads ▂▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁░▁▁   Swap  ░░░░░░░░░░░░░░░░░░░░░░░░    0%    0.0 /  59.6 GiB
 GPU0    ░░░░░░░░░░░░░░░░░░░░░░░░    0%    29°C     16 W   VRAM  ▍░░░░░░░░░░░░░░░░░░░░░░░    1%    1.4 /  95.6 GiB   RTX PRO 6000 Blackwell
 GPU1    ░░░░░░░░░░░░░░░░░░░░░░░░    0%    36°C     27 W   VRAM  ░░░░░░░░░░░░░░░░░░░░░░░░    0%    0.0 /  48.0 GiB   RTX A6000

 CPU        PID  USER        ▾CPU%     RAM   GPU%    VRAM  COMMAND
        1606645  alice       100.7    3.4G    0.0    662M  python run.py --state B --device cuda:0
        1609240  alice        26.9    894M   36.0    1.0G  python train.py
           1383  root          3.0     78M      –       –  coolercontrold
 GPU0       PID  USER         CPU%     RAM   GPU%   ▾VRAM  COMMAND
        1609240  alice        26.9    894M   26.0    710M  python train.py
        1606645  alice       100.7    3.4G    0.0    662M  python run.py --state B --device cuda:0
 GPU1       PID  USER         CPU%     RAM   GPU%   ▾VRAM  COMMAND
        1609240  alice        26.9    894M   10.0    326M  python train.py
```

In a terminal it's in color: bars go from green to yellow to red as they fill, high
temperatures are highlighted, and idle processes and threads fade out.

## Requirements

- Linux (reads `/proc` and `/sys`)
- Python 3.8+ standard library only. The script's first line is `#!/usr/bin/python3`, so
  it runs with the system Python regardless of which conda/venv environment is active.
- Optional: the NVIDIA driver (`nvidia-smi` and `libnvidia-ml.so.1`) for the GPU rows
  and per-process GPU usage. Without it, the CPU and RAM parts still work.
- A terminal with 256 colors and UTF-8 looks best. 8-color terminals also work.

## Install

```bash
git clone https://github.com/Astro-85/sysmon.git ~/sysmon
ln -sf ~/sysmon/sysmon ~/.local/bin/sysmon
```

With the symlink, `git pull` or local edits take effect right away. Make sure
`~/.local/bin` is on your `PATH`.

## Usage

```bash
sysmon            # live view, refreshes every second
sysmon -i 2       # refresh every 2 s
sysmon -s mem     # start with the CPU list sorted by RAM
sysmon -1         # print one snapshot and exit (works over ssh and in logs; colored on a tty)
```

| Key   | Action |
|-------|--------|
| `c`   | Sort the CPU process list by CPU% |
| `m`   | Sort the CPU process list by RAM |
| `+`/`-` | Change the refresh interval (0.5–10 s) |
| `q`   | Quit |

## What's on screen

**Title row.** Host name, uptime, load average and total power: CPU package power plus
the draw of every GPU. There's no wall or PSU sensor, so it leaves out the motherboard,
RAM, drives, fans and PSU losses; actual wall draw is typically 10–25% higher. If a
reading is unavailable (e.g. RAPL isn't readable), the sum of the rest is shown as `≥N W`.

**Top panel.** One row per device, all using the same columns:

| Row  | Usage bar | Temp | Power | Memory |
|------|-----------|------|-------|--------|
| CPU  | overall utilization | Tctl (AMD) / package (Intel) | package power from RAPL (see below) | RAM used / total |
| Threads | per-thread load as ticks on the bar track, spanning the bar, %, temp and power columns. The ticks always fill that full width, at any window size. Threads are grouped by physical core (SMT siblings side by side, a blank cell between cores) when there's room, otherwise drawn without gaps. When the cells don't divide evenly, some cores are one cell per thread wider, spread evenly along the strip; siblings always match. With more threads than cells, each cell shows the busiest of its threads. Idle threads get a faint tick | | | Swap used / total |
| GPU*n* | GPU utilization | GPU temp | power draw / limit | VRAM used / total |

**Window size.** The layout follows the terminal size live, including while you drag the
window edge:

- Bars grow with the window, up to 80 cells. From about 116 columns the device names
  appear at the right. The Threads strip grows with the bars, and its ticks widen to
  fill it.
- Below about 87 columns the memory rows move under their device (CPU, RAM, Threads,
  Swap, GPU0, VRAM, …), so every number stays visible. The top panel takes twice as many
  rows, so the process list is shorter. Rows stay whole down to about 39 columns.
- The title row drops the key hints first (full, then a compact `c  m  +/- 1s  q`), then
  the load average, then uptime. Host name and power stay.

**Process lists.** Every list has the same columns:

| Column | CPU list | GPU*n* list |
|--------|----------|-------------|
| CPU%   | process CPU usage (100 = one full core) | same |
| RAM    | resident memory | same |
| GPU%   | GPU (SM) usage summed over all GPUs, `–` if not on a GPU | usage on this GPU |
| VRAM   | VRAM summed over all GPUs | VRAM on this GPU |

The CPU list is sorted by CPU% (or RAM with `m`). Each GPU list is sorted by that GPU's
VRAM, which stays stable between refreshes. A GPU process at high CPU% but near 0% GPU%
is usually held up by data loading or Python overhead.

## Enabling CPU power readings

CPU power comes from the RAPL energy counter at
`/sys/class/powercap/intel-rapl:0/energy_uj`, which works on both AMD Zen and Intel.
By default only root can read it, and sysmon shows `–` in the power column until that
changes. sysmon starts showing power as soon as the file is readable, with no restart
needed.

**Until the next reboot:**

```bash
sudo chmod o+r /sys/class/powercap/intel-rapl:0/energy_uj
```

**Permanently** (a udev rule re-applies the permission at every boot):

```bash
echo 'SUBSYSTEM=="powercap", KERNEL=="intel-rapl:0", RUN+="/bin/chmod o+r /sys/class/powercap/intel-rapl:0/energy_uj"' \
  | sudo tee /etc/udev/rules.d/99-rapl-read.rules
sudo udevadm control --reload
sudo udevadm trigger --subsystem-match=powercap   # apply now without rebooting
```

Check it worked (the permissions should end in `r--`):

```bash
ls -l /sys/class/powercap/intel-rapl:0/energy_uj   # -r-----r-- root root ...
```

To undo:

```bash
sudo rm /etc/udev/rules.d/99-rapl-read.rules && sudo udevadm control --reload
```

**Security note:** the counter became root-only after the PLATYPUS attack
(CVE-2020-8694), in which unprivileged power readings were used to leak secrets. On a
single-user workstation the risk is small. On shared machines, weigh it before opening
the counter to all users.

## Limitations

- NVIDIA GPUs only. AMD and Intel GPUs aren't shown.
- The GPU lists include compute (CUDA) processes only. Desktop programs that hold VRAM,
  like Xorg or the compositor, count toward the VRAM bar but aren't listed.
- No history graphs, process filtering or killing. Use `btop`, `nvtop` or `nvitop`
  for those.
- It's written in Python and uses about 3% of one core at a 1 s refresh.

## License

MIT. See [LICENSE](LICENSE).
