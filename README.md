# MIPS Simulation — a 4-bit MIPS-style processor in Logisim

A coursework-style team project that builds the main pieces of a small MIPS-like CPU
as Logisim circuits: register file, ALU, data memory, control unit and instruction
fetch. Data paths are 4 bits wide and instructions are 16 bits.

> **Status:** components built and individually testable; the full datapath is not yet
> wired together in one top-level circuit, and the instruction ROM is empty.
> See [Limitations](#limitations).

---

## Contents

| File | What it is |
|---|---|
| `mips_sim.circ` | The whole project: one Logisim 2.7.1 file with five sub-circuits |

## Opening it

1. Install **Logisim 2.7.1** (or Logisim-evolution, which can import 2.7.x files).
2. *File → Open* → `mips_sim.circ`.
3. Pick a sub-circuit from the explorer pane on the left. The file opens on **Register**.
4. Use the Poke tool to set input pins and *Simulate → Tick Once* (Ctrl+T) to step the clock.

## Architecture

```
 ┌──────────────┐  opcode   ┌───────────┐
 │ Instruction  │──────────▶│  Control  │──▶ RegDst, ALUSrc, MemToReg, RegWrite,
 │ PC + ROM     │           │  (ROM)    │    MemRead, MemWrite, beq, bneq, Jump, ALUOp
 └──────┬───────┘           └───────────┘
        │ fields
        ▼
 ┌──────────────┐  A, B     ┌───────────┐  address  ┌──────────────┐
 │ Register     │──────────▶│    ALU    │──────────▶│ Data_Memory  │
 │ file         │◀──────────│           │           │ 16 × 4-bit   │
 └──────────────┘ write-back└───────────┘           └──────────────┘
```

*The arrows show the intended single-cycle datapath; in the current file each block is
a separate sub-circuit (see Limitations).*

### Instruction format (16 bits)

| Bits | 15–12 | 11–8 | 7–4 | 3–0 |
|---|---|---|---|---|
| Field | opcode | field | field | field |

The Instruction circuit also exposes an 8-bit **Jump Address** taken from the
instruction word.

### Sub-circuits

**Instruction** — 8-bit program counter (register `PC`, falling-edge clock) addressing a
256 × 16-bit instruction ROM. A splitter breaks each instruction into the opcode, the
three 4-bit fields and the jump address. Pins: `Clock`, `Reset`, `PC Write` / `PC Read`.

**Register** — the register file. Six 4-bit registers (`$t0`–`$t4`, `$sp`) plus a
hard-wired `$zero`. Two 8:1 multiplexers drive the read ports, and a 1:8 demultiplexer
gated by `RegWrite` routes the write enable to the destination register.

| Inputs | Outputs |
|---|---|
| `SrcReg1`, `SrcReg2`, `DstReg1`, `WriteData`, `RegWrite`, `CLK`, `CLR` | `ReadData1`, `ReadData2`, a 20-bit debug bus showing the register contents |

**Arithmetic Logic Unit** — two 4-bit inputs `A`, `B`, a 3-bit `ALU_op`, a 4-bit `Output`
and a `Zero_Flag` (4-input NOR of the result, used for branches). Shifts use the low two
bits of `B` as the shift amount.

| `ALU_op` | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Operation | A + B | A − B | A AND B | A OR B | A NOR B | A << B | A >> B (logical) | 0 |

**Data_Memory** — a 16-word × 4-bit RAM with separate data-in (`Input`) and data-out
(`Data_Read`) buses, controlled by `MemRead`, `MemWrite`, `CLK` and `CLR`.

**Control** — a 16 × 12-bit ROM indexed by the 4-bit opcode. Each word is split into the
control signals below. Bits 0–2 form `ALUOp`; bits 3–11 are, in order, `Jump`, `bneq`,
`beq`, `MemWrite`, `MemRead`, `RegWrite`, `MemToReg`, `ALUSrc`, `RegDst`.

### Control table (decoded from the ROM contents)

The ROM does not name instructions. The "likely instruction" column is an
interpretation of each signal pattern, not something stored in the file.

| Opcode | ROM word | ALU op | Signals set | Likely instruction |
|---|---|---|---|---|
| 0 | `500` | ADD | RegWrite, ALUSrc | add immediate |
| 1 | `505` | SLL | RegWrite, ALUSrc | shift left |
| 2 | `021` | SUB | beq | branch if equal |
| 3 | `503` | OR | RegWrite, ALUSrc | OR immediate |
| 4 | `902` | AND | RegWrite, RegDst | AND (register) |
| 5 | `904` | NOR | RegWrite, RegDst | NOR (register) |
| 6 | `780` | ADD | MemRead, RegWrite, MemToReg, ALUSrc | load word |
| 7 | `640` | ADD | MemWrite, MemToReg, ALUSrc | store word |
| 8 | `501` | SUB | RegWrite, ALUSrc | subtract immediate |
| 9 | `901` | SUB | RegWrite, RegDst | subtract (register) |
| 10 | `506` | SRL | RegWrite, ALUSrc | shift right |
| 11 | `011` | SUB | bneq | branch if not equal |
| 12 | `903` | OR | RegWrite, RegDst | OR (register) |
| 13 | `008` | ADD | Jump | jump |
| 14 | `900` | ADD | RegWrite, RegDst | add (register) |
| 15 | `502` | AND | RegWrite, ALUSrc | AND immediate |

## Limitations

- **No top-level datapath.** The five blocks are separate sub-circuits; nothing yet
  connects the PC, control, register file, ALU and memory into one runnable CPU.
- **Empty program.** The instruction ROM contains only zeros, so there is no sample
  program to run.
- **No assembler.** An `assembler.py` was added and then removed in the commit history.
- **Register select width.** The register pins are 4 bits wide but only 3 bits are used
  to select among the 8 mux inputs.
- **Small address spaces:** 16 words of data memory, 256 instruction slots.

## Possible next steps

1. Add a `Datapath` sub-circuit that instantiates the five blocks and wires them,
   including the PC+1 / branch / jump next-PC logic.
2. Load a short test program into the instruction ROM and document its expected
   register values.
3. Restore or rewrite the assembler so programs can be written as text.
4. Add a screenshot of each sub-circuit to this README.

## Team

A group project. Contributions as recorded in the commit history:

- **Fatima Sad Sudipta** ([@fssudipta](https://github.com/fssudipta)) — register file,
  ALU and data memory
- **Fahim Ahmed** — circuit file update (Feb 2026)
- **chikara9099** — control unit fixes and the instruction-fetch circuit
- **Lebu-2k** — assembler (later removed)

## Built with

Logisim 2.7.1 — Wiring, Gates, Plexers, Arithmetic, Memory and I/O libraries.
