# Alpha Emulator

Alpha is a native Rust emulator for Game Boy, Game Boy Color, Game Boy Advance and Nintendo DS.
The emulator cores run independently of the desktop interface. The desktop app uses `wgpu`,
`winit` and `cpal`. A headless runner supports repeatable tests and frame captures.

## Quick start

```sh
cargo xtask setup                       # checks your machine; on Linux it names two packages to install
cargo xtask dev -- path/to/rom.gba      # build, then play
```

[Setup](SETUP.md) · [Contributing](CONTRIBUTING.md) · [Engineering notes](AGENTS.md) · [Performance](docs/performance.md)

Use a cartridge dump you own. See [Setup](SETUP.md) for installation, controls, BIOS options
and save locations. For sustained play, build with `cargo run --release -p frontend-native -- path/to/rom.gba`.

## Status

| System | Verified coverage | Known limits |
|---|---|---|
| Game Boy | 11 CPU instruction tests, instruction and memory timing, pixel-exact dmg-acid2, 4 OAM DMA tests | 9/12 sound and 6/12 mooneye PPU tests pass. Mid-line changes need finer timing. |
| Game Boy Color | Pixel-exact cgb-acid2, 11/12 sound tests | Wave channel timing remains incomplete. |
| Game Boy Advance | ARM, Thumb, memory and BIOS suites, affine graphics, PSG and direct sound | Flash and SRAM test failures, no EEPROM or cartridge clock |
| Nintendo DS | Two screens, touchscreen, sound, 3D and homebrew. One retail title reached dialogue. | Limited compatibility testing, no RTC or Wi-Fi |

| Component | Current behavior |
|---|---|
| Desktop | Library, key rebinding, screenshots, HUD, rewind and quick saves |
| Debugging | Registers, disassembly, memory, breakpoints and watchpoints. DS inspection targets ARM9. |
| Save states | Layout tests cover all four systems. GBA v7 and DS v6 reject older incompatible slots. |
| Performance | [Frame times and reproduction steps](docs/performance.md) separate active execution, idle loops and rendering. |

## Next steps

- Confirm the macOS paused-stepping test and dependency checks in CI.
- Investigate Flash sub-test 4, SRAM initialization and the combined CPU suite's STOP at `0xC304`.
- Extend DS accuracy coverage, test desktop save and rewind controls manually and port the
  rendering manifest to `testing/corpus`. See [engineering notes](AGENTS.md#smaller-well-defined-items).

## Playing and debugging

- `cargo xtask dev` opens the native frontend. Drop a ROM onto the window or paste its path into
  the library panel.
- `cargo run -p frontend-headless -- run path/to/rom.gb --frames 600` plays without a window. Use
  `--save-frame out.png` to render the final framebuffer, `--state file.ast` to load a save state,
  and `--press button@frame` for scripted input.
- **Reporting a bug?** See **[CONTRIBUTING.md](CONTRIBUTING.md)** under "Reporting a bug" for how
  to capture the frame where it happens and make the diagnosis five-minute instead of five-hour.

## Development

Start with [Contributing](CONTRIBUTING.md) and the [architecture index](docs/successor-emulator/00-INDEX-AND-ARCHITECTURE.md).
Keep the cores independent of windowing, GPU and audio libraries. Implement `Savable` alongside stateful types.

```sh
cargo xtask lint
cargo test --workspace
cargo xtask fetch-test-roms
cargo xtask test --accuracy
```

The local accuracy run on 2026-12-23 covered 56 test cartridges. 41 passed and 15 matched tracked failures. Check for skipped cases before reporting
results. [The corpus](testing/corpus/src/lib.rs) records the reason for each expected failure.

## License

Dual-licensed under MIT or Apache-2.0, at your option.
