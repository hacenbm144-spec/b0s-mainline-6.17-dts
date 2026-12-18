# Native boot notes: what S-Boot leaves behind

Booting mainline directly from S-Boot (recovery partition, boot header v2) differs from a kexec
boot, where Android has already set up the hardware. These are the points that stopped or broke a
boot on the S22 Ultra. All values were read or tested on the device.

## 1. Both cluster watchdogs are armed

The phone resets after about 50 s. `WTCON` at `0x10050000` and `0x10060000` must have bits 5, 2 and 0
cleared early. Patch 0010 does this when the device tree has `samsung,stop-watchdogs`.

## 2. The reboot request still says "recovery"

S-Boot reads the next boot target from two PMU scratch registers:

| PMU offset | plain reboot | recovery |
|---|---|---|
| `0x808` | `0x12345670` | `0x12345674` |
| `0x810` | `0` | `4` |

A kernel started with `reboot recovery` finds both set to recovery, so every reset enters it again.
Patch 0010 writes the plain values at boot (`samsung,reboot-normal`).

This is separate from the `param` field described in `DT-ABI-FINDINGS.md`, section 4.

## 3. Deep CPU idle needs more than PSCI

A plain PSCI `CPU_SUSPEND` into the c2 state hangs the CPU. **With this series, boot with
`cpuidle.off=1`.** `CONFIG_ARM_PSCI_CPUIDLE` is on in the arm64 defconfig.

The power-management firmware expects this sequence, which worked on all eight cores:

- once at boot: write `0xBABECAFE` to `0xbffff054` (it is 0 after a native boot);
- on entry: write 1 to `CPU_INFORM[cpu]` (`0x15860860 + 4 * cpu`), and clear the pending bits `cpu`
  and `cpu + 8` of the interrupt group at `0x15870000` (pending at `+0x108`, clear at `+0x10c`);
- on exit: write 0 to `CPU_INFORM[cpu]`.

The idle state also needs `local-timer-stop`: the architected timer does not survive c2.
The driver for this is not published yet.

## 4. The display trigger is off

S-Boot leaves the DECON tearing-effect trigger disabled and the display sysmmu can be in bypass.
Patch 0010 enables the trigger, and programs a physical address when translation is off.

## 5. MAX77705 fuel gauge

- The gauge has its own I2C address, `0x36`, on the bus of the PMIC (`0x66`) and charger (`0x69`).
- `maxim,rsns-microohm = <2000>` is required. Without it, mainline's `max17042` driver rewrites
  calibration registers at probe and disturbs the learned battery model.
- Do not give it the `gpa0-0` interrupt. The charger and USB-PD share that line, and with no driver
  serving them it fires about 2,200 times per second.
- S-Boot leaves the charger at low USB limits (475 mA input, 450 mA charge). This series does not
  raise them, so a busy phone loses charge even when the charger reports "charging".

## 6. SPI FIFO size

The touch controller's SPI block has a 256-byte FIFO. With the gs101 value of 64, transfers over
32 bytes time out.
