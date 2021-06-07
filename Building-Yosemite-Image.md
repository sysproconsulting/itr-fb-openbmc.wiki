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
```console
git clone https://github.com/JavierGalindoSysPro/itr-fb-openbmc.git
```
```console
cd itr-fb-openbmc
```
```console
./sync_yocto.sh
```
```console
source openbmc-init-build-env meta-facebook/meta-yosemite
```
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
Output images located here:
```console

