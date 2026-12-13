# TimeLock-V

An RV32IM 5-stage pipelined core written in SystemVerilog. It has plug-in branch predictors and a CSR-switchable **secure mode**.

> **Status:** early planning. No RTL yet.

## Research question

On a microcontroller-class RISC-V core:
- How much performance does branch prediction buy?
- How much timing information does it leak?
- What does it cost, in CPI and area, to close that leak *provably*?

## Planned scope

- **Core:** RV32I + M + Zicsr, 5 stages, forwarding and hazard detection, with an RVFI port.
- **Branch predictors:** static not-taken, bimodal (2-bit BHT + BTB) and gshare. You pick one at build time and can bypass it at runtime.
- **Secure mode** (`cpuctrl` CSR):
  - data-independent timing: branches take the same number of cycles whether taken or not, and multiply/divide have no early-out;
  - predictor bypass, and a fixed-latency predictor flush.
- **LeakBench-V:** timing-leakage tests with exact cycle counts.
  - T1: leftover predictor state leaks a victim's branch outcomes across domains.
  - T2: instruction latency depends on operand values.
- **Formal proof:** a SymbiYosys self-composition (2-safety) miter. It checks that in secure mode, timing doesn't depend on secret values.
- **Verification:**
  - cocotb unit tests;
  - Spike/Sail co-simulation;
  - RISC-V architectural tests (ACT4) and riscv-formal;
  - constrained-random programs, functional coverage, and MCY mutation scoring.
- **Evaluation:**
  - CPI and mispredictions per kilo-instruction on Embench IoT 2.0;
  - leakage metrics;
  - area and timing estimates from Yosys / OpenROAD on open PDKs. These are estimates, not silicon measurements.

## Non-goals

Caches, MMU, out-of-order execution, Linux boot, power and EM side channels.

## Toolchain (planned)

Verilator 5.05x, cocotb 2.x, Yosys / SymbiYosys / MCY, riscv-formal, Spike, Sail, riscv-gnu-toolchain. All are open source, and versions will be pinned in a container.
