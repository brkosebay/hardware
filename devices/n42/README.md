# iPhone 5 (Global), N42

First Apple A6 (`S5L8950X`, dual Swift ARMv7s cores, 1 GiB RAM) board on the
`apple-armv7` platform.

## Boot chain

Entered from a jailbroken iOS 8.4.1 (`12H321`) without checkm8:

1. `kloader` runs on the jailbroken iPhone 5 (via `tfp0`) and jumps to a
   decrypted, signature-patched `iBSS.n42.RELEASE.dfu` (soft DFU / kDFU).
2. Over USB, the host sends the decrypted, signature- and ticket-patched
   `iBEC.n42.RELEASE.dfu` (`iBoot-2261.30.37`), which enters recovery mode.
3. The host uploads the decrypted `DeviceTree.n42ap.img3` and runs `devicetree`.
4. The host uploads Orchard's 32-bit `m1n1-armv7.macho` (bare for USB proxy
   bring-up, or with an appended `s5l8950x-n42.dtb` + `zImage` + initramfs
   payload) wrapped as an IMG3 `krnl` image, and runs `bootx`.
5. `m1n1` patches the FDT (RAM size, `simple-framebuffer`, serial number,
   initrd, `rng-seed`) and starts `zImage`.

## Scope

Core SoC support (`s5l8950x.dtsi`, `s5l8950x-n42.dts`): dual Swift CPUs with
PMGR SMP (`+0x1210/+0x1214/+0x1220`), AIC1, 24 MHz WDT clocksource/delay timer,
GPIO (232 pins), UART6 debug port, `simple-framebuffer` (640x1136), and DWC2
USB gadget with S5L8950X OTG PHY gates (`+0x1084/+0x1088/+0x109c`, `tune1=0x749`).
Peripherals (PMU, touch, Wi-Fi, Bluetooth, storage, audio, battery) are tracked
separately.
