# CHIP-8 CPU Emulator (Rust)

A partial **CHIP-8 emulator core** written in Rust, implementing the CPU's fetch-decode-execute loop.

## What it does

- Emulates the CHIP-8 CPU: 16 8-bit registers, 4 KB memory, call stack with push/pop, program counter
- Decodes 16-bit opcodes and executes: `CALL`/`RET`, register `ADD` with overflow flag, and `EXIT`
- Demonstrates Rust fundamentals (ownership, slicing, integer overflow handling) applied to low-level emulation

## Tech Stack

`Rust (edition 2024)` — zero dependencies

## How to run

```bash
cargo run
# prints: 5 + (10 * 2) + (10 * 2) = 45
```
