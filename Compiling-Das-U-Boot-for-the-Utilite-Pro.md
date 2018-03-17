### 1. Obtain the source code and checkout a revision
The following commands will clone the source code of Das U-Boot into a new directory called u-boot and checkout revision v2018.03 which is known to work.
```bash
$ git clone git://git.denx.de/u-boot.git
$ cd u-boot
$ git checkout v2018.03
```

### 2. Configure Das U-Boot
Thankfully, Das U-Boot ships with a default configuration for the cm-fx6 module, the module that powers the Utilite:
```bash
$ make cm_fx6_defconfig
```

#### Optional: Disable storage of the environment
By default U-Boot will read the environment stored on the Utilite's internal SPI-flash and then executes the boot command of the loaded environment. In some situations you might want to create an SD card that works independently of the internal SPI-flash. For instance, ...
* ... because the internal environment has been screwed up/fails to boot and has to be repaired, or
* ... because you want to try out a new version of Das U-Boot or your future favorite distribution without changing your default installation.

In these cases you can disable the storage support by starting the configuration interface via
```bash
$ make menuconfig
```
In the appearing dialog go to `Environment` and disable the `Environment is in SPI flash` option, which will automatically select the `Environment is not stored` option. That way U-Boot will use the built-in (default) config.

### 3. Compile Das U-Boot
The compilation can be started with a classical
```bash
$ make
```
That's it. U-Boot supports parallel builds, so you might speed up the build process by passing the `-j` flag, e.g. `-j5` if you compile on the Utilite itself. However, if you do, you might have to hurry a little while fetching your coffee/tea/...