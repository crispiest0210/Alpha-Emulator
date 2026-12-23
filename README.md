# Alpha Emulator

Alpha runs Game Boy, Game Boy Color, Game Boy Advance and Nintendo DS software on a native Rust desktop app. The same emulator cores power a command-line runner for repeatable tests, screenshots and save-state playback.

[Installation and controls](SETUP.md) · [Contributing](CONTRIBUTING.md) · [Architecture](docs/successor-emulator/00-INDEX-AND-ARCHITECTURE.md) · [Benchmarks](docs/performance.md)

## Play a cartridge

Install [rustup](https://rustup.rs/) and follow the [platform instructions](SETUP.md#requirements). From the repository root, run

```sh
cargo xtask setup
cargo run --release -p frontend-native -- path/to/game.gba
```

Replace the path with your own dump or licensed homebrew. Omit the path to open the library. The first build compiles the graphics and audio dependencies. No commercial games, boot ROMs or BIOS images ship with Alpha.

Use **WASD** to move, **Space** for A, **R** for B and **Enter** for Start. **Escape resets the machine.** See [all bindings](SETUP.md#controls) and [save recovery](SETUP.md#save-recovery).

## Compatibility

| System | Tested behavior | Known limits |
|---|---|---|
| Game Boy | 11 individual CPU instruction tests, instruction and memory timing, pixel-exact dmg-acid2 | Combined CPU suite stops early. 9/12 sound and 6/12 mooneye PPU cases pass. |
| Game Boy Color | Pixel-exact cgb-acid2 and 11/12 sound cases | Wave RAM reads need finer timing. |
| Game Boy Advance | ARM, Thumb, memory and BIOS suites, affine graphics, PSG and direct sound | Flash and SRAM test failures. No EEPROM or cartridge clock. |
| Nintendo DS | Homebrew, 2D and 3D output, touch and audio. One retail game reached its first dialogue. | Limited title coverage. No real-time clock or Wi-Fi. |

On December 23, 2026, the local [accuracy suite](testing/corpus/src/lib.rs) ran 56 cases. **41 passed and 15 matched documented failures.** A passing harness run means that no result changed unexpectedly. It does not establish compatibility with every game.

## Components

| Area | Where to start |
|---|---|
| Desktop | [Native interface](crates/frontend-native/src/app.rs) and [session worker](crates/frontend-core/src/emulation.rs) handle playback, key bindings, the HUD and frame delivery. |
| Storage | [Library](crates/library/src/lib.rs) maintains the SQLite index. [Save states](crates/savestate/src/lib.rs) use GB/GBC v5, GBA v7 and DS v6 payloads. |
| Debugging | [Debugger](crates/debugger/src/lib.rs) supports breakpoints, watchpoints, registers, memory and disassembly. The DS view targets ARM9. |
| Performance | [Paired measurements](docs/performance.md) distinguish active programs from stationary DS loops. |
| Testing | [Harness](testing/harness/src/lib.rs) runs cartridges, checks output and exercises state restoration. |

## Reproduce a frame

After [fetching the test corpus](CONTRIBUTING.md#accuracy-suite), run

```sh
cargo run -p frontend-headless -- run testing/test-roms/gb/dmg-acid2.gb --frames 60 --save-frame frame.png --save-state frame.ast
```

The verified framebuffer hash is `17a0f9970ac4d084`. Use the [headless guide](SETUP.md#headless-runner) to replay a state or script input. Include the command and hash in a [bug report](CONTRIBUTING.md#reporting-a-bug).

## Development priorities

Investigate GBA save protocols, GB audio and display timing, and DS accuracy coverage. The [architecture index](docs/successor-emulator/00-INDEX-AND-ARCHITECTURE.md) maps design requirements to source files and tests. [Engineering notes](AGENTS.md) cover project workflow and previous regressions.

## License

Choose [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE). Test cartridges retain their respective licenses.
