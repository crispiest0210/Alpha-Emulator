# Working on Alpha Emulator

Read the [architecture index](docs/successor-emulator/00-INDEX-AND-ARCHITECTURE.md) first, then the relevant numbered chapter. The twenty files form the ordered project specification. Each chapter distinguishes the running implementation from the original requirements.

Use the [README](README.md) for supported behavior, [Contributing](CONTRIBUTING.md) for review rules and [Setup](SETUP.md) for controls and storage. Check [performance measurements](docs/performance.md) before making a speed claim.

## Standing workflow

**Keep working until a limit actually forces a stop.** Not until a task feels finished, not at a
tidy-looking boundary, and not on a guess about how much budget is left. When one of the two
budgets — the context window or the session token allowance — is genuinely close to exhausted,
*then* run the handoff below. Until then, pick up the next piece.

Two things follow from that:

- **Keep tool output small.** Pipe through `head`, `tail`, or `grep`; never `cat` a large file
  — use `Read` with an offset. Bash results are one of the biggest consumers of the window, and
  every wasted line is a line of real work that does not happen later in the session.
- **Do not estimate remaining context; read it.** Estimates in this project have been wrong by
  thirty points in both directions, and stopping early on a bad guess wastes a whole session's
  worth of budget. `/context` is the measurement.
- **The two budgets are different.** Context is this window and refills on a new session; the
  session token allowance is cumulative spend and does not. Whichever is closer to its limit is
  the one that decides when to stop.

**Every time you stop developing — end of a chunk, a natural pause, running low on budget, the
user changing subject — update all affected documentation, then `git add`/`commit`/`push`.**
This is not something to ask about. It is part of "done", like passing tests.

Affected documentation means every surface making a claim the change just falsified:

- `README.md` — the per-system status table and the component status table
- `CONTRIBUTING.md` — when a convention changes
- `SETUP.md` — when a system dependency changes (also `xtask/src/main.rs` and
  `.github/workflows/ci.yml`; those three must move together)
- Crate-level `//!` docs, especially their Status sections
- `testing/corpus/src/lib.rs` — `expected_failure` notes, added or removed

Write a handoff prompt **only** when the context window is genuinely near its limit — not at
every stopping point. Below that, committing and keeping the docs current *is* the handoff, and
a prompt written early is tokens spent on something that will be stale before it is read. When
one is warranted, write it for a reader with no history at all: name the next piece of work, the
file to start in, and the tool to use, and make sure this file and `README.md` are accurate
first, since the prompt's job is only to point at them.

The one exception is a half-finished refactor: finish or revert it first. A non-compiling tree
cannot be handed off at all, and a half-threaded type parameter is invisible to every artifact
above.

## When you hit a design decision the prompts do not make

This will happen, repeatedly. The twenty prompt files specify *what* to build and the principles
below constrain *how*, but neither answers every question that comes up while building — and some of
the questions that come up are genuinely open, with two or three defensible answers and no fact in
the repository that picks between them.

**Never stall on one.** An agent that stops to ask and produces nothing has spent a session
achieving less than one that picked the obvious option and said so. The work is the deliverable.

Sort the question first, because the two kinds want opposite handling:

**Derivable — just decide, and do not ask.** The prompt files, the existing code, or the principles
below already answer it, possibly after ten minutes of reading. Most questions are this. "Which
crate does this type live in?" is answered by *a thing lives with the code that consumes it*. "Should
I approximate this hardware behaviour?" is answered by *do not approximate a behaviour you have not
modelled*. Asking about these wastes a round trip and signals the reading was not done.

**Independent and unscoped — decide, keep going, and surface it.** Several answers are defensible,
nothing written picks between them, and the choice changes what gets built or what a user ends up
with. Take the best course of action *and* raise it. Do not wait for a reply before continuing:
finish everything that does not depend on the answer, state the assumption you proceeded under, and
make it easy to reverse.

### What makes a decision worth raising

Not difficulty — **blast radius and reversibility**. A hard call that one commit can undo is yours to
make. An easy call that is expensive to walk back is worth thirty seconds of the user's attention:

- it changes an **on-disk or on-the-wire format** — the save-state container, the library schema, the
  config file, the release archive layout. Anything a user's data has to migrate through.
- it **adds a dependency**, changes the licence set, or opens a network socket.
- it **trades away a stated constraint**. Prompt 15 asks for zero measurable debugger overhead; the
  recorder costs 1.7–4.5% and was kept anyway. That is a real trade someone else might make
  differently, and it was raised as one rather than reported as compliance.
- it **picks between named tools** where the prompt named one and you want another — `release.yml`
  is hand-written where prompt 19 says `cargo-dist`.
- it **defers a whole feature**, or ships something visibly partial.
- it is **already flagged here as needing a decision first**. Check that the flag is still true
  before treating it as one: the GBA PSG item carried "blocked on where a shared register layer
  should live" for months, and on inspection the layer that mattered was already shared and the
  rest was per-system anyway. A stale blocker costs more than an open question, because nobody
  re-examines it.

### How to raise one

Concretely, or not at all. "How should I handle audio?" is unanswerable and wastes the exchange.
What works is: **the specific choice, two or three real options, the recommendation, and what
actually differs.** One or two sentences each. If the user does not reply, the recommendation is what
happened anyway, so the question costs nothing.

If the user reaffirms a direction you raised a concern about, that is the decision — say so once and
build the whole thing, rather than re-litigating it or quietly building a narrowed version.

### Record it either way

A decision that is not written down was not made, it was merely done. Both places, always:

- **In the code**, next to the thing it decided, saying what was chosen and *what was rejected and
  why*. `frontend-core::platform` explains why the frame rate is a table rather than a trait method;
  `core-common::debug` explains why the debugger gets `peek8` and not the bus. Those comments exist
  so nobody re-opens a settled question, and so anyone who wants to re-open it has the argument.
- **In the commit message**, which is where a reviewer looks for the reasoning behind a diff.

A rejected alternative is worth more than the chosen one. The chosen one is visible in the code.

## Hard constraints

These are not negotiable and not subject to "just for testing":

- **No commercial ROM**, ever, vendored or referenced by a fetch script pointing at an
  unauthorised source.
- **No copyrighted boot ROM or BIOS vendored.** The predecessor committed `public/gba_bios.bin`
  whose licensing status it simply assumed. Every system here runs without one and supports a
  user-supplied image.
- **No binary dependency, shared library, or `.pc` file vendored** into the repo, on any
  platform. `cargo xtask setup` prints the install command and exits non-zero instead.
- **No Tauri, Electron, or embedded webview.** Rendering is native `wgpu`; the core has zero
  UI-framework dependency, enforced by `cargo deny check bans`.
- Test ROMs are **fetched, never committed**. `testing/test-roms/` is gitignored.

## Principles this codebase has settled on

These emerged from doing the work and are worth keeping.

### A thing lives with the code that consumes it

Applied repeatedly, and each time it removed a problem rather than moving one. `GbModel` is in
`system-gb` because the memory map branches on it. The CGB attribute decode is there because
the PPU reads it. `background_wins` is in `ppu-tile2d` because the compositor applies it. The
CGB register blocks are in `system-gb::cgb` because the *bus* serves them, and `system-gbc`
re-exports rather than defining.

The alternative that keeps suggesting itself — a trait in the lower crate for the upper one to
implement — was considered and rejected for the CGB: one implementor, its shape dictated
entirely by that implementor, and dynamic dispatch in the I/O path bought nothing but a file
location. An abstraction whose only purpose is to satisfy a crate boundary is not an
abstraction.

### Parameterise rather than fork

A Game Boy Color is not a second machine; it is a Game Boy with more banks, a second palette
path, and a faster clock. `GbSystem::with_model` takes a model and the components branch on it,
so there is one frame loop, one save-state format, and one place a timing fix has to land.
Expect the same to apply to the DS's two 2D engines.

### Two machines' test suites can expect opposite things

The DMG and CGB sound suites disagree on three APU rules. "Fixing" one silently regresses the
other. When suites conflict, gate the behaviour on the model — never pick a side. Run both.

### Build tested units first, assemble last

The GBA was built as thirteen independent modules — memory map, interrupts, timers, DMA, video
timing, bitmap modes, backgrounds, sprites, affine, direct sound, wait states, compositor —
each complete with its own tests before anything was wired together. That order is deliberate:
a bug in a unit is found by its own test in seconds, while the same bug inside an assembled
machine is found by staring at a wrong picture.

### Keep the indexed form until the last moment

`ScanlineBuffer` holds palette *indices* until a line is complete, which is what let one
renderer produce both a monochrome and a colour picture with no duplicated fetch logic. Resolve
to RGBA as late as possible.

### A UI panel returns what the user asked for; it does not do it

The chrome panels are handed a borrowed `ChromeState` and return `UiAction`s. They have no access
to the session, the library, the window, or the filesystem — not by convention, by what they were
given. `app.rs` interprets every action in one `match`, which is also the complete list of side
effects the application has.

This was the third attempt at the shape. Passing `&mut App` to each panel works and is what most
egui applications do; it also means a settings checkbox *can* flush save RAM, and once one does, the
file is a God Component again regardless of how many files it is split across. The action enum is
what makes that unrepresentable rather than merely discouraged.

### Say what is not done

Status sections, `expected_failure` notes, and README rows are load-bearing. A tracked failure
carries the *rule that is broken*, quoted, not the word "fails". An unvalidated framebuffer is
reported as unvalidated, never as a pass — the harness asserts on an unexpected pass so a stale
marker cannot survive.

### Do not approximate a behaviour you have not modelled

Repeatedly the right move was to leave something *visibly* undone rather than approximate it.
An affine layer drawn as a text layer, or an affine sprite drawn untransformed, puts a picture
on screen that is wrong in a way that looks deliberate — much harder to notice than a gap. Each
one is skipped, with a test asserting the backdrop shows through and a comment saying why.

## Diagnostics by symptom

| Symptom | First place to look | Invariant |
|---|---|---|
| GB timing tests disagree | [SM83 execution](crates/cpu-sm83/src/exec.rs) and [GB timing](crates/system-gb/src/timing.rs) | Tick before the transfer and drain due events. Test both models. |
| Sound test appears stuck | [Harness](testing/harness/src/lib.rs) | Blargg sound results use cartridge RAM at `$A000`. Serial alone misses them. |
| GBA runs at full speed but appears frozen | [System stepping](crates/system-gba/src/system.rs) | Charge each access once at the requested width. Verify instructions per frame and both SWI encodings. |
| One IRQ fires, then execution wanders | [BIOS handling](crates/system-gba/src/bios.rs) | Restore CPSR and the interrupted PC through the IRQ epilogue. A wait checks BIOS flags after the handler. |
| A layer disappears behind a window | [Shared composition](crates/ppu-tile2d/src/compositor.rs) | Reject masked candidates before resolving priority. Test with two layers and a distinct backdrop. |
| DS boot hangs | [Dual-core stepping](crates/system-nds/src/system.rs) and [diagnostics](crates/system-nds/src/diagnostics.rs) | Check both PCs, IPC state, timing debt and interrupt masks. A running peer can rewrite memory. |
| Rewind records while disabled | [Session worker](crates/frontend-core/src/emulation.rs) | Absence of the buffer disables recording. A zero-capacity constructor still allocates one slot. |
| Dashboard or debugger reads zero | [Debugger contract](crates/core-common/src/debug.rs) | Avoid side effects and inspect decoded fields for write-only registers. |

### Reproduce before editing

```sh
cargo run -p frontend-headless -- run testing/test-roms/gb/dmg-acid2.gb --frames 60 --save-frame frame.png
cargo run -p frontend-native -- --data-dir ./alpha-test path/to/game.gba
TRACE_ROM=/absolute/path/to/test.gba cargo test -p system-gba --release -- --ignored --nocapture dump_state
```

For a GBA stall use `trace_stall` in place of `dump_state`. For DS inspect `cores_dump` and `graphics_dump`. For CGB inspect `cgb_acid2_attribute_dump`. Avoid committing test outputs or game data.

## Current engineering priorities

- **GB and CGB.** Preserve the two acid2 references. Separate combined CPU-suite STOP behavior from individual instruction coverage. Investigate wave RAM access at t-cycle resolution and changes partway through a scanline.
- **GBA.** Reproduce the Flash and SRAM failures in the [corpus](testing/corpus/src/lib.rs). EEPROM and the cartridge clock remain open. Keep DMA inside the running clock budget.
- **DS.** Expand the test corpus before extrapolating from homebrew and one retail boot. Preserve the deferred save-chip selection for ambiguous transactions. The debugger currently exposes ARM9.
- **Desktop.** Keep unit and session tests separate from hands-on checks. Earlier macOS runs exercised import, window playback and library persistence. Recheck quick slots, rewind, HUD and key capture in a real window before claiming manual verification.

### Performance checks

Measure active loops separately from idle scenes. The DS shortcut requires two stationary cores, no armed watchpoint and no pending wake event. Always advance devices and compare saved state with normal execution. Retain byte-accurate floating-bus behavior at GBA ROM boundaries. Preserve per-pixel depth and transparency when optimizing flat shading.

### Historical debugging notes

The [previous engineering log](https://github.com/crispiest0210/Alpha-Emulator/blob/05e0ad12916cd65e03fd4d145df05d5217832ff1/AGENTS.md#gotchas-that-cost-real-time) records past failures, rejected designs and individual rendering investigations. Use the current source and tests to determine whether an issue remains open.

## Commands

```sh
cargo xtask setup
cargo xtask lint
cargo test --workspace
cargo xtask fetch-test-roms
cargo xtask test --accuracy
cargo xtask bench --quick --filter nds/
cargo doc --workspace --no-deps --document-private-items
```

Use the [review checklist](CONTRIBUTING.md#pull-requests) and update every affected status claim before committing.
