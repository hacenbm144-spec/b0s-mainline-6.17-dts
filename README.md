# b0s-mainline-dts

Device tree and kernel patch series for running **mainline Linux 6.17** on the
**Samsung Galaxy S22 Ultra** (Exynos 2200, board `b0s`, SM-S908B).

Samsung's S-Boot applies six EDTBO overlays to whatever device tree it is handed, and it only
accepts one that matches expectations documented nowhere. Getting any of them wrong either sends
the phone to **Download mode** or panics the kernel in `paging_init` with a message that does not
name the cause. This repository contains the device tree that passes, the S-Boot device-tree ABI
findings reverse-engineered to get there, and the kernel patch series that makes the rest of the
platform work.

---

## What is here

```
patches/
  SERIES                        apply order + target tree
  0002-phy-samsung-ufs-add-Exynos-2200-UFS-PHY.patch
  0003-scsi-ufs-exynos-add-Exynos-2200-variant.patch
  0004-phy-exynos5-usbdrd-make-Exynos-2200-USB-3-work.patch
  0005-soc-samsung-b0s-kexec-boot-PMIC-rail-restore-via-ACP.patch
  0006-phy-samsung-exynos2200-usbdp-clean-USBDP-combo-PHY.patch
  0007-arm64-dts-exynos2200-add-b0s-S22-Ultra-and-its-kexec.patch
  0008-b0s-take-USBDP-eUSB2-reset-ACPM-and-DPU-addresses.patch
  0009 ... 0017                 native boot, touch, keys, battery, temperatures
dtb/
  exynos2200-b0s.dts            2+2 cells, base board file
  exynos2200-b0s-kx.dts         2+2 cells, kexec payload
  exynos2200-b0s-native.dts     2+1 cells, booted directly by S-Boot
docs/
  DT-ABI-FINDINGS.md            the S-Boot device-tree requirements
  NATIVE-BOOT-NOTES.md          what S-Boot leaves behind, and how to handle it
```

## The patch series

| patch | what it does |
|---|---|
| **0002** | Exynos 2200 UFS PHY driver support |
| **0003** | Exynos 2200 variant in the UFS host driver |
| **0004** | make Exynos 2200 USB 3 work on the `exynos5-usbdrd` PHY |
| **0005** | restore PMIC rails across a kexec boot (ACP-M) |
| **0006** | clean up the Exynos 2200 USBDP combo PHY |
| **0007** | **device tree for the S22 Ultra** — the headline artifact |
| **0008** | USBDP/eUSB2 reset, ACPM and DPU addresses from the live device |
| **0009** | device tree for booting directly from S-Boot, without kexec |
| **0010** | native boot support: watchdogs, reboot target, PMIC rails, display trigger |
| **0011** | backport: battery health fix in the `max17042` driver (André Draszik) |
| **0012** | Exynos 2200 SPI support (256-byte FIFO) |
| **0013** | touch SPI and MAX77705 I2C buses in the device tree |
| **0014** | touchscreen driver (STM FTS over SPI) |
| **0015** | power and volume-down keys |
| **0016** | charger status, read-only |
| **0017** | CPU and SoC temperature zones |

0002-0008 are shaped for submission to the relevant subsystem lists. 0009-0017 work on the device but
are not cleaned up for submission. `SERIES` records the apply order.

Boot with `cpuidle.off=1`: deep CPU idle hangs without a driver that is not published yet. See
[`docs/NATIVE-BOOT-NOTES.md`](docs/NATIVE-BOOT-NOTES.md).

## The device tree — why it is shaped the way it is

Documented in full in [`docs/DT-ABI-FINDINGS.md`](docs/DT-ABI-FINDINGS.md). The five requirements:

1. **S-Boot writes `memory@` nodes as 2+1 cells**, not 2+2. A mismatch gives a wrong RAM map and a
   `paging_init` panic with no useful message.
2. **The DTB must be built with `-@`.** Without `__symbols__`, none of S-Boot's six EDTBO overlays
   resolve and the device drops to Download mode.
3. **13 stub labels must already exist**, because some overlays write properties onto them.
4. **6 empty `recovery_dtbo` overlays** keep vendor overlays off the mainline tree while still
   letting S-Boot's selection logic succeed.
5. **`param+0x700200`** is where S-Boot records its boot decision (`0` = Android, `4` = recovery) —
   and writing `0` there before reboot is how a non-Android system returns to Android
   deterministically.

Every device-specific value in the trees — model string, the six memory banks, the debug UART at
`0x11C40000` and its `samsung,dbg-uart-*` properties (baud `0x1c200`, FIFO `0x100`, word length 8),
panel geometry `1440x3088` — was read from the **live device's `/proc/device-tree`**, not copied
from a sibling board and not guessed.

## Verify it

All three trees compile against vanilla `linux-6.17`. For example:

```sh
TREE=/path/to/linux-6.17
DTS=$TREE/arch/arm64/boot/dts/exynos

cpp -nostdinc -undef -x assembler-with-cpp \
    -I "$DTS" -I "$TREE/include" -I "$TREE/arch/arm64/boot/dts" \
    -D__DTS__ dtb/exynos2200-b0s.dts -o /tmp/b0s.pp

dtc -I dts -O dtb -@ -o /tmp/b0s.dtb /tmp/b0s.pp
```

`-@` on the `dtc` line is not optional for a bootable image — see `docs/DT-ABI-FINDINGS.md` §2.

Apply the series:

```sh
git clone --depth 1 -b v6.17 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
cd linux
for p in ../patches/00*.patch; do git am "$p" || break; done
```

## Scope

This is the **device tree, the native boot path and basic peripherals**. It is not the whole port.

The phone first booted 6.17 natively on 10 October 2026. The development tree runs Android on it, with
Wi-Fi, mobile data, calls, GPU, audio and cameras working to varying degrees. Suspend does not work
yet. That code is not here: much of it is ported from Samsung's GPL kernel sources and needs
cleanup and proper credit before it is published.

Nothing here is a Samsung binary. No vendor modules, no firmware, no images — source only.

## Credits

The Exynos 2200 SoC infrastructure this work builds on — `exynos2200.dtsi`,
`exynos2200-pinctrl.dtsi`, and the `g0s` (Galaxy S22+) reference board — is
upstream work by **Ivaylo Ivanov** (2025). Both device trees here are derived
from `exynos2200-g0s.dts` and inherit that infrastructure via `#include`.

This repository adds the **`b0s` (Galaxy S22 Ultra) device-specific pieces**,
the S-Boot-compatible variant, and the device-tree ABI findings documented in
`docs/DT-ABI-FINDINGS.md`.

**No code is copied from a vendor kernel, Android kernel fork, or third-party Android device
tree.** Some hardware facts do come from Samsung's GPL sources and vendor modules: the touch
controller's command and event formats (0014), register values and offsets (0010), and clock rates
and addresses.

0011 is a backport of a mainline fix by **André Draszik**. The bus nodes in 0013 follow the
upstream 6.18 `exynos2200.dtsi`. Everything else in `patches/` is authored by hacenbm144.

## Related work

[JeyKul/s22u-mainline](https://github.com/JeyKul/s22u-mainline) is a separate port of mainline 7.3 to
the same phone.

## AI assistance disclosure

This work was **developed with substantial assistance from AI coding assistants**:
**Anthropic's Claude** and **DeepSeek** (via the DeepSeek Harness agent). They
worked across different phases of the campaign — kernel-module experimentation,
register analysis, disassembly, documentation, and the repository assembly.

The assistance covered:

- drafting and iterating the device tree sources and the patch series;
- analysing boot failures and proposing the next diagnostic step;
- writing the experiment modules, the reverse-engineering scripts, and the
  documentation in `docs/`.

**Hardware access:** for patches 0002-0008 this file used to say that the AI had no access to the
hardware. That does not describe the later work: for 0009-0017, Claude also ran commands, builds and
tests on the phone through tools on the author's PC, under his direction. Every claim about this
device still comes from running code on a physical Galaxy S22 Ultra. The AI proposed; the hardware
decided.

**Accountability:** every commit carries `Signed-off-by:` from a human
(hacenbm144), who reviewed the content, tested it on hardware, and is
responsible for it. Commits created with AI assistance also carry an
`Assisted-by:` trailer naming the assistant or assistants involved.

This disclosure is voluntary. It is included because a reviewer, a future
maintainer, or anyone building on this work should know how it was produced,
and because AI-assisted contributions are best cited plainly rather than left
to be inferred.

## License

GPL-2.0-only. See [LICENSE](LICENSE). The device trees and the patches are derivative works of the
Linux kernel and carry the same terms.
