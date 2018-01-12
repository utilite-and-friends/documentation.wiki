### 1. Obtain an image
Download the official image from [Fedora's ARM website](https://arm.fedoraproject.org/).
Depending on the version/variant you choose, the filename might be different; we assume here that it is `Fedora-Minimal-armhfp-27-1.6-sda.raw.xz` (minimal server image).

### 2. Write the image to the SD card
Assuming your Sd card is represented by /dev/mmcblk0 (make sure that you correctly identified your SD card!) the image downloaded in the previous step can be written to the SD card as follows:
```bash
# xzcat Fedora-Minimal-armhfp-27-1.6-sda.raw.xz | dd status=progress bs=4M of=/dev/mmcblk0 oflag=sync
```

### 3. Resize the root partition
Resizing the fourth partition (i.e. /dev/mmcblk0p4) and the filesystem **is imported**. Otherwise, Fedora's setup routine might get stuck because it runs out of space. Use your favorite tool(s) for this task, for example, `cfdisk` + `resize2fs` or `gparted`.

### 4. Install a bootloader
Follow the How-To [[Installing Das U-Boot to an SD card]] to install (and optionally to compile) U-Boot to the SD card.
Make sure that the U-Boot you install, **doesn't access the environment on the internal SPI-flash** (you may choose the precompiled binaries).

### 5. First boot
The first boot might take a while (SSH key generation etc.). You may need access to an console, i.e. via HDMI/USB keyboard or serial, to answer a few questions of Fedora's setup routine.

### 6. Optional: Enable WiFi
*TODO*

### 7. Optional: Access the internal SPI-flash
Fedora doesn't load the required kernel modules automatically. To access the SPI flash you have to manually load the modules:
```bash
# modprobe ofpart m25p80
```
You can verify with
```bash
# cat /proc/mtd
```
whether you can probably access the SPI-flash. The output should look similar to
```bash
dev:    size   erasesize  name
mtd0: 000c0000 00001000 "uboot"
mtd1: 00040000 00001000 "uboot-environment"
mtd2: 00100000 00001000 "reserved"
```