### 1. Obtain the source code and checkout a revision
The following commands will clone the source code of Das U-Boot into a new directory called u-boot and checkout the revision utilite/v2018.01 which is known to work.
```bash
$ git clone https://github.com/utilite-and-friends/u-boot
$ cd u-boot
$ git checkout utilite/v2018.01
```
*Note: upstreaming of the Utilite specific patches is in progress; thus, the repository will be changed to the mainline repository in a not so distant future.*

### 2. Configure Das U-Boot
Thankfully, Das U-Boot ships with a default configuration for the cm-fx6 module that powers the Utilite:
```bash
$ make cm_fx6_defconfig
```

#### Optional: Disable storage of the environment
By default U-Boot will read the environment stored on the Utilite's internal SPI-flash and then executes the boot command of the loaded environment. In some situations you might want to create an SD card that works independently of the internal SPI-flash. For instance, ...
* ... because the internal environment has been screwed up/fails to boot and has to be repaired, or
* ... because you want to try out a new version of Das U-Boot or your future favorite distribution without changing your default installation.
In these cases you can disable the storage by starting the configuration interface via
```bash
$ make menuconfig
```
In the appearing dialog go to `Environment` and set the environment's location to `Environment is not stored`. Then U-Boot will use the built-in config.

### 3. Compile Das U-Boot
The compilation can be started with a classical
```bash
$ make
```
That's it. U-Boot supports parallel builds, so you might speed up the build process by passing the `-j` flag, e.g. `-j5` if you compile on the Utilite itself. However, if you do, you might have to hurry a little while fetching your coffee/tea/...