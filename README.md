# x86-64 RTL

Placeholder repository for the x86-64 RTL project. RTL sources will be added later.

## Features

- Clean-room superscalar out-of-order x86-64 CPU microarchitecture in SystemVerilog, targeting 64-bit single-core and multicore SMP configurations.
- Speculative out-of-order pipeline with frontend fetch/decode, instruction queue, register renaming, RAT/RRF, reservation stations, ROB, dispatch/issue, writeback, retirement, and precise exceptions.
- Clean-room microcode subsystem: open-source assembler and unified source language emitting XLAT1/XLAT4/MSROM/CROM/mathematical FPROM images with zero dependency on vendor ROMs; symbolic encoding and <0.75 ULP transcendental verification.
- 64-bit long-mode system support: 64-bit integer ALU/shift/address generation, CR/DR/MSR register file, SYSCALL/SYSRET, 4/5-level paging with LA57, PCID/CR3, TLB/PWC, MTRR/PAT, IDT/TSS/IST, interrupt/exception delivery, xAPIC/MSI, IRETQ, debug breakpoints/single-step, and 64-bit stack/branch/atomic operations.
- Wide ISA coverage in modular RTL seeds: x87 floating point, SSE/SSE2/SSE3/SSSE3/SSE4.1/SSE4.2, AVX/AVX2, AVX-512, AVX10, FMA/BMI/ADX, AES/SHA/GFNI/VNNI/BF16, APX, AMX, ACE v1/v2, FP128, and related vector/crypto/string/bit/atomic extensions.
- Memory hierarchy blocks: non-blocking caches (L1I/L1D, L2), MOB/load-store buffers, AGU address checking, bus/EBL/BBL/AXI interfaces, and cache-coherency hooks.
- Parameterized modules with CPUID/OSXSAVE feature bits kept at 0 until full core/microcode integration and verification.
- Verification-first flow: Verilator module-level context-wrapper seeds (directed checks, gating checks, 200k random/context cycles), strict lint profiles, microcode unit/ULP tests, full-core VCS smoke/system-instruction suites, and QEMU retirement-trace diff tooling.

## Status

This repository currently contains only this README placeholder. RTL sources and verification collateral will be published in future updates.
