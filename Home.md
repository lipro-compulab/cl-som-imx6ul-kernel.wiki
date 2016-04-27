# Welcome to the Linux kernel for the CompuLab i.MX6UL SOM!

This Wiki page will provide some basic information about the Linux kernel
for the CompuLab i.MX6 UltraLite System-on-Module. For more information
about the module itself, please visit the
[CompuLab product side](http://www.compulab.co.il/products/computer-on-modules/cl-som-imx6ul-freescale-imx6-ultralite-system-on-module/).

## Toolchain for i.MX6

There are a number of different toolchains available for i.MX6.
For bare metal code, such as the Linux kernel is, you can use a GCC toolchain
without a specific dependence to a tailored user space. I prefere
the latest Linaro cross toolchain for Linux ABI as released by the
[Linaro Toolchain Working Group](https://wiki.linaro.org/WorkingGroups/ToolChain)

Pre-built versions that run on generic Linux or Windows are available at
http://releases.linaro.org/components/toolchain/binaries/.
Ubuntu 10.10 (Maverick) and later include pre-built versions of the toolchain.
Try running:

    sudo apt-get install gcc-arm-linux-gnueabi


## Compiling the latest Linux kernel for CL-SOM-iMX6UL

This is probably old-hat to most readers, but here are the steps to get and
compile the latest Linux kernel for CL-SOM-iMX6UL.

    git clone git@github.com:lipro-compulab/cl-som-imx6ul-kernel.git
    cd cl-som-imx6ul-kernel
    git checkout -b production origin/cl-som-imx6ul-imx_3.14.38_6ul_ga

    export ARCH=arm
    export CROSS_COMPILE=arm-linux-gnueabi-

    make cl_som_imx6ul_defconfig
    make zImage
    make imx6ul-cl-som-imx6ul.dtb imx6ul-cl-som-imx6ul-wilink.dtb
    make imx6ul-sbc-imx6ul.dtb imx6ul-sbc-imx6ul-wilink.dtb

In English, these steps are:

* Clone the Linux kernel sources from
  https://github.com/lipro-compulab/cl-som-imx6ul-kernel
* Check out the production branch, and ...
* Set your `PATH` and `CROSS_COMPILE` environment variables to point at your
  cross compiler, and the `ARCH` variable to arm, and ...
* Choose the proper configuration for your board, and ...
* Compile (compressed image and all device tree binaries)

The output is the file `u-boot.imx` as discussed later ...
