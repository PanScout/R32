# R32 — RV32I RISC-V Core

A compact, standards-clean RV32I core in SystemVerilog. The architecture is a modified Harvard design: distinct instruction and data paths for throughput, while sharing a single, flat memory map. The core is a straightforward, non-pipelined 4-stage state machine — FETCH / DECODE / READ / EXECUTE — that's easy to reason about and extend. It synthesizes cleanly for Gowin GW5A FPGAs and has been verified end-to-end in hardware; timing analysis reports ~277 MHz fMAX.

<p align="center">
  <img src=".images/syn.png" alt="Synthesis results for the RV32I core (Gowin GW5A)" title="Synthesis results (GW5A)" />
  <br/>
  <em>Figure 1 — Synthesis summary</em>
</p>

<p align="center">
  <img src=".images/timing.png" alt="Static timing analysis for the RV32I core showing ~271 MHz fMAX" title="Timing analysis (~271 MHz fMAX)" />
  <br/>
  <em>Figure 2 — Timing analysis</em>
</p>

## Architecture

```
                    ┌─────────────────────────────────────────────┐
                    │                   R32 Core                  │
                    │                                             │
                    │  ┌──────────────┐    ┌───────────────────┐  │
                    │  │   Program    │    │   Control Unit     │  │
                    │  │   Counter    │◄───┤   (5-state FSM)   │  │
                    │  └──────────────┘    └─────┬───────┬─────┘  │
                    │                           │       │         │
                    │  ┌──────────────┐    ┌────┴──┐ ┌──┴──────┐ │
                    │  │     ALU      │◄───┤       │ │ Register │ │
                    │  │  (10 ops)    │───►│       │ │   File   │ │
                    │  └──────────────┘    └───────┘ │ (32x32)  │ │
                    │                                └──────────┘ │
                    └──────────┬───────────────────┬──────────────┘
                               │                   │
                          Instruction          Data Bus
                            Bus                (R/W)
                               │                   │
                    ┌──────────┴───────────────────┴──────────────┐
                    │                 ROM_RAM                      │
                    │     ROM (512 words)  │  RAM (1024 words)     │
                    │     0x000 – 0x7FF    │  0x800 – 0xFFF        │
                    └─────────────────────────────────────────────┘
```

The core uses a 5-state FSM in the control unit: **IDLE** -> **FETCH** -> **DECODE** -> **READ** -> **EXECUTE**, with an **ERROR** state for illegal instructions. Each instruction takes 4 clock cycles (FETCH through EXECUTE) to complete.

## ISA Support

Full RV32I base integer instruction set:

| Type | Instructions |
|------|-------------|
| **R-type** | ADD, SUB, AND, OR, XOR, SLL, SRL, SRA, SLT, SLTU |
| **I-type (arithmetic)** | ADDI, ANDI, ORI, XORI, SLTI, SLTIU, SLLI, SRLI, SRAI |
| **I-type (load)** | LB, LH, LW, LBU, LHU |
| **S-type** | SB, SH, SW |
| **B-type** | BEQ, BNE, BLT, BGE, BLTU, BGEU |
| **J-type** | JAL |
| **I-type (jump)** | JALR |
| **U-type** | LUI, AUIPC |

## Project Structure

```
R32/
├── src/                        RTL source files (SystemVerilog)
│   ├── R32.sv                  CPU top-level (control unit + ALU + PC + register file)
│   ├── control_unit.sv         FSM instruction decoder and controller
│   ├── ALU.sv                  10-operation combinational ALU
│   ├── program_counter.sv      PC with branch/jump/sequential support
│   ├── register_file.sv        32x32-bit register file (x0 hardwired to 0)
│   ├── ROM_RAM.sv              Instruction ROM (512w) + Data RAM (1024w)
│   ├── SoC.sv                  System-on-Chip wrapper (R32 + memory)
│   ├── board.sv                FPGA top-level with clock divider and display
│   └── dual_hex.sv             Dual 7-segment hex display controller
├── tb/                         Verilog testbenches
│   └── tb.sv                   SoC simulation testbench
├── tests/                      Python cocotb test suite
│   ├── test_soc.py             Comprehensive ISA verification tests
│   └── _runner.py              Cocotb/Verilator runner utility
├── hex/                        Pre-compiled instruction ROM images
│   ├── FIB.HEX                 Fibonacci program
│   ├── ROM_ALL.hex             Combined test programs
│   └── ...                     Per-instruction-type test programs
├── .images/                    Synthesis and timing screenshots
├── Makefile                    Build orchestration (Verilator + cocotb)
└── requirements.txt            Python dependencies
```

## Key Components

### R32.sv — CPU Core
Top-level module that wires together the control unit, ALU, program counter, and register file. Exposes instruction bus and data bus interfaces for connection to memory.

### control_unit.sv — FSM Decoder
The largest module (~690 lines). Implements full RV32I instruction decoding across the FSM stages: parses opcodes, extracts immediates (with sign extension), routes ALU operands, handles load/store byte strobes, and drives branch/jump control signals. Includes an error state for illegal instructions.

### ALU.sv — Arithmetic Logic Unit
Combinational 32-bit ALU with 10 operations (ADD, SUB, XOR, OR, AND, SLL, SRL, SRA, SLT, SLTU). Uses DSP pragmas for synthesis optimization on add/subtract paths.

### ROM_RAM.sv — Unified Memory
Combined ROM and RAM in a single module with a flat address space. ROM is preloaded from a hex file at time zero. RAM supports byte-granular writes via 4-bit write strobes.

## Building and Simulation

### Prerequisites

- [Verilator](https://verilator.org/) (SystemVerilog simulator)
- Python 3 with pip (for cocotb tests)

### Verilator Testbench

```bash
make                        # Build and run the SoC testbench
make TB=tb DUMP=vcd         # Run with VCD waveform output
make TIMING=1               # Enable #delay modeling
make clean                  # Remove build artifacts
```

### Cocotb Test Suite

The Python-based test suite provides comprehensive ISA verification without depending on hex files — instructions are encoded directly in Python.

```bash
make pytest                 # Run all cocotb tests
make py FILE=tests/test_soc.py  # Run a specific test file
```

**Test cases:**
- `test_smoke_arithmetic_store` — ADD, SUB, SW basic operations
- `test_load_store_widths_and_sign` — LB/LBU/LH/LHU/LW with sign/zero extension
- `test_branches` — BEQ conditional flow with JAL
- `test_jal_and_jalr` — Jump-and-link return address verification
- `test_illegal_instruction_sets_error` — Error flag assertion on invalid opcodes

### Waveform Viewing

Simulation dumps waveforms in FST format (default) or VCD. Open with GTKWave or any compatible viewer:

```bash
gtkwave build/waves/tb.fst
```

## Synthesis

Targets Gowin GW5A FPGAs. The design synthesizes cleanly with the Gowin EDA toolchain. Static timing analysis reports a peak frequency of ~271–277 MHz fMAX.
