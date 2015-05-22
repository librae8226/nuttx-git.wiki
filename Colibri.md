NuttX Port for Colibri
======================

Colibri is a board with STM32F107VCT6 and an on board Ethernet PHY.  
http://goo.gl/F9Gs24

Linux/OS X
----------

1. Clone the repository and switch to `colibri-wip` branch.  
    `git clone https://github.com/librae8226/nuttx-git.git`  
    `git checkout -b colibri-wip origin/colibri-wip`  
2. Install toolchain from https://launchpad.net/gcc-arm-embedded/, and enable it in your environment.  
   Then you should be able to see `arm-none-eabi-*`.  
3. Install kconfig-frontends, may be called something like `kconfig-mconf`.  
   This is quite straight forward for a *nix guy.  
    Details:  
    https://github.com/librae8226/nuttx-git/blob/master/nuttx/README.txt  
    - NuttX Configuration Tool  
4. Setup the default config for building Colibri.  
    `cd nuttx/tools`  
    `./configure.sh ./configure.sh colibri/netnsh`  
5. Switch back to `nuttx/` and build.  
    `make`  
6. Once finished, you can see a `nuttx.bin` in `nuttx/` directory.  
7. To upload the binary, we may use jlink tools, since Colibri has a builtin JLink-OB (on the board).  
   Downlaod `J-Link Commander` tool on https://www.segger.com/jlink-software.html. Both Linux and OS X tools are provided up there.  
   After installed, you'll be able to see `JLinkExe` executable in your environment.  
8. To login to the shell, you may choose to use either telnet or usb (on board usb <-> serial).  
    Via telnet:  
        `username: root`  
        `password: nuttx`  
    Via usb:  
        You may need to install ch340 usb to serial driver, here's a reference for OS X:  
        http://www.seeedstudio.com/wiki/USB_To_Uart_5V  
        For Linux, it may be easier.  

Windows
-------

Not supported.  