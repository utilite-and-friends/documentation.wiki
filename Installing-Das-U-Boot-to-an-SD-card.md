### 1. Obtaining U-Boot binaries
Either follow the [[Compiling Das U-Boot for the Utilite Pro]] guide or, alternatively, download the precompiled [SPL](https://github.com/utilite-and-friends/u-boot/releases/download/v2018.03-utilite-pro-no-stored-env/SPL) and [u-boot-dtb.img](https://github.com/utilite-and-friends/u-boot/releases/download/v2018.03-utilite-pro-no-stored-env/u-boot-dtb.img) binaries.

The precompiled binaries don't access (neither read nor write) the environment stored on the Utilite's internal SPI-flash. They come with a built-in environment that is able to boot modern distribution using extlinux configurations or boot script files (boot.scr). It is also compatible with CompuLab's boot process. This behavior is suitable for creating SD cards which are supposed to work independently of the internal SPI-flash/the existing installation, e.g. to try out something new without affecting the installation on the SATA drive.

If you compile Das U-Boot yourself, the required `SPL` and `u-boot-dtb.img` files are located in the source tree's root directory after a successful compilation.

### 2. Writing U-Boot to the SD card
Assuming the SD card is represented by /dev/mmcblk0 (make sure you probably identify your SD card!) Das U-Boot can be installed as follows to the SD card (execute as root):
```bash
# dd if=SPL of=/dev/mmcblk0 bs=1K seek=1 conv=notrunc
# dd if=u-boot-dtb.img of=/dev/mmcblk0 bs=1K seek=64 conv=notrunc
# sync
```