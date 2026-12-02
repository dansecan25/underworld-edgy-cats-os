# Project: Custom OS on Samsung Galaxy S22 Ultra

## Context
- **Owner:** Daniel, a Computer Engineering student at ITCR (Costa Rica) specializing in computer architecture. He has experience with RISC-V, SystemVerilog/FPGA and Arch Linux.
- **Goal:** turn a retired S22 Ultra into a personal learning project covering the bootloader chain, kernel, mainline Linux and, eventually, a from-scratch ARM64 OS. He does not intend to use it as a normal Samsung phone again and accepts the risks.
- **Hardware condition:** the display has the "green line" defect but still works. The battery is degraded.
- **Development machines:** Ubuntu laptop (primary) and macOS. **No Windows**, so Windows Odin is not an option.

## Device info
- **Model:** `SM-S908E` (international Snapdragon variant)
- **SoC:** Qualcomm Snapdragon 8 Gen 1 (**SM8450**)
- **Codename:** **b0q**
- Firmware version / CSC: **TODO** (Settings → About phone → Software information)
- OEM unlock option: ✅ available
- Bootloader unlocked: ⬜
- Magisk root: ⬜

## Key fact
The **Galaxy S22 (r0q, SM8450)** already has initial support in mainline Linux: `arch/arm64/boot/dts/qcom/sm8450-samsung-r0q.dts`, which runs SimpleFB + USB (applied by Bjorn Andersson in 2025).
The S908E is the same SoC, so the plan is to port that DTS to a new `sm8450-samsung-b0q.dts`. That work could be submitted upstream.

## Project decisions (2026-12-01)
Full log with reasons: `.claude/skills/os-mentor/decisions.md`.
- **One kernel** for phone and PC (`arch/aarch64`, `arch/x86_64`, a platform layer per board). The mobile OS and the PC OS are different userspaces (UI, services) on top of it.
- **Language:** Rust (`no_std`) for the kernel, assembly only where required (boot entry, exception vectors, context switch, BIOS boot sector).
- **Kernel architecture:** monolithic, with clean internal boundaries so a failing driver reports loudly and could later move to userspace.
- **Hardware discovery:** Devicetree on ARM (QEMU `virt`, S22), ACPI on PC.
- **Boot:** ARM loads through QEMU `-kernel` first, then U-Boot (UEFI) on the phone. PC: my own legacy BIOS boot sector, plus a UEFI path (own loader or Limine, still open).
- **Still open:** userspace ABI, license, OS name (Underworld Edgy Cats OS or HellScratchOS).

## Tooling (Linux/macOS, instead of Odin)
- **Heimdall:** use Grimler's fork (`git.sr.ht/~grimler/Heimdall`). Upstream Heimdall has trouble with recent Samsung devices.
- **odin4:** unofficial Linux build of Odin. Use it as a fallback if Heimdall cannot handle the S22's protocol.
- **Stock firmware:** `samloader` or `bifrost` (cross-platform) to download the exact firmware for SM-S908E plus the correct CSC.
- **Other tools:** `adb`, Magisk (APK), `dtc` (device-tree-compiler), `lz4` and `tar` for unpacking firmware (`AP_*.tar.md5` → `boot.img.lz4`, `vbmeta.img.lz4`, etc.), `mkbootimg`, `pmbootstrap`.
- **Recommended hardware:** a USB-serial adapter (CP2102/CH340) and a reliable USB-C data cable.
- ⚠️ **Before doing anything destructive**, confirm that Heimdall or odin4 detects the phone in Download mode (`heimdall detect` / `heimdall print-pit`). That is the recovery path.

## Phased roadmap

### Phase 0: Preparation
- [x] Confirm exact model (SM-S908E)
- [ ] Note the firmware version and CSC
- [ ] Download the full stock firmware for that model/CSC and keep copies on the laptop and the server
- [ ] Build or install Grimler's Heimdall fork (or odin4) on Ubuntu and confirm it sees the device in Download mode
- [ ] While still on Android, enable "Protect battery" (85% cap) and watch for battery swelling

### Phase 1: Unlock and root
Source of truth for the Magisk part: the official guide (topjohnwu.github.io/Magisk/install.html, section "Samsung"). Read it whole before starting; it changes between versions.

Before:
- [ ] Phase 0 complete: firmware for my exact version/CSC downloaded and copied to two places, Heimdall or odin4 sees the phone in Download mode
- [ ] Battery above 60% and the phone on a cable that is known to carry data
- [ ] Remove the Google and Samsung accounts from the phone (avoids Factory Reset Protection locking me out after the wipe)
- [ ] Understand that unlocking blows the Knox eFuse **permanently** (Samsung Pay, Secure Folder, Samsung Health data gone forever)

Unlock (**wipes all data**):
- [ ] Settings → About phone → Software information → tap "Build number" 7 times; Developer options → enable "OEM unlocking" (needs internet)
- [ ] Power off; hold Vol+ and Vol− and plug in the USB cable → Download mode warning screen
- [ ] Long-press Vol+ to enter "Device unlock mode", confirm with Vol+ → the phone wipes and reboots
- [ ] Go through setup quickly (no accounts), connect to the internet, enable Developer options again and check "OEM unlocking" shows the bootloader as unlocked

Root:
- [ ] Unpack the AP file on the laptop and check whether it contains `init_boot.img.lz4` (patch that) or only `boot.img.lz4` (patch `boot.img`); write down which in the log
- [ ] Install the Magisk APK **only from the official GitHub releases** (github.com/topjohnwu/Magisk)
- [ ] Copy the whole `AP_*.tar.md5` to the phone (`adb push`), then Magisk → Install → "Select and Patch a File" → choose the AP file
- [ ] Copy the result back with `adb pull` (not MTP: Magisk warns that MTP can corrupt large files)
- [ ] Flash it:
  - with **odin4**: patched AP + BL + CP + **CSC** (not HOME_CSC, the first install needs a wipe)
  - with **Heimdall**: extract `boot.img` (or `init_boot.img`) and `vbmeta.img` from the patched tar, take the partition names from the PIT, and flash only those partitions
- [ ] If the phone boots into stock recovery first, do a factory reset there, then reboot
- [ ] Open the Magisk app; let it finish its "additional setup" and reboot
- [ ] Check: Magisk shows an installed version; `adb shell su -c id` prints `uid=0(root)`
- [ ] Log every command and result (`docs/log/` or equivalent)

### Phase 2: Backups (CRITICAL, do this right after root, before anything else)
- [ ] List the partitions: `adb shell su -c 'ls -l /dev/block/by-name/'` and save the output
- [ ] Back up `efs`, `sec_efs` and `persist` (IMEI, sensor calibration, WiFi/BT data) with `dd` as root, streamed straight to the laptop, e.g. `adb exec-out su -c 'dd if=/dev/block/by-name/efs' > efs.img`
- [ ] Ideally back up **every** partition under `/dev/block/by-name/` except `userdata`
- [ ] Record a `sha256sum` of each image and copy everything to the laptop **and** the server
- [ ] Save the PIT (`heimdall download-pit --output <file>.pit`)
- [ ] **Never commit the images or the PIT** (they contain IMEI and device-unique data). Keep them out of the repo or gitignored

### Phase 3: Hardware exploration (Android as a working reference)
- [ ] Capture the full `dmesg`, plus `/proc/cpuinfo`, `/proc/iomem` and `/proc/interrupts`
- [ ] Decompile the live device tree: `dtc -I fs /proc/device-tree -O dts > b0q-live.dts`
- [ ] Identify the display panel (DSI), touch controller, PMIC/charger, regulators and button GPIOs
- [ ] Inspect clocks, regulators and interconnects under `/sys/kernel/debug` if debugfs is available
- [ ] Document everything in a repo/log (useful as a portfolio and a possible thesis base)

### Phase 4: Build Samsung's kernel yourself
- [ ] Download the SM-S908E kernel source from the Samsung Open Source Release Center
- [ ] Build it with the matching clang/aarch64 toolchain, pack it into a `boot.img` with `mkbootimg`, and flash it
- [ ] Goal: understand the Android boot image format, AVB, and the Qualcomm boot chain (PBL → XBL → ABL → kernel)

### Phase 5: Mainline Linux + postmarketOS
- [ ] Clone mainline (or `linux-next`) and study `sm8450.dtsi` and `sm8450-samsung-r0q.dts`
- [ ] Create `sm8450-samsung-b0q.dts`. Start with SimpleFB (the framebuffer inherited from the bootloader) + USB.
- [ ] Get a shell over USB (serial gadget, or RNDIS + SSH)
- [ ] Integrate with `pmbootstrap` (postmarketOS) to get a working rootfs
- [ ] Evaluate lk2nd or U-Boot as a secondary bootloader chainloaded from ABL

### Phase 6: Enable hardware (each item is a mini-project or an upstream patch)
- [ ] UFS storage
- [ ] Buttons (gpio-keys, PMIC)
- [ ] DSI panel + backlight
- [ ] Touchscreen
- [ ] Battery / fuel gauge / charging
- [ ] WiFi, audio, etc. (advanced)

### Phase 7: Custom OS from scratch (ARM64, Rust)
Can run in parallel with Phases 0-6: QEMU needs no phone.
- [ ] Rust basics first (The Rust Book: ownership, traits, `unsafe`), then a `no_std` binary for `aarch64-unknown-none`
- [ ] Bare-metal kernel on **QEMU** (`qemu-system-aarch64 -M virt`) first
- [ ] Boot at EL1, set up exception vectors and a UART (PL011 on QEMU)
- [ ] MMU and page tables, a memory allocator, the GIC and the ARM generic timer
- [ ] A simple scheduler and syscalls
- [ ] Port it to the S22: chainload from lk2nd/U-Boot and reuse the framebuffer setup from Phase 5
- [ ] Compare design decisions with what was learned on RISC-V

### Later: PC target (x86_64)
- [ ] My own legacy BIOS boot sector (16-bit real mode → protected mode → long mode)
- [ ] UEFI boot path (own loader or Limine)
- [ ] `arch/x86_64` for the same kernel; ACPI for hardware discovery
- [ ] Desktop userspace (`pcOS/`); Intel Macs after that; Apple Silicon last

## Working rules
- Do nothing destructive until Phases 0 and 2 are complete
- Keep the phone connected to Ubuntu. Download mode (hold Vol− + Vol+ while plugging in USB) is the recovery path.
- Log every experiment: what was flashed, the exact command used, and the result

## Immediate next steps
1. Record the firmware version and CSC
2. Build Grimler's Heimdall fork on Ubuntu and test `heimdall detect` in Download mode
3. Download the matching SM-S908E stock firmware
