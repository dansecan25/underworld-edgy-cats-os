# Decisions log

Status: `open` (under discussion), `leaning` (recommendation made, not confirmed), `decided`.
Only Daniel moves a decision to `decided`.

| # | Topic | Status | Current position |
|---|---|---|---|
| 1 | Kernel language | decided | Rust (`no_std`) for the kernel; assembly only for the small low-level parts (boot entry, exception vectors, context switch) and the BIOS boot sector. No C (2026-12-01) |
| 2 | Kernel architecture | decided | Monolithic, with clean internal boundaries so drivers fail loudly (logs, panics with context) and could later be moved out (2026-12-01) |
| 3 | Portability | decided | One kernel for phone and PC: `arch/aarch64`, `arch/x86_64`, a platform layer per board. Mobile and PC OSes are separate userspaces on top (2026-12-01) |
| 4 | Boot path | leaning | ARM: QEMU `-kernel` first, then U-Boot (UEFI) on the phone. PC: **his own legacy BIOS boot sector** (decided, learning goal) plus a UEFI path (own loader or Limine: open) (2026-12-01) |
| 5 | Hardware discovery | decided | Devicetree on ARM (QEMU virt, S22); ACPI on PC (2026-12-01) |
| 6 | Build, run and debug tooling | open | QEMU + GDB from day one; build tool depends on #1 |
| 7 | First milestone ("v0.1") | open | Proposal: boots on QEMU virt, prints over PL011 UART, takes exceptions and the timer interrupt |
| 8 | Userspace ABI (POSIX-like or own) | open | Defer until syscalls; decide before writing the first syscall |
| 9 | License | open | Own code: his choice (MIT/Apache-2.0 or GPL). Anything upstreamed to Linux follows Linux's license |
| 10 | Repository layout | open | He created `kernels/`, `mobileOS/`, `pcOS/` (2026-12-01). Proposed: rename `kernels/` to `kernel/` (one kernel); kernel holds arch + platform code; `mobileOS/` and `pcOS/` hold each OS's userspace, UI and boot packaging |
| 11 | OS name | open | Underworld Edgy Cats OS (working) vs HellScratchOS. His call |

## 1. Kernel language

Options:
- **Assembly** is required either way, but only for small pieces: boot entry, exception vector
  table, context switch, a few system-register accesses. Not a choice for the whole kernel.
- **C:** every reference (OSDev wiki, xv6, OSTEP, Linux, the phone DTS work in Phases 4-6) is C.
  Fewest moving parts for a first OS; memory bugs are his to find.
- **Rust (`no_std`):** memory safety outside `unsafe` blocks, strong tooling (`cargo`,
  `aarch64-unknown-none` and `x86_64-unknown-none` targets). Costs: learning Rust itself, plus
  kernel-specific friction (global mutable state, allocators, intrusive lists, `unsafe` at every
  hardware boundary). Good guides exist for both targets (rust-raspberrypi-OS-tutorials for
  AArch64, Philipp Oppermann's "Writing an OS in Rust" for x86_64).

Note: Phases 4-6 (Samsung and mainline Linux kernels) are C regardless, so he will practise C
kernel code there whatever is chosen for Phase 7.

He has written a few lines of Rust; strong in C, C++ and Python. Next step if confirmed: the Rust Book
(ownership, borrowing, traits, `unsafe`) before `no_std` work. Note for him: Rust is multi-paradigm,
closer to C++ (RAII, move semantics) than to a functional language, though it borrows ideas from ML.
