# Install and run Alpha

[Overview](README.md) · [Controls](#controls) · [Save recovery](#save-recovery) · [Headless runner](#headless-runner) · [Troubleshooting](#troubleshooting)

## Requirements

Install [rustup](https://rustup.rs/), Git and a native linker. The repository selects Rust 1.97.1 through [rust-toolchain.toml](rust-toolchain.toml). The first build needs network access to download dependencies.

| Platform | Build requirements |
|---|---|
| macOS | Xcode Command Line Tools. Run `xcode-select --install` if the linker is missing. |
| Windows | MSVC Rust toolchain and Visual Studio C++ Build Tools with a Windows SDK. |
| Linux | `pkg-config`, ALSA development headers and an X11 or Wayland development environment. |

### Linux packages

Choose the command for your distribution. These include headers for both window systems.

```sh
# Debian or Ubuntu
sudo apt install libasound2-dev pkg-config libx11-dev libxkbcommon-dev libwayland-dev

# Fedora or RHEL
sudo dnf install alsa-lib-devel pkgconf-pkg-config libX11-devel libxkbcommon-devel wayland-devel

# Arch
sudo pacman -S alsa-lib pkgconf libx11 libxkbcommon wayland
```

## First launch

```sh
git clone https://github.com/crispiest0210/Alpha-Emulator.git
cd Alpha-Emulator
cargo xtask setup
cargo xtask dev
```

The setup check reports missing packages and optional tools. You can play without the optional developer utilities. Drop a cartridge into the window or supply its path at launch.

```sh
cargo run --release -p frontend-native -- "path/to/my game.gba"
```

For an isolated library, add `--data-dir` before the cartridge path. Use a fresh folder that you can keep if you want to retain progress.

```sh
cargo run -p frontend-native -- --data-dir ./alpha-test "path/to/game.nds"
```

### Cartridge formats

Use an uncompressed `.gb`, `.gbc`, `.gba` or `.nds` file from a cartridge you own or licensed homebrew. The [platform selector](crates/frontend-core/src/platform.rs) uses the file extension. Both frontends can start without a BIOS. The desktop command accepts a cartridge path and `--data-dir`. It has no BIOS selection flag.

Check [compatibility](README.md#compatibility) before relying on in-game saves. GBA EEPROM is unsupported, and some Flash and SRAM tests still fail. GBA and DS games that require a cartridge or system clock may behave differently.

## Controls

| Default key | Action |
|---|---|
| W / A / S / D | Up / left / down / right |
| Space / R | A / B |
| Q / E | L / R on GBA and DS |
| T / G | X / Y on DS |
| Enter / Left Shift | Start / Select |
| P | Pause or resume |
| Hold Tab | Fast-forward |
| Hold Backspace | Rewind when enabled |
| F1 | Toggle the HUD |
| F2 / F3 | Save / load the quick slot |
| F9 | Toggle the debugger |
| F11 / F12 | Toggle fullscreen / capture a screenshot |
| Escape | Reset the emulated machine |

The **Keys** panel changes bindings. Keys follow physical positions, so printed letters may differ on non-QWERTY layouts. Click or drag on the lower DS screen for touch input.

## Files and settings

Read the data and configuration paths in the desktop startup log. With `--data-dir ./alpha-test`, the [path resolver](crates/library/src/paths.rs) uses these locations under `alpha-test`.

| Relative path | Contents |
|---|---|
| `config/config.toml` | Key bindings, presentation, audio, speed and rewind preferences |
| `data/library.sqlite3` | Library index and state metadata |
| `data/saves/Game.gba.sav` | In-game battery save for `Game.gba` |
| `data/states/Game.gba/` | Quick slots and named snapshots with the `.ast` extension |
| `data/screenshots/` | Captured frames |

Close Alpha before editing or restoring files. Back up both directories before switching builds. A battery save stores progress written by the game. A snapshot stores the emulated machine at one instant and depends on the system's state version.

## Save recovery

1. Close Alpha and copy the entire saves directory to a safe location.
2. Check the platform suffix and the data directory used at launch. `Game.gb` and `Game.gba` have separate saves.
3. If a save could not load, look for `.sav.bak` or a numbered backup. Alpha moves the unreadable file aside when possible. If moving it fails, writes to that path stop for the session.
4. Preserve any newer save before copying a compatible backup to the original `.sav` name. Reopen the same cartridge and check progress.

Older names without a platform suffix migrate automatically only when ownership is unambiguous and the destination is free. If two systems share a title, identify the correct cartridge before renaming an old file.

An incompatible `.ast` requires a matching build. Use that build to make an in-game save where the cartridge supports it. Renaming a snapshot to `.sav` cannot convert its contents.

## Headless runner

Run these commands from the repository root after [fetching the corpus](CONTRIBUTING.md#accuracy-suite).

```sh
cargo run -p frontend-headless -- run testing/test-roms/gb/dmg-acid2.gb --frames 60 --save-frame frame.png --save-state frame.ast
cargo run -p frontend-headless -- run testing/test-roms/gb/dmg-acid2.gb --state frame.ast --frames 1
```

Both commands produced `17a0f9970ac4d084` in the December 2026 check. For interactive programs, repeat `--press start@30` and `--press a@60:5` to hold Start for the default ten frames and A for five. Use `--trace-every 60` for periodic diagnostics. Run `cargo run -p frontend-headless -- run --help` for the complete option list.

### Inspect and compare cartridges

```sh
cargo run -p frontend-headless -- identify testing/test-roms/gb/dmg-acid2.gb
cargo run -p frontend-headless -- check-determinism testing/test-roms/gb/dmg-acid2.gb --frames 60
```

The first command reports the library identity. The second compares final framebuffer hashes from two runs. Matching pictures do not establish that audio, timing or every byte of state agrees.

## Troubleshooting

| Symptom | First check |
|---|---|
| Build cannot find a system package | Run `cargo xtask setup` and check the development headers for your distribution. |
| A key produces an unexpected action | Check the physical binding in **Keys** and whether the debugger is paused. |
| Playback stutters | Try the release build at normal speed with rewind disabled. Compare a headless run to isolate desktop overhead. |
| A game opens with missing progress | Verify the cartridge, platform suffix and data directory before saving again. |
| A graphical error repeats | Capture the frame and a matching state. Follow the [bug report guide](CONTRIBUTING.md#reporting-a-bug). |
