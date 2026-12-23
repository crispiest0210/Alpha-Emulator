# Contributing to Alpha

[Build instructions](SETUP.md) · [Architecture and specifications](docs/successor-emulator/00-INDEX-AND-ARCHITECTURE.md) · [Project workflow](AGENTS.md) · [Performance](docs/performance.md)

## Start with a reproducible case

Find the relevant chapter in the architecture index. Each chapter links to the current implementation and gives a focused check. Read the existing tests and reproduce the issue before changing behavior. Prefer a small synthetic program, generated scene or register sequence that fails for the same reason as the original report.

```sh
cargo xtask setup
cargo xtask build
cargo test -p system-gba
cargo xtask lint
cargo test --workspace
```

Replace `system-gba` with the affected package. Run both GB models for shared timing, audio or graphics changes. A native UI change also needs a window check with an isolated [data directory](SETUP.md#files-and-settings). State exactly which controls you used.

## Ownership and dependencies

| Change | Owner | Review question |
|---|---|---|
| CPU decoding and exception entry | [CPU crates](docs/successor-emulator/04-cpu-arm7tdmi.md) | Does the instruction still use the bus and report its real cost? |
| Registers, interrupts and peripherals | Respective `system-*` crate | Can a second model share the implementation with a parameter? |
| Shared pixels, sound channels or cartridge storage | `ppu-tile2d`, `apu-shared`, `cart-common` | Do the consumers agree on timing and priority? |
| Playback and persistence | [frontend-core](crates/frontend-core/src/lib.rs) and [library](crates/library/src/lib.rs) | Can a headless test exercise the behavior? |
| Panels and platform services | [frontend-native](crates/frontend-native/src/app.rs) | Does the panel return a `UiAction` with side effects handled in the app? |

Keep `winit`, `wgpu`, `egui` and `cpal` out of emulation crates. Check [dependency policy](deny.toml) and run `cargo deny check bans` when changing the graph. Keep fixture fetching independent of the emulator build. A contributor should be able to build `xtask` even with a broken core.

Do not vendor commercial ROMs, copyrighted BIOS images, binary dependencies, system libraries or `.pc` files. A system dependency change must update [setup](SETUP.md), [xtask](xtask/src/main.rs) and [CI](.github/workflows/ci.yml) together.

## Correctness checks

### Save states

Implement `Savable` alongside each stateful type. Save and load fields in matching order. Include pending interrupts, partial transfers, clock remainders and latches when they affect future execution. Keep host resources outside the payload.

For a layout change, bump the system version, update its pinned length and hash, and test rejection of the old version before it can modify the running machine. Compare uninterrupted execution with a restored run. See the [state format](docs/successor-emulator/16-savestate-framework.md).

### Graphics and timing

- Use at least two drawing layers for priority, window or blend tests. Give the lower layer and backdrop different colors so an incorrect fallback is visible.
- Park unused OAM entries. An all-zero table places visible sprites at the origin.
- Assert boundary behavior immediately before and after timer overflow, DMA completion or interrupt entry. Check work performed per frame as well as host speed.
- Use side-effect-free debug inspection. For write-only registers, inspect the decoded state held by the device.

## Accuracy suite

```sh
cargo xtask fetch-test-roms
cargo xtask test --accuracy
```

Test ROMs live in the ignored `testing/test-roms/` directory. When fixtures are already available, use `cargo test -p harness -- --nocapture` to inspect case output. A missing file can produce a skip. Check the number of executed cases before editing compatibility claims.

Register new cases in [the corpus](testing/corpus/src/lib.rs) with provenance, license, hardware, completion convention and frame budget. Record a reference hash only when a trusted output is available. Blargg CPU cases can report through serial. Sound tests report a status and message in cartridge RAM at `$A000`.

An `expected_failure` needs the specific broken rule, observable evidence and the missing behavior. The harness flags an unexpected pass. Confirm the fix, remove the old marker and run the entire suite again. Never hide a regression by changing the reference to match the current output.

## Performance changes

Follow the [paired measurement procedure](docs/performance.md). Use the same benchmark driver and fixtures on both revisions. Include an active control for idle-loop optimizations. Preserve debugger access logs and device scheduling. Report the workload, profile, machine, units and uncertainty. Separate frame throughput from visible playback speed.

## Reporting a bug

Include the revision, OS, build profile, system, cartridge revision, reproduction steps and expected result. Describe the first incorrect frame or input. Specify whether the problem follows a reset, snapshot load or rewind.

```sh
git rev-parse HEAD
cargo run -p frontend-headless -- run path/to/game.gba --frames 600 --press start@30 --save-frame issue.png --save-state issue.ast
```

Include the hash and command. Review screenshots, paths and snapshots for personal or copyrighted material before sharing. Prefer a freely licensed reproduction. Keep commercial cartridges and firmware out of issues and commits.

## Pull requests

1. Explain the failure, the chosen fix and alternatives that affect compatibility or maintenance.
2. Include a regression test, relevant accuracy results and any manual checks still outstanding.
3. Run `cargo xtask lint` and `cargo test --workspace`. For documentation changes run `cargo doc --workspace --no-deps --document-private-items` and check links.
4. Update affected status tables, crate documentation, specifications and setup instructions. Keep the diff free of generated captures, saves and Criterion output.

Contributions follow the workspace's [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE) licensing. Identify the source and license of third-party test material separately.
