# iPhone 5 (Global), N42

The first A6 (S5L8950X, two Apple Swift ARMv7s cores, 1 GiB) board of the
apple-armv7 platform. The kernel side is the S5L8950X series for
OrchardLinux/linux `armv7`: SoC core, PMGR gates and USB PHY, the iPhone 5
peripherals, and read-only NAND. The device tree is `s5l8950x-n42.dts`, which
includes `s5l8950x-5.dtsi` (what the N41 and N42 share) and `s5l8950x.dtsi`.

## Boot chain

Everything runs from RAM; the NAND is not written.

1. A jailbroken iOS 8.4.1 (12H321) runs kloader, which enters kDFU.
2. The host sends a decrypted, patched `iBSS.n42.RELEASE.dfu`, then a patched
   `iBEC.n42.RELEASE.dfu` (`boot.json` has the public IMG3 keys).
3. iBEC takes the decrypted `DeviceTree.n42ap.img3` (`devicetree`), then the
   32-bit m1n1 as an IMG3 `krnl` with the zImage, DTB and initramfs appended,
   and starts it with `bootx`.
4. m1n1 fills the FDT from iBoot's boot arguments and ADT (memory,
   simple-framebuffer, the Wi-Fi and Bluetooth addresses through the `wifi0`
   and `bluetooth0` aliases, the touch calibration through `touchscreen0`,
   the initrd) and starts Linux. It also arms the watchdog, so a hung kernel
   resets the phone back into iOS.

orchard's launcher does not run this chain yet. `methods.toml` names it
`jailbreak-kdfu-m1n1`: the A5 boards' kDFU entry, the stages of
`recovery-autogo`, and m1n1 as the loader instead of Cascadia's. The 32-bit
m1n1 and its payload format are not in orchard yet.

## What ran

One iPhone5,2 (iOS 8.4.1, 12H321), from RAM, with OrchardLinux/linux `armv7`
plus the S5L8950X series, built with clang 19 in the platform's toolchain
image.

| Feature | Seen | Notes |
|---|---|---|
| CPUs | both cores online, the USB shell reached | The A6 has no ARM PMU. The clocksource is the 24 MHz watchdog counter; each core has its own AIC timer. |
| USB serial and network | `ttyGS0` shell, CDC networking | No `clk_ignore_unused`: the PHY holds its PMGR gates. |
| Display | simplefb and fbcon on iBoot's 640x1136 scanout | |
| Backlight | LM3534 on, brightness 300 written and read back | |
| NAND | SFTL loads read-only; the System partition's HFS+ mounts read-only | SanDisk PPN, 2 buses x 2 CAUs x 1056 blocks. The Data partition is read but encrypted. |
| Wi-Fi | WPA2 on 5 GHz, DHCP, DNS and HTTP | BCM4334 on HSIC port 4. |
| Bluetooth | the patchram loads, `hci0` answers | Not brought up or scanned yet. |
| Battery | percentage, voltage, current, temperature, capacity and cycles | bq27540 over HDQ on UART5. |
| Charger | VBUS online and the input limit read | The driver runs disarmed and writes nothing. |
| Touch | the kernel boots the digitizer; one-finger frames with moving coordinates | `/dev/input/event0` and multi-touch not checked yet. |
| Buttons | gpio-keys probes | Presses not checked. |

## Firmware

`firmware.json` builds the Wi-Fi firmware (`centennial.trx` with the
`heineken-m-ms.txt` NVRAM), the Bluetooth patchram (`BCM4334B1 37.4 MHz
Centennial Murata` from BlueTool) and `N42.mtprops` from the 12H321 IPSW.

It also takes the GPU's microkernel out of the kernelcache:
`apple/sgx543-s5l8950x.fw`, from the `sgx543-from-kernelcache@1` step. The
A6's GPU kext is another build than the A5's (class `SGXDriver543RC2`,
`__data` 0x14eb4 and `__const` 0x300 bytes), so the A6 has its own file
and the kernel driver its own offsets into it. It needs a tools release
whose step takes that class.

The touchscreen also needs `apple/z2-n42.bin`: the `Constructed Firmware`
of profile `C1F57,1` in `N42.mtprops`, one HBPP DATA packet (`18 e1 30 01`,
load address 0), installed unchanged. No existing step produces it, because
`z2fw-from-mtprops@1` adds calibration records. The kernel takes the
unit's calibration from m1n1 instead. Its output hash, from the 12H321
`N42.mtprops`, is
`af78e1a4033c213747c2e76f7b55e38bfdc4b1f1590a6ab0b07f7fc5ff9420c3`
(64340 bytes). It needs a new step before the recipe can carry it.

Per-unit calibration (touch, proximity) never goes into any file: iBoot
puts it in the ADT and m1n1 copies it into the device tree.

## N41

The iPhone5,1 (N41) is the same phone without the CDMA bands, which Linux
does not drive. `s5l8950x-n41.dts` uses the same include, but no N41 has run
it.
