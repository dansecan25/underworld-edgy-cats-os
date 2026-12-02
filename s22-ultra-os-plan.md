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
- [ ] Unlock the bootloader from Download mode (**wipes all data**)
- [ ] Extract `boot.img` (or `init_boot.img`, depending on the Android version) from the AP firmware
- [ ] Patch it with Magisk on the phone and flash it with Heimdall/odin4
- [ ] Flash a `vbmeta` with verification disabled when needed

### Phase 2: Backups (CRITICAL, do this before wiping Android)
- [ ] Back up `efs`, `sec_efs` and `persist` (IMEI, sensor calibration, WiFi/BT data) with `dd` as root
- [ ] Ideally back up **every** partition under `/dev/block/by-name/` except `userdata`, and copy everything to the laptop or server
- [ ] Save the PIT (`heimdall download-pit`)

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

### Phase 7: Custom OS from scratch (ARM64)
- [ ] Bare-metal kernel on **QEMU** (`qemu-system-aarch64 -M virt`) first
- [ ] Boot at EL1, set up exception vectors and a UART (PL011 on QEMU)
- [ ] MMU and page tables, a memory allocator, the GIC and the ARM generic timer
- [ ] A simple scheduler and syscalls
- [ ] Port it to the S22: chainload from lk2nd/U-Boot and reuse the framebuffer setup from Phase 5
- [ ] Compare design decisions with what was learned on RISC-V

## Working rules
- Do nothing destructive until Phases 0 and 2 are complete
- Keep the phone connected to Ubuntu. Download mode (hold Vol− + Vol+ while plugging in USB) is the recovery path.
- Log every experiment: what was flashed, the exact command used, and the result

## Immediate next steps
1. Record the firmware version and CSC
2. Build Grimler's Heimdall fork on Ubuntu and test `heimdall detect` in Download mode
3. Download the matching SM-S908E stock firmware
