# PyOverScreen · architecture

Inspected [cb3e4ae6f5](https://github.com/Cavanshirpro/PyOverScreen/commit/cb3e4ae6f5dd4ec688c50408079ef5ed6476af5d) on main. Read [agent rules](AGENTS.md) before editing. Use the IDs in the [roadmap](ROADMAP.md#verification-plan) to select the relevant section.

## System boundary

A PySide6 process manages independent media overlays and saved profiles. Window targeting varies by platform. Nuitka packaging must preserve runtime resources.

**Local references** — [scripts/build_nuitka.py](scripts/build_nuitka.py).

**Verification entry point** — Use synthetic local media on Windows and X11. Compare source and packaged execution and record the window manager.

Each section identifies the implementation or distribution surface and the behavior to preserve. The two checks are acceptance criteria. They do not certify the baseline.

## 1. Overlay state

[PyOverScreen.py](PyOverScreen.py)

Position, scale, opacity and interaction belong to individual overlays.

### 1.1 Baseline

Save and reload a profile with two differently sized overlays.

### 1.2 Boundary case

Lock one overlay and verify the other remains interactive and unlocking is reachable.

## 2. Window targeting

[x11_windows.py](x11_windows.py) · [PyOverScreen.py](PyOverScreen.py)

Target tracking depends on desktop capabilities and window lifetime.

### 2.1 Baseline

Move a test window under X11 and compare overlay placement.

### 2.2 Boundary case

Close a target and verify the overlay does not attach to an unrelated window.

## 3. Packaged runtime

[scripts/build_nuitka.py](scripts/build_nuitka.py) · [scripts/build-windows.ps1](scripts/build-windows.ps1) · [scripts/build-unix.sh](scripts/build-unix.sh)

The standalone app needs packaged resources outside the original working directory.

### 3.1 Baseline

Launch a locally built package from a clean directory and open a local image.

### 3.2 Boundary case

Remove a media fixture and verify a recoverable error leaves other overlays running.
