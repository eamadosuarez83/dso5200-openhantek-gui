# AGENTS.md

## What this is
Fork of OpenHantek6022 (upstream `OpenHantek/OpenHantek6022`) that adds a DSO-5200/5200A
control layer alongside the original 6022 stack. The 6022 code path is kept intact; the
new code lives in `openhantek/src/dso5200/`. `DSO5200_PORT.md` (Spanish) is the
authoritative status doc for the port — read it before touching the DSO-5200 path.

## Build & run
- Linux is the only fully supported platform (developed on Debian stable). Deps: Qt6 (>=6.2),
  FFTW3, libusb-1.0 (>=1.0.16), CMake >=3.12. `LinuxSetup_AsRoot` installs them.
- The binary is `build/openhantek/OpenHantek`, NOT at the repo root:
  `mkdir -p build && cd build && cmake .. && make -j$(nproc)`
- Package (deb/rpm/tgz): `fakeroot make -j4 package` inside `build/`.
- Run: `./openhantek/OpenHantek` (real scope) or `./openhantek/OpenHantek --demoMode` (no hardware).
- There is NO test suite and no lint/typecheck step — verification is build + run.
  `--demoMode` only exercises the 6022 family, not the DSO-5200.

## Architecture (non-obvious)
- `openhantek/src/`: `hantekdso/` (6022 core), `dso5200/` (new port), `usb/` (libusb),
  `post/` (DSP), `widgets/`+`docks/`+`configdialog/` (GUI), `exporting/`, `selectdevice/`.
- `dso5200/idsocontrol.h` defines `IDsoControl`, an abstract interface implemented by BOTH
  `HantekDsoControl` (6022) and `Dso5200DsoControl`, so the GUI drives either one without
  knowing which is connected.
- Release builds compile with `-fno-rtti`: use `IDsoControl::asHantekDsoControl()` instead
  of `dynamic_cast` to detect the concrete 6022 class.
- Namespace collision is real: `Hantek` (6022) and `Hantek5200` (DSO-5200) coexist in one
  binary; `ControlCommand`/`BulkCommand` exist in both. Mind which one you touch.
- `DSOModel` gained a `twoStageFirmware` flag: the DSO-5200 is a pure FX2 needing a
  loader + firmware in two stages, unlike the 6022 (FX2LP, single stage).
- DSO-5200 capture runs on a private `std::thread` inside `Dso5200DsoControl` (started in
  its constructor), NOT the 6022 `CapturingThread`/`HantekDsoControl::stateMachine`.
- Version string comes from `git describe` at CMake configure time (tags must be present).

## Conventions
- Format with `make format` (clang-format; style in `openhantek/.clang-format` — LLVM-based,
  4-space indent, spaces inside parens, ColumnLimit 132). Commits must be `Signed-off-by`
  (`git commit -s`); push to a branch, not `main`.
- USB access requires `utils/udev_rules/60-openhantek.rules` in `/etc/udev/rules.d/` (or the
  existing dso5200basic rules covering VID/PID 04b4/04b5:5200/520a). Firmware is uploaded on
  every power-up — never persisted in flash.
- Persistent settings: `~/.config/OpenHantek/<model>_<serial>.conf`.

## Open bug: fast timebases measure time ~3.75x too long (30-nov-2026)
At 20/50 µs/div the GUI shows 33.33 MS/s and every time/frequency reading is stretched ~3.75x
(100 kHz reads as 26.67 kHz); at 500 µs/div (2.08 MS/s) readings are exact. The cause is in the
core, not the GUI: entry 0 of `kSlowTimebaseTable` in `../dso5200basic/src/device/dso5200.cpp`.
Investigation, test procedure and the ESP32 reference signal generator are documented (Spanish)
in `../dso5200basic/docs/muestreo/README.md`. Fix it there, then rebuild the GUI.

## Key reference docs
- `docs/build.md` — per-OS build details; `docs/developer_info.md` — data flow & class map.
- `DSO5200_PORT.md` — DSO-5200 port status (verified against real hardware) and pending items.
