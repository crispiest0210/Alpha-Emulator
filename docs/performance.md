# Performance

[Project overview](../README.md) · [Benchmarks](../testing/harness/benches/systems.rs) · [Specification](successor-emulator/18-performance-optimization.md)

## Frame times

Local macOS run on 2026-12-23 with Rust 1.97.1 and Criterion. Both builds used the same
benchmark driver, including the active DS control. The baseline used the emulator at
`0ed4bda`. Times are microseconds per frame, with lower values faster. Speedup divides
the baseline time by the updated time. These are point estimates, so small differences
can reflect system load.

| Workload | Before (µs) | After (µs) | Speedup |
|---|---:|---:|---:|
| `corpus/dmg_acid2` | 231.25 | 220.98 | 1.05× |
| `corpus/cgb_acid2` | 251.97 | 248.99 | 1.01× |
| `corpus/gba_suite_arm` | 651.80 | 437.00 | 1.49× |
| `gb/lcd_only` | 193.62 | 195.67 | 0.99× |
| `gb/rendering` | 230.86 | 213.45 | 1.08× |
| `gb/rendering_audio` | 326.11 | 309.95 | 1.05× |
| `nds/idle` | 3,804.40 | 14.23 | 267.35× |
| `nds/rendering` | 3,845.50 | 111.79 | 34.40× |
| `nds/active` | 7,340.00 | 6,546.30 | 1.12× |
| `nds/rasteriser` | 616.64 | 223.55 | 2.76× |
| `gba/spin` | 1,111.00 | 799.89 | 1.39× |
| `gba/vblank_wait` | 29.12 | 29.10 | 1.00× |

Only the stationary DS cases exceeded 20×. Neither measures active gameplay. These tests
exclude desktop presentation, audio output devices, rewind recording and frame pacing.

- **DS execution.** Both idle workloads end with the two CPUs branching in place.
  The rendering case also displays VRAM. When both cores are stationary the emulator
  advances to the next device boundary, preserving instruction debt. Armed watchpoints
  retain individual fetches. The active control increments registers in both loops.
- **DS 3D.** Three overlapping flat quads exercise opaque and translucent pixels.
  Equal span endpoints allow a shared shading result. Depth tests and blending still run
  per pixel. Textured gradients can cost more.
- **GBA.** The BIOS check shares the open-bus instruction peek. Wide ROM reads keep
  the original wait-state charge and fall back to byte handling at the image boundary.
- **GB and GBC.** Text backgrounds wrap once per tile run. The LCD-only case provides
  a control without normal background rendering.

## Reproduce the comparison

Use the same machine, toolchain, benchmark source and local test ROMs on both builds.
When comparing separate checkouts, set `CRITERION_HOME` to the same absolute directory.
Run each group in turn, first on the baseline and then on the updated build.

```sh
export CRITERION_HOME="$(mktemp -d)"
group='corpus/'  # repeat for gb/, nds/ and gba/
cargo bench -p harness --bench systems -- "$group" --noplot --warm-up-time 0.5 --measurement-time 2 --sample-size 30 --save-baseline final
cargo bench -p harness --bench systems -- "$group" --noplot --warm-up-time 0.5 --measurement-time 2 --sample-size 30 --baseline final
```

Use `cargo xtask bench --quick --filter nds/` for exploration. Check for skipped ROMs.
Run `cargo xtask test --accuracy` and compare state, audio and framebuffer tests before
accepting a speedup. For interpreter or JIT decisions, profile active programs with
representative graphics and interrupt traffic. Idle timings cannot justify a backend change.
