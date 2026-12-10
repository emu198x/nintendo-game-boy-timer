# nintendo-game-boy-timer

The Game Boy's DIV, TIMA, TMA and TAC timer block, part of its SM83
system-on-chip, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-nintendo-game-boy-timer`](https://github.com/emu198x/nintendo-game-boy-timer/tree/main/crates/emu198x-nintendo-game-boy-timer) | [crates.io](https://crates.io/crates/emu198x-nintendo-game-boy-timer) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Game Boy and Game Boy Color machines use it.

## What it models

The timer is a 16-bit free-running counter that ticks every T-cycle.

- **DIV (`$FF04`):** the high byte of the counter. A write resets the whole
  counter.
- **TIMA (`$FF05`):** an 8-bit counter that increments on the falling edge of
  the timer enable ANDed with one counter bit. TAC bits 1 to 0 pick the bit.
  The periods are 1024, 16, 64 and 256 T-cycles.
- **Overflow:** TIMA stays at `$00` for one M-cycle, then reloads from TMA.
  It latches a timer interrupt the machine consumes and ORs into `IF` bit 2.
  A TIMA write during the delay cancels the reload.
- **The falling-edge glitches:** a DIV write while the selected bit is high
  increments TIMA, and so does a TAC write that takes the combined signal
  from high to low.

The crate owns no bus. The machine ticks it, reads and writes the registers,
and consumes the overflow strobe. It is `no_std`.

It models the DMG timer. The source also offers a post-boot-ROM start state
with a chosen counter value. It does not distinguish chip revisions or the
Game Boy Color, and I have not checked whether any behave differently.

## Using it

```rust
use emu198x_nintendo_game_boy_timer::Timer;

let mut timer = Timer::new();
timer.write_tac(0b101); // enabled, 16 T-cycle period
for _ in 0..4 {
    timer.tick_m();
}
let tima = timer.read_tima();
let overflowed = timer.consume_overflow();
```

The [API documentation](https://docs.rs/emu198x-nintendo-game-boy-timer) is on
docs.rs.

## How it is checked

The tests are unit tests at the bottom of
[`src/lib.rs`](https://github.com/emu198x/nintendo-game-boy-timer/blob/main/crates/emu198x-nintendo-game-boy-timer/src/lib.rs).
They cover the counter and DIV, the four TIMA rates, the two falling-edge
glitches, the overflow and reload delay, and the M-cycle helper.

| Area | Checked against |
|---|---|
| Everything above | The tests name no source. |

No test compares the crate with a recording from a real Game Boy or with a
reference emulator.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Anintendo-game-boy-timer),
where this chip's issues carry the `chip:nintendo-game-boy-timer` label. This
list was last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **DIV and TIMA at double speed and across STOP.** An open issue asks for
  the DIV, TIMA and PPU clock behaviour to be verified in both directions of
  a speed switch, and around STOP entry and return. It records no fault, and
  says the full matrix has not been established.
  ([emu198x#132](https://github.com/emu198x/emu198x/issues/132))

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Game Boy model and revision, include the
program or register sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test from a suite such as mooneye's.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/nintendo-game-boy-timer/blob/main/crates/emu198x-nintendo-game-boy-timer/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
