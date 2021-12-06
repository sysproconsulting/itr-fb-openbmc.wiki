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
Source TiogaPass platform config.  This will create `build` directory and cd into the directory.
```console
source openbmc-init-build-env fbtp
```
Build TiogaPass images / artifacts
```console
bitbake fbtp-image
```
Build configuration sample output (TAG: v0.9.0)
```console
Build Configuration:
BB_VERSION           = "1.36.0"
BUILD_SYS            = "x86_64-linux"
NATIVELSBSTRING      = "ubuntu-16.04"
TARGET_SYS           = "arm-fb-linux-gnueabi"
MACHINE              = "fbtp"
DISTRO               = "poky"
DISTRO_VERSION       = "itr-fbtp-v0.9.0"
TUNE_FEATURES        = "arm armv6"
TARGET_FPU           = "soft"
meta
meta-poky
meta-yocto-bsp       = "HEAD:48610b4c616875bef3942c1edae2c371edb4910c"
meta-oe
meta-networking
meta-python          = "HEAD:eae996301d9c097bcbeb8046f08041dc82bb62f8"
..
meta-aspeed
meta-facebook
meta-fbtp
meta-python3
meta-backports       = "helium:da9de2122ccb912afd60a1e6709f5abdd2969d52"
```
Build warnings that can be ignored for TiogaPass Rocko-based build
```console
WARNING: /home/jagalind/work/external/itr-fb-openbmc_tp/yocto/rocko/poky/meta/lib/oe/maketype.py:99: DeprecationWarning: Using or importing the 
ABCs from 'collections' instead of from 'collections.abc' is deprecated since Python 3.3, and in 3.10 it will stop working
  if not isinstance(obj, collections.Callable):
```
Output images located here
```console
❯ ls tmp/deploy/images/fbtp
fbtp-image-fbtp-20211206175734.rootfs.manifest  u-boot-fbtp.bin
fbtp-image-fbtp-20211206175734.rootfs.tar.gz    u-boot-fbtp-v2016.07-r0.bin
fbtp-image-fbtp-20211206175734.testdata.json    u-boot-fit-fbtp-20211206175734.itb
fbtp-image-fbtp.manifest                        u-boot-fit-fbtp.itb
fbtp-image-fbtp.tar.gz                          u-boot-recovery.bin
fbtp-image-fbtp.testdata.json                   u-boot-recovery-fbtp.bin
fit-fbtp-20211206175734.itb                     u-boot-recovery-fbtp-v2016.07-r0.bin
fit-fbtp.itb                                    u-boot-spl.bin
flash-fbtp                                      u-boot-spl-fbtp.bin
flash-fbtp-20211206175734                       u-boot-spl-fbtp-v2016.07-r0.bin
modules--4.1.51-r1-fbtp-20211011155709.tgz      zImage
modules-fbtp.tgz                                zImage--4.1.51-r1-fbtp-20211011155709.bin
u-boot.bin                                      zImage-fbtp.bin
```
## Flashing image to TiogaPass BMC
Copy flash-fbtp-2021xxxx to the OpenBMC platform and run the following commands.
```console
root@bmc-oob:~# cat /proc/mtd
dev:    size   erasesize  name
mtd0: 00060000 00010000 "romx"
mtd1: 00020000 00010000 "env"
mtd2: 00060000 00010000 "u-boot"
mtd3: 01b20000 00010000 "fit"
mtd4: 02400000 00010000 "data0"
mtd5: 04000000 00010000 "flash1"
mtd6: 03ff0000 00010000 "flash1rw"
mtd7: 00060000 00010000 "rom"
mtd8: 00020000 00010000 "envro"
mtd9: 00060000 00010000 "u-bootro"
mtd10: 01b20000 00010000 "fitro"
mtd11: 02400000 00010000 "dataro"
mtd12: 04000000 00010000 "flash0"

```
Copy flash image to flash-0
```console
flashcp -v flash-fbtp-2021xxxx /dev/mtd12
```
Copy flash image to backup flash-1
```console
flashcp -v flash-fbtp-2021xxxx /dev/mtd5
```
