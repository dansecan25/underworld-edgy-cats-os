# Underworld Edgy Cats OS

A learning project: one kernel, written mostly in Rust, that runs a mobile OS on a retired
Samsung Galaxy S22 Ultra and, later, a desktop OS on PCs (x86_64) and possibly Macs.

The name is a working title. Underworld Edgy Cats is the organization behind my projects.

## Status

Planning. The phone roadmap and the decisions made so far are in
[s22-ultra-os-plan.md](s22-ultra-os-plan.md).

## Design in short

- **One monolithic kernel** shared by every target, with architecture code (`aarch64`,
  `x86_64`) and board code kept apart.
- **Rust** (`no_std`) for the kernel, assembly only where the hardware requires it.
- **Devicetree** for hardware discovery on ARM, **ACPI** on PC.
- Boots through QEMU first, then U-Boot on the phone; on PC through my own BIOS boot sector
  and through UEFI.

## Repository layout

| Folder | Contents |
|---|---|
| `kernel/` | The shared kernel |
| `mobileOS/` | The phone userspace (UI, services) and phone boot packaging |
| `pcOS/` | The desktop userspace and PC boot media |

## References

Material I have read for this project, besides AI assistance.

### Writing an OS in Rust
- [Writing an OS in Rust](https://os.phil-opp.com/) by Philipp Oppermann: a step-by-step
  x86_64 kernel in Rust.

### Booting a PC
- [Rolling Your Own Bootloader](https://wiki.osdev.org/Rolling_Your_Own_Bootloader) (OSDev wiki):
  what a bootloader has to do, from the BIOS boot sector to handing over to the kernel.
- [Setting Up Long Mode](https://wiki.osdev.org/Setting_Up_Long_Mode) (OSDev wiki): switching
  an x86 CPU from real or protected mode into 64-bit long mode.

### Hardware description
- [Devicetree Specification](https://www.devicetree.org/specifications/): the format the
  bootloader uses to tell the kernel which hardware exists on ARM boards and phones.

### UART
- [ARM PrimeCell UART (PL011) Technical Reference Manual: Test Data Register, UARTTDR](https://support.arm.com/documentation/ddi0183/g/programmers-model-for-test/test-register-descriptions/test-data-register--uarttdr):
  the UART that QEMU's `virt` machine emulates.

### QEMU
- [QEMU: The memory API](https://www.qemu.org/docs/master/devel/memory.html): how QEMU
  models memory regions and memory-mapped devices.
