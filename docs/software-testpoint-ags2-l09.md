# Software testpoint on Huawei MediaPad T5 (AGS2-L09)

Test report for the software testpoint flow proposed in #170.

Device:

- Huawei MediaPad T5 AGS2-L09EEA, Kirin 659 (hi6250)
- EMUI 8.0.0. `ro.build.display.id` was 8.0.0.317(OCEC431). `ro.huawei.build.display.id` was 8.0.0.371(OCEC431). Huawei security patch was 2021-01-01.
- Firmware used for the XLOADER flash: AGS2-L09 8.0.0.318(OCEC431) EEA package.

Result:

The flow reached DOWNLOAD_VCOM. The tablet then unlocked through the normal PotatoNV temporary fastboot path.

## Entry to USB update mode

EMUI 8 eRecovery on this unit showed Download, Wipe, Reboot and Shutdown. The download entry led only to Wi-Fi restore. No USB update menu item was visible.

The entry that worked was holding Volume Up, Volume Down and Power together with USB plugged in, until the Installing update screen appeared at 5 percent. Volume Down alone entered fastboot. Volume Up alone entered eRecovery.

On Linux the update mode enumerated as 12d1:107e with configuration `manufacture_adb`. The DBAdapter bulk interface was interface 2 (class ff, subclass 13, protocol 23, bulk in 0x83 and bulk out 0x03). Interfaces 0 and 1 timed out on write. No ttyUSB device appeared, so the upload used libusb bulk transfers.

## Upload order

Handshake and the unlock command from the UPDATE.APP header ACKed. The metadata partitions still have to be sent first, in UPDATE.APP order:

`SHA256RSA`, `CRC`, `VERLIST`, `CURVER`, `PACKAGE_TYPE`, `HISIUFS_GPT`

Each metadata partition ACKed HEAD, DATA and TAIL. A regular partition (FW_LPM3) HEAD as the first command was rejected with `7e0800000e00`. The same FW_LPM3 HEAD ACKed after the metadata partitions.

## XLOADER header name

With the partition name in the XLOADER header changed to `PRELOADER`, the XLOADER HEAD was rejected after the metadata sequence. The response was `7e0800000e00`.

With the original `XLOADER` name, HEAD, DATA and TAIL all ACKed for the patched image. Do not rename the header for this device and EMUI version.

After the reboot commands the tablet showed update success, turned the screen off and enumerated as `12d1:3609` USB SER. Linux created `/dev/ttyUSB0` for that mode.

## PotatoNV stage

The `hisi65x_a` loaders worked on this tablet. That matches the Tested devices table entry for AGS2.

Temporary fastboot reported model AGS2-L09 and build 8.0.0.371(OCEC431). Its lock-state info reported FB UNLOCKED.

The NVMe properties used by PotatoNV were written: FBLOCK=1, WVLOCK set to a generated code, and USRKEY set to the SHA256 hash of that code. Each write returned `set nv ok`.

Before rebooting from temporary fastboot, the stock XLOADER from the same 318 package was flashed back to the device. Rebooting with the patched XLOADER still installed only returns to VCOM.

In stock fastboot, `fastboot oem unlock <code>` was then run and Yes was confirmed on the device. That step wiped userdata. After the reset boot, adb reported `sys.boot_completed=1`, `ro.boot.flash.locked=0` and `ro.boot.vbmeta.device_state=unlocked`.

## Changes worth making to #170

- Replace the EMUI 8 eRecovery instruction for this model with the three-button entry, or mark the eRecovery route as device dependent.
- Do not present the PRELOADER rename as universal. It failed on AGS2-L09 EMUI 8.
- State that the metadata partitions have to be sent before XLOADER, in package order.
- State that the stock XLOADER has to be restored in temporary fastboot before a normal reboot.
- Be careful with version wording. This device reported both 317 and 371 strings. The XLOADER flash used the 318 EEA package, not a W09 package.
