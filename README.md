# Alpha Emulator

A from-scratch, multi-generation Nintendo handheld emulator written in Rust, targeting the
Game Boy, Game Boy Color, Game Boy Advance, and Nintendo DS.

It is a clean-room implementation: the emulation core is original Rust, with no vendored
third-party emulator embedded as a black box, and no browser engine in the rendering path.
Rendering is native GPU (`wgpu` + `winit`), audio is `cpal` fed from a lock-free ring buffer,
and the emulation core is a pure library with zero UI-framework dependency.

## Quick start

```sh
cargo xtask setup                       # checks your machine; on Linux it names two packages to install
cargo xtask dev -- path/to/rom.gba      # build, then play
```

That is the whole thing on macOS and Windows. The first build takes a few minutes. Bring your own
ROM — none are included here and none ever will be. **[SETUP.md](SETUP.md)** has the full guide:
controls, per-OS packages, where saves go, and what to do when something goes wrong.

## Status

| System | Boots | Playable | Accuracy suite | Notes |
|---|---|---|---|---|
| Game Boy (DMG) | ✅ | ✅ | ⚠️ | Plays in the window with sound and input, measured at 100% speed. Passes all 11 Blargg `cpu_instrs` sub-tests, `instr_timing`, `mem_timing`, `dmg-acid2` pixel-exact, 9 of 12 `dmg_sound` sub-tests, all 4 mooneye `oam_dma` tests, and 6 of 12 mooneye PPU tests. **Mode 3's length is computed per scanline** from fine scroll, window and objects, so `HBlank` lands where hardware puts it; a register rewritten *within* a line still does not split it |
| Game Boy Color | ✅ | ✅ | ⚠️ | Plays. 11 of 12 Blargg `cgb_sound` sub-tests pass; `cgb-acid2` is pixel-exact against its reference |
| Game Boy Advance | ✅ | ✅ | ⚠️ | Passes `gba-suite`'s ARM, Thumb, memory, and BIOS ROMs. **A commercial game plays at a measured 100% speed** with backgrounds, sprites, affine effects, mosaic, and colour blending. BIOS calls work in both instruction sets, decompressors included. **All four PSG channels are mixed alongside direct sound.** The `save/` ROMs found two real save-chip bugs, tracked as known failures; no cartridge clock or EEPROM |
| Nintendo DS | ✅ | ⚠️ | ⚠️ | **Runs real libnds homebrew and a retail game.** Pokemon Platinum boots, plays its intro, and reaches its first dialogue; the homebrew includes one that streams its data off its own cartridge and renders a textured, normal-mapped 3D scene. No real-time clock and no wifi |

**All four systems boot with picture and sound and play commercial games at full speed.** The DS
is the newest and the least proven: one retail title has been played, not a library. The Game Boy
and Game Boy Color are held to the strictest accuracy bar here — 41 corpus ROMs pass and every one
that does not carries a written diagnosis of why. See each system's notes for specifics.

The application has a ROM library, video, audio, keyboard and touchscreen input, quicksave and
quickload, rewind, an HUD, a rebindable keymap, screenshots, and an in-app debugger with registers,
disassembly, a memory viewer, breakpoints, and watchpoints.
Save-state layouts are pinned by tests for all four systems. GBA states now preserve prefetch and
access timing across a load; older GBA and DS slots report an incompatible version before changing
the running game.

## Status & Next Steps

*Last reviewed 2026-11-24, against `main` at `f46e133`.*

**State: working.** On an Apple Silicon Mac with the pinned toolchain (1.97.1), these all succeed
on a clean tree:

| Command | Result on 2026-11-24 |
|---|---|
| `cargo build --workspace` | builds, no warnings |
| `cargo test --workspace` | 1821 passed, 0 failed, 8 ignored (about 1 minute warm) |
| `cargo xtask lint` | `fmt --check` and `clippy -D warnings` both clean |
| `cargo test -p harness -- --nocapture` (the accuracy suite, ROMs already fetched) | 41 pass, 15 known failures, each with a written diagnosis, none unexpected |
| `cargo run -p frontend-headless -- run testing/test-roms/gb/dmg-acid2.gb --frames 60 --save-frame out.png` | runs and writes the PNG |
| `cargo xtask setup` | reports all required dependencies present |

`cargo xtask dev` (the windowed frontend) was **not** run in this review. Its last recorded hands-on
check is in [AGENTS.md](AGENTS.md) under "What 'verified' means for the frontend".

**In progress.** `f46e133` was pushed on 2026-11-24.
It bumps the save-state layout to **GBA v7**, which now serialises the `WAITCNT` prefetch, the next
sequential address, and the pending-fetch marker, and to **DS v6**, which covers the firmware image
and SPI command state. It also pins the version, length, and hash of a freshly booted state for all
four systems. Older GBA v6 and DS v5 save-state slots now fail with an incompatible-version error.
This is deliberate: there is no migration path.

**Branches.** On 2026-11-30 the merged or superseded branches `nds-bios-hle`, `worktree-gb-mode3-timing`,
`gb-rtc-save-persistence` (same change as `0e693ea`), and `worktree-doc-fixes` (applied selectively in `a2c7c42`)
were deleted. `worktree-gba-intrwait` (remote only) is fully merged. `worktree-gba-harness-fixes` (remote only)
is the one branch with real work that is not on `main`: a GBA PPU debugger and a rendering golden manifest, both
deferred in `40c86c8` along with the reasons.

**Next steps, in priority order:**

- [ ] Fix CI, which has failed on every run since at least 2026-08-25 (checked 2026-11-30). Two jobs fail:
      `test (macos-latest)` on `frontend-core` `stepping_while_paused_advances_exactly_the_requested_frames`
      (`crates/frontend-core/src/tests.rs:305`; passes locally and on Linux/Windows), and `cargo-deny`, which
      cannot install the pinned toolchain inside its container and reports license and wildcard path-dependency
      errors.
- [x] Add `*.ast` (the real save-state extension), `*.sav.bak*`, and `config.toml.bad` to
      `.gitignore` (done 2026-11-24). Still open: decide whether to ignore BIOS/firmware dumps (`*.bin`).
- [ ] Fix the GBA FLASH save bug: `gba_suite_save_flash64` and `gba_suite_save_flash128` both fail
      sub-test 4. They share `cart_common::Flash`, so this is probably one bug. The diagnosis is in
      the `expected_failure` notes in `testing/corpus/src/lib.rs`.
- [ ] Fix `gba_suite_save_sram` sub-test 1: the first SRAM read returns `0x00` because fresh SRAM
      is zero-filled. The root cause has not been confirmed.
- [ ] Implement GBA EEPROM saves. They are currently reported as absent.
- [ ] Port the rendering golden manifest from `origin/worktree-gba-harness-fixes`. It needs
      reimplementing against `testing/corpus` rather than merging; see `40c86c8`.
- [ ] Find out why the combined `blargg_cpu_instrs` ROM executes `STOP` at `pc=0xC304`, even though
      all 11 sub-tests pass on their own.
- [ ] Add real-time clocks: GBA cartridge GPIO (`0x080000C4`-`0x080000C8`) and the DS RTC.
- [ ] Test the frontend paths that have never been pressed by hand (quicksave, quickload, rewind,
      the HUD toggle, keybind capture) in a real window.
- [ ] Longer term: step the GB APU at t-cycles (`dmg_sound` 09/10/12, `cgb_sound` 09), add a
      per-dot PPU fetcher (the 6 failing mooneye PPU ROMs), add DS accuracy-corpus coverage, and add
      an ARM7 view to the debugger.

## What actually works

For each system's implementation status, gaps worth noting, and the bugs worth knowing about before
debugging timing or graphics, see:

- **Game Boy / Game Boy Color**: The CPU is complete — every Blargg `cpu_instrs` sub-test,
  `instr_timing` and `mem_timing` pass, and both acid2 ROMs are pixel-exact. Two gaps remain and
  both are architectural rather than bugs: the APU is stepped once per machine cycle where three
  `dmg_sound` sub-tests resolve single t-cycles, and the PPU draws each line whole where the
  remaining mooneye PPU tests want a per-dot fetcher. See `system-gb`'s crate docs.
- **Game Boy Advance**: `gba-suite`'s ARM, Thumb, memory, and BIOS ROMs pass, and a commercial game
  plays at full speed with sound. Seven rendering bugs surfaced and were fixed; see
  **[AGENTS.md](AGENTS.md)** under "Gotchas" for what they looked like and how they were found.
  All four PSG channels are now mixed alongside direct sound, closing what was long the project's
  biggest gap. Still open: the `save/` ROMs expose two real save-chip protocol bugs, and there is
  no cartridge clock or EEPROM. See `system-gba`'s crate docs for the full list.
- **Nintendo DS**: Boots and draws both screens with sound and 3D. Runs real libnds homebrew, and
  Pokemon Platinum plays. **One retail title, not a library** — and no real-time clock, so a game
  with a day-and-night cycle sees a clock that never starts. See `system-nds`'s crate docs and
  **[AGENTS.md](AGENTS.md)** under "Start here" for the gaps, the implementation summary, and what
  has been verified.

## Performance

Measured on an Apple M3. **[docs/performance.md](docs/performance.md)** has full numbers and the
reasoning: all systems meet their targets with 5x to 80x margin, so no dynamic recompiler has been
added. The DS is the tightest at 3.2x real time. One optimisation — the DS bus reading RAM at its
real width instead of composing wide accesses out of byte accesses — dropped a frame by 65% and is
the only one worth the risk.

## Installing

There are no released builds yet. When there is a tag, CI builds the windowed application and
CLI driver for Linux, macOS on both architectures, and Windows. Nothing is code-signed or
notarised, so macOS and Windows will warn on first run — expected for an unsigned build.

Until then, build it yourself: `cargo xtask setup` and `cargo xtask dev`. See **[SETUP.md](SETUP.md)**.

## Playing and debugging

- `cargo xtask dev` opens the native frontend. Drop a ROM onto the window or paste its path into
  the library panel.
- `cargo run -p frontend-headless -- run path/to/rom.gb --frames 600` plays without a window. Use
  `--save-frame out.png` to render the final framebuffer, `--state file.ast` to load a save state,
  and `--press button@frame` for scripted input.
- **Reporting a bug?** See **[CONTRIBUTING.md](CONTRIBUTING.md)** under "Reporting a bug" for how
  to capture the frame where it happens and make the diagnosis five-minute instead of five-hour.

## Developer guide

- **[SETUP.md](SETUP.md)**: Building, controls, where saves go
- **[CONTRIBUTING.md](CONTRIBUTING.md)**: The three rules, testing, bug reports
- **[AGENTS.md](AGENTS.md)**: Standing workflow and paid-for mistakes (read if you are an AI agent)
- **[docs/performance.md](docs/performance.md)**: Benchmarks and the optimisation policy
- **[docs/successor-emulator/](docs/successor-emulator/)**: Full architecture and design rationale

The project works through twenty prompt files in `docs/successor-emulator/` **in order**, starting
with **[00-INDEX-AND-ARCHITECTURE.md](docs/successor-emulator/00-INDEX-AND-ARCHITECTURE.md)**.

## Accuracy suite

`cargo xtask fetch-test-roms` pulls the corpus into the gitignored `testing/test-roms/`, then
`cargo xtask test --accuracy` runs it. Despite the "Game Boy accuracy suite" heading it prints, the
corpus covers GB, GBC, GBA (`gba-suite`), and two DS homebrew ROMs. As of 2026-11-24, 41 pass and 15
are tracked known failures. Nothing is vendored, and the tests skip cleanly when ROMs are absent.
The ROM list and each `expected_failure` diagnosis live in `testing/corpus/src/lib.rs`.
**[AGENTS.md](AGENTS.md)** explains the reasoning behind them.

## Crate architecture

Two mechanical rules are enforced by CI:

1. **Crate boundaries are a dependency direction.** No system/CPU/PPU/APU crate may depend on
   `winit`, `wgpu`, `egui`, or `cpal`. The emulation core is a pure library.
2. **`Savable` is implemented when the struct is written**, never bolted on later by reaching into
   another module's private fields.

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for details and the rationale behind each.

## License

Dual-licensed under MIT or Apache-2.0, at your option.
