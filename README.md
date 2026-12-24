# QROS Generator

Turns Atari 8-bit executables (**XEX / COM / OBX**) into **QROS / EMO** turbo tape images — `.cas` for emulators and tape emulators, `.wav` for recording onto a real cassette.

One Python file with a graphical interface.

<p align="center">
  <img src="qros-generator.png" width="80%" alt="QROS Generator">
</p>

## What it does

- **CAS and WAV.** The CAS output matches the byte layout of real QROS tapes, verified against reference recordings.
- **Manchester (biphase-L) WAV encoder** with a phase accumulator, so a non-integer samples-per-bit ratio (96000/6595 = 14.5565) never drifts across a whole tape. 44.1 / 48 / 96 / 192 kHz, adjustable amplitude, optional inverted polarity for recorders that flip the signal.
- **39 ms or 2 ms gaps** between blocks. The 2 ms tape is shorter; its file name ends in `_2ms`.
- **Verifies its own output.** Every CAS is decoded back to a payload and compared against the source; the WAV can be re-decoded too.
- **Checks foreign tapes.** "Skontrolovať CAS..." (check CAS) takes any QROS CAS — structure, block indexes, types, checksums. Inter-record gaps are reported, not enforced: other generators use other gaps (156 / 78 ms, say) and the loader reads them all; only a gap under 2 ms or over 5 s is an error.
- **Batch conversion** of many files at once.
- **Streamed WAV writing** — the recording is not held in memory, so a large XEX doesn't blow up RAM.

## Tape format

A QROS record is 132 bytes: a 2-byte block index, a type byte, 128 data bytes and an SIO checksum. It is the standard Atari cassette record with the two `$55` sync bytes replaced by the index.

| Type | Meaning |
|------|---------|
| `$FC` | complete data block (128 bytes) |
| `$FA` | partial block (last one, byte count in the final position) |
| `$FD` | header block — carries the 25-character program name at offset `$08` |
| `$FE` | end of file |

Inter-record gaps written:

| Tape | Before the first record | Between blocks |
|------|------|------|
| 39 ms | 1258 ms | 39 ms |
| 2 ms | 2080 ms | 2 ms, and 560 ms after a full block that ends an `INIT` segment |

Speeds on offer:

| Baud | |
|------|---|
| 6595 | empirical, verified with a PAL Atari (default) |
| 6617 / 6678 | exact POKEY divisor 127, PAL / NTSC |
| 9600 | standard value |
| 9535 / 9622 | exact POKEY divisor 86, PAL / NTSC |
| 9638 | exact POKEY divisor 85, PAL (QROS-COPY, EMKA) |

POKEY derives its rate as `baud = clock / (2 × (divisor + 7))`.

## Usage

```
python qros_generator-v0.8.py
```

Pick the input file, set the tape name (max 25 ATASCII characters), speed and gaps, and convert. The output is named after the input and the speed: `game.xex` becomes `game_6595.cas`, or `game_6595_2ms.cas` with 2 ms gaps.

## Requirements

**Python 3** with `tkinter`, nothing else.

## Credits

- **QROS system & software** — Ing. Matúš Žúbor
- **QROS hardware revival (2025)** — Aleister
- **QROS Generator** — W1K
- **Reference code** — Turgen System (baktra)
