# sinclair-ula-7k010e

The Sinclair 7K010E, the ULA of the ZX Spectrum 128K and +2, as a Rust crate
you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-sinclair-ula-7k010e`](https://github.com/emu198x/sinclair-ula-7k010e/tree/main/crates/emu198x-sinclair-ula-7k010e) | [crates.io](https://crates.io/crates/emu198x-sinclair-ula-7k010e) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The 128K and +2 use it.

## What it models

The crate implements the `Ula` trait from
[`emu198x-bus-sinclair-zx-spectrum`](https://crates.io/crates/emu198x-bus-sinclair-zx-spectrum)
over the shared video engine in
[`emu198x-sinclair-zx-spectrum-ula`](https://crates.io/crates/emu198x-sinclair-zx-spectrum-ula).
It adds the variant's own contention and port decoding.

- **Contention:** the 48K's contention model on the 128K's longer line and
  frame, with its own interrupt and contention phase.
- **Frame:** a 456-pixel line over 311 lines, and a 36 T-state interrupt pulse.
- **Grey +2:** the interrupt phase that comes one T-state earlier.
- **Port `$FE`:** the border, the speaker bit and the keyboard rows. With no
  tape signal, bit 6 reads back the speaker bit.
- **Video:** the screen fetch, the floating bus and snow. The Sinclair ULA
  ignores `/RFSH`, so a refresh in screen RAM can collide with a video fetch.

The machine ticks the ULA every half-cycle before the CPU and reads its pins
between ticks. There are no bus callbacks, as with every Emu198x chip. The ULA
renders palette indices; RGBA conversion is a separate stage.

It models one 7K010E and makes no distinction between chip revisions. I have
not checked whether any revision behaves differently. The +2A, +2B and +3 use a
different chip, the Amstrad 40077, which has its own crate.

## Using it

```rust
use emu198x_bus_sinclair_zx_spectrum::timing::{SCREEN_HEIGHT, SCREEN_WIDTH};
use emu198x_bus_sinclair_zx_spectrum::{MemoryBus, Ula};
use emu198x_sinclair_ula_7k010e::SinclairUla;

// The machine supplies the memory the ULA reads the screen from.
struct Ram(Vec<u8>);

impl MemoryBus for Ram {
    fn read(&self, addr: u16) -> u8 {
        self.0[usize::from(addr)]
    }
    fn write(&mut self, addr: u16, value: u8) {
        self.0[usize::from(addr)] = value;
    }
    fn is_contended(&self, addr: u16) -> bool {
        (0x4000..0x8000).contains(&addr)
    }
}

let memory = Ram(vec![0; 0x10000]);
let mut ula = SinclairUla::new();
let mut frame = vec![0u8; SCREEN_WIDTH * SCREEN_HEIGHT];

// One half-cycle: the CPU's address, MREQ, IORQ and RFSH pins as it left them.
ula.tick(&memory, 0x4000, false, false, false, &mut frame);
let cpu_runs = ula.cpu_clock_active();
```

The [API documentation](https://docs.rs/emu198x-sinclair-ula-7k010e) is on
docs.rs.

**Restoring saved state.** After restoring a `SinclairUla`, call
`reattach_config` to reinstall the 128K timing, or `reattach_plus2_config` for
the grey +2's interrupt phase. The shared engine panics if it renders without
timing attached.

Version 0.3 adopts shared ULA engine 0.3, whose serialized state adds the snow
fields (`snow_mode`, `snow_row`, `snow_was_armed`), so its positional layout
differs from 0.2. Version 0.2 preserved the video engine's pending fetches,
border output latch, VidEN and falling-edge phase and address, and its layout
differs from 0.1. Callers must version their enclosing save format and reject
older payloads before decoding, because the missing pipeline state cannot be
recovered exactly.

## How it is checked

Each row is a group of unit tests in the crate's
[source](https://github.com/emu198x/sinclair-ula-7k010e/blob/main/crates/emu198x-sinclair-ula-7k010e/src/lib.rs).
FUSE is an emulator, not a measurement of hardware. *Smith* is Chris Smith's
*The ZX Spectrum ULA*.

| Area | Checked against |
|---|---|
| Port contention rules | A code comment says FUSE's 128K model uses the same early and late port rules as its 48K. It points to a test in the `machine-sinclair-zx-spectrum-128k` repository for the independent score. I have not read that test |
| Port `$FE` bit 6 | Smith, chapter 24 p. 255 and chapter 20 table 20-2, as cited in a code comment; FUSE treats the 128K the same way |
| Snow: which fetch is hit | The test describes the mechanism as a refresh row in the fetch's own column. It cites no source |
| Frame size, interrupt pulse, grey +2 interrupt phase, floating bus, contention stalls | Expected values in the tests. The tests name no outside source |

No test here compares the crate with a recording from a real Spectrum. I found
none.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Asinclair-ula-7k010e),
where this chip's issues carry the `chip:sinclair-ula-7k010e` label. This list
was last checked against it on 10 December 2026.

- **A committed access does not suppress contention.** The shared engine has no
  `MREQT23` term, so a memory access that has already committed does not
  suppress contention that would otherwise fire. This crate carries an ignored
  test for it, `a_committed_access_suppresses_contention_that_would_otherwise_fire`.
  About 40 lines of this repository's test code are uncovered until it runs.
  ([emu198x#2658](https://github.com/emu198x/emu198x/issues/2658))

## Uncertainties

These are places where I don't know that the crate is right.

- **The EAR bias is assumed from the 6000 series.** Smith judges the 7000-series
  array likely to share the 6000 series' component values, so bit 6 follows
  the speaker bit as on an Issue 3 48K. That is his judgement, not a
  measurement of a 7K010E.

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Spectrum model and board issue, include the
program or sequence of port accesses, and say what real hardware does and how
you know: a manual page, a recording, or a test from a published suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/sinclair-ula-7k010e/blob/main/crates/emu198x-sinclair-ula-7k010e/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
