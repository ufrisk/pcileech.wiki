## PCILeech on Linux

This section is about running PCILeech on Linux. For more information about targeting Linux systems please check [Target: Linux x64](https://github.com/ufrisk/pcileech/wiki/Target-Linux-x64).

NB! Mount functionality including mounting file systems of target computers is Windows only feature at the moment. If you require the mount functionality please look into running [PCILeech on Windows](https://github.com/ufrisk/pcileech/wiki/PCILeech-on-Windows).

It is possible to run PCILeech on 64-bit Linux systems.

Please find a pre-compiled binary version of pcileech in the [latest release](https://github.com/ufrisk/pcileech/releases/latest) in the PCILeech repo. Please note that PCILeech is dependent on the [LeechCore](https://github.com/ufrisk/LeechCore) library. The required `leechcore.so` is co-bundled in the binary release.

***

### Required Drivers (USB3380 Hardware):

When using USB3380 hardware one must have libusb installed. Libusb is installed on most modern systems so this should not be a cause of concern. PCILeech should work out of the box on 64-bit Linux systems. If libusb is missing please install it by running (as root): `apt-get install libusb-1.0-0`.

Normally, PCILeech must be run as root when using USB3380 hardware.

### Required Drivers (FPGA Hardware):

When using FPGA based hardware over USB a custom kernel driver must be installed. The kernel driver is used to provide an open source high-performance interface for PCILeech to be able to communicate with FT601 USB3 hardware. The manufacturer libftd3xx binary-only user-mode library is currently not supported due to problematic performance and other bugs manifesting when using PCILeech.

Download kernel driver/module sources from [https://github.com/enjoy-digital/pcie_injector](https://github.com/enjoy-digital/pcie_injector). Please find the kernel module in the drivers/ft60x directory. Move into that directory then build the kernel module by running `make`. If successful load the kernel module by running (as root): `insmod ft60x.ko`. Once an FT601 USB3 device is inserted the driver will create a device object in _/dev/_ named ft60x[0-3] that PCILeech will use automatically. Please note that PCILeech must have read/write access to this device object. If running PCILeech as non-root please change permissions by: `chmod a+rw /dev/ft60x*`.

If not wishing to change file permissions every time the device is connected please install the udev rule supplied by running (as root): `cp 51-ft60x.rules /etc/udev/rules.d/`.

***

### Building PCILeech:

To compile for Linux make sure the dependencies are met my running: `apt-get install libusb-1.0-0-dev pkg-config`.

Also ensure that the `leechcore.so` file exists within the _pcileech/files_ directory. If it does not exist please first build [LeechCore](https://github.com/ufrisk/LeechCore) and copy the resulting `leechcore.so` file to the _pcileech/files_ directory.

To build PCILeech move into the _pcileech/pcileech_ directory and execute: `make`. The resulting binary `pcileech` will be placed alongside shellcode modules and configuration files in the _pcileech/files_ directory after a successful build.

To build individual shellcode kernel modules and implants please individual instructions in each source file. Kernel modules and implants, even for Linux, are currently built on Windows, but should be possible to build on Linux as well with minimal modifications.