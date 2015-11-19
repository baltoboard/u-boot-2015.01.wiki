# U-Boot-2015.01 build instructions

## System requirements

On Ubuntu / Debian machine ensure to install the following packages

    sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
    build-essential chrpath socat make xsltproc docbook-utils fop dblatex xmlto \
    libsdl1.2-dev xterm gcc-arm-linux-gnueabi

## Fetch the code and create a working branch

    git clone https://github.com/baltoboard/u-boot-2015.01.git
    cd u-boot-2015.01
    git checkout -b my_working_branch remotes/origin/2015.01-baltoboard

## Setup build environment
Ensure to have an ARM gnueabi gcc cross-compiler version lower than 4.8.0 or greater than 4.8.2 (ref: <https://git.kernel.org/cgit/linux/kernel/git/next/linux-next.git/commit/?id=7fc150543c73de71859631c8a6b17e3067fe7617>).

You can get latest linaro gcc cross compiler at https://www.linaro.org/downloads/, in section "Linaro Toolchain for Cortex-A", line "linaro-toolchain-binaries (little-endian)", column "Linux".

And finally:

    export ARCH=arm
    export CROSS_COMPILE=arm-linux-gnueabihf-

## Configure and make

    make balto_config
    make

## U-Boot environment

### Choose the display

By default, u-boot start the kernel with no display support.

To setup the panel tft panel 800x480x16bpp change the panel id to 0:

    setenv panel 0

To setup the panel lvds panel 800x480x32bpp change the panel id to 1:

    setenv panel 1

To restore the default behaviour you may either change the panel id to -1:

    setenv panel -1

or reset the whole environment to default settings:

    env default -a

### Choose the kernel

By default, u-boot start the XIP kernel with no external RAM.

To start the XIP kernel with external RAM, you need to change the bootcmd to m_boot:

    setenv bootcmd 'run m_boot'

To start the uImage kernel with external RAM, you need to change the bootcmd to s_boot:

    setenv bootcmd 'run s_boot'

To restore the default behaviour you may either change the bootcmd to x_boot:

    setenv bootcmd 'run x_boot'

or reset the whole environment to default settings:

    env default -a