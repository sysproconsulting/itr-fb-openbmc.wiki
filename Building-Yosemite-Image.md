## Supported Distros by Yocto Rocko
```console
SANITY_TESTED_DISTROS ?= " \
            poky-2.2 \n \
            poky-2.3 \n \
            poky-2.4 \n \
            ubuntu-15.04 \n \
            ubuntu-16.04 \n \
            ubuntu-16.10 \n \
            ubuntu-17.04 \n \
            fedora-24 \n \
            fedora-25 \n \
            fedora-26 \n \
            centos-7 \n \
            debian-8 \n \
            debian-9 \n \
            opensuse-42.1 \n \
            opensuse-42.2 \n \
            "
```
## Setup the Build Environment
Instructions for Ubuntu 16.04 based build.

### OpenBMC Prerequisites
```console
sudo apt-get update && sudo apt-get install -yy \
gawk wget git-core diffstat unzip texinfo gcc-multilib \
build-essential chrpath socat cpio python python3 python3-pip python3-pexpect \
xz-utils debianutils iputils-ping
```
### Pull OpenBMC git repo and source environment
Clone Facebook OpenBMC repo
```console
git clone https://github.com/JavierGalindoSysPro/itr-fb-openbmc.git
```
```console
cd itr-fb-openbmc
```
Sync Yocto git repos
```console
./sync_yocto.sh
```
Source Yosemite platform config.  This will create `build` directory and cd into the directory.
```console
source openbmc-init-build-env meta-facebook/meta-yosemite
```
Build Yosemite images / artifacts
```console
bitbake yosemite-image
```
Build configuration sample output (TAG: v0.8.0)
```console
Build Configuration:
BB_VERSION           = "1.36.0"
BUILD_SYS            = "x86_64-linux"
NATIVELSBSTRING      = "ubuntu-16.04"
TARGET_SYS           = "arm-fb-linux-gnueabi"
MACHINE              = "yosemite"
DISTRO               = "poky"
DISTRO_VERSION       = "0.4"
TUNE_FEATURES        = "arm armv5 thumb dsp"
TARGET_FPU           = "soft"
meta
meta-poky
meta-yocto-bsp       = "HEAD:5f660914cd7eec8117efccdf1eb29c466b4e74f7"
meta-oe
meta-networking
meta-python          = "HEAD:eae996301d9c097bcbeb8046f08041dc82bb62f8"
```
Build warnings that can be ignored for Yosemite Rocko-based build
```console
WARNING: /home/jagalind/work/itr-fb-openbmc/yocto/rocko/poky/../../../meta-facebook/recipes-utils/mac-util/mac-util_0.1.bb: 
    Unable to get checksum for mac-util SRC_URI entry eeprom.h: file could not be found
WARNING: No recipes available for:
  /home/jagalind/work/itr-fb-openbmc/yocto/rocko/poky/../../../common/recipes-extended/timezone/tzdata.bbappend
  /home/jagalind/work/itr-fb-openbmc/yocto/rocko/poky/../../../common/recipes-tpm2/tpm2-tools/tpm2-tools_3.2.0.bbappend
```
Output images located here
```console
user@build-dev:~# ls build/tmp/deploy/images/yosemite/
fit-yosemite-20210601152521.itb                 yosemite-image-yosemite-20210601152521.rootfs.tar.gz
fit-yosemite.itb                                yosemite-image-yosemite-20210601152521.testdata.json
flash-yosemite                                  yosemite-image-yosemite.manifest
flash-yosemite-20210601152521                   yosemite-image-yosemite.tar.gz
modules--4.1.51-r1-yosemite-20210601152521.tgz  yosemite-image-yosemite.testdata.json
modules-yosemite.tgz                            zImage
u-boot.bin                                      zImage--4.1.51-r1-yosemite-20210601152521.bin
u-boot-yosemite.bin                             zImage-yosemite.bin
u-boot-yosemite-v2016.07-r0.bin
```
## Flashing image to Yosemite BMC ##
Copy flash-yosemite-2021XXXX to the OpenBMC platform and run the following commands.
```console
root@bmc-oob:~# cat /proc/mtd
dev:    size   erasesize  name
mtd0: 00060000 00010000 "u-boot"
mtd1: 00020000 00010000 "env"
mtd2: 01b80000 00010000 "fit"
mtd3: 00400000 00010000 "data0"
mtd4: 02000000 00010000 "flash0"
mtd5: 00060000 00010000 "u-bootx"
mtd6: 00020000 00010000 "envx"
mtd7: 01b80000 00010000 "fitx"
mtd8: 00400000 00010000 "datax"
mtd9: 02000000 00010000 "flash1"
```
Copy flash to flash-0
```console
flashcp -v flash-yosemite-20210203151210 /dev/mtd4
```
Copy flash to backup flash-1
```console
flashcp -v flash-yosemite-20210203151210 /dev/mtd9
```