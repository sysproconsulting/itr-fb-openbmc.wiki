## Supported Distros by Yocto Rocko

```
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
```bash
$ sudo apt-get update && sudo apt-get install -yy \
gawk wget git-core diffstat unzip texinfo gcc-multilib \
build-essential chrpath socat cpio python python3 python3-pip python3-pexpect \
xz-utils debianutils iputils-ping
```
## Pull OpenBMC git repo and source environment
```bash
$ git clone https://github.com/JavierGalindoSysPro/itr-fb-openbmc.git
$ cd itr-fb-openbmc
$ ./sync_yocto.sh
$ source openbmc-init-build-env meta-facebook/meta-yosemite
$ bitbake yosemite-image
```

