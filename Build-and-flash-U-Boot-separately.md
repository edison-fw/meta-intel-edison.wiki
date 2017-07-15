# Build and Flash U-Boot outside of Yocto

The following instructions are being updated by Andy Shevshenko (0andriy) on the Edison community page [https://communities.intel.com/message/432172#432172](https://communities.intel.com/message/432172#432172)

**The goal** is to get Intel Edison supported by U-Boot out-of-the-box.

This work is not yet complete. However Andy is able to build a special version of u-boot with minimal amount of patches (already applied) that is able **(and needed)** to boot a vanilla Linux kernel (x86 and amd64) from v4.7 and higher. 
He also provides a kernel with patches applied to run on Edison out of the box.

See:

* [https://communities.intel.com/thread/75472](https://communities.intel.com/thread/75472 "vanilla linux") (Intel forum on getting vanilla linux to work on Edison).
* [https://communities.intel.com/thread/107935](https://communities.intel.com/thread/107935 "u-boot") (Intel forum on updating u-boot)

The status is being tracked here: 

* [https://edison.internet-share.com/w/index.php?title=Using_a_vanilla_Linux_kernel_with_Intel_Edison&redirect=no](https://edison.internet-share.com/w/index.php?title=Using_a_vanilla_Linux_kernel_with_Intel_Edison&redirect=no).
Intructions

## Instructions for building
  * Clone u-boot from [https://github.com/andy-shev/u-boot/tree/edison](https://github.com/andy-shev/u-boot/tree/edison)
  * The current version is edison-v2017.05

        git clone git@github.com:andy-shev/u-boot.git
        cd u-boot
        git checkout edison-v2017.05  

  * To build:

        make clean
        make edison_defconfig
        make -j8

  * If you never updated U-Boot you are still on **v2014.04**. In this case, or if you have **edison-v2016.11**, or **edison-v2017.01** you need to do:

        truncate -s %4096 u-boot.bin

    otherwise skip this step.  

### Flashing only u-boot
To flash the Edison Arduino board you need 2 USB connections.

1.    Connect the first USB cable to the USB port marked as 3 in the photograph below.

    This cable will be your serial connection to the Edison. To connect to the edison you might use a terminal emulator like gtkterm. The serial port is probably /dev/ttyUSB0 and the baud rate is 115200 with parity none. If you prefer the command line you can use `screen /dev/ttyUSB0 115200`.
    
2.  The second cable to attach goes to the USB port marked as 2 in the photograph below.

    This port is a special port that can act as USB host or USB slave of which only one is active at a time. As you will be connecting to a host port of your PC, it needs to be configured as slave on the Edison. Push the switch down in the direction of the micro USB ports so that the port is enabled.
![Alt tekst](images/Edison-arduino.png)

3.  On Ubuntu you might need to install the package `dfu-util`.
    
4.  Press the reset button (under the text RESET in the picture above).
    
5.  In your terminal press the ESC key to interrupt the boot process.

6.  You will probably see:

        U-Boot 2014.04 (Jun 06 2016 - 14:40:07)

        Don't forget for 2014.04 you need to apply `truncate` as decribed above.

7.  In your terminal type at the `boot>` prompt:

        run do_force_flash_os

8.  In a second terminal window:

        sudo dfu-util -v -d 8087:0a99 --alt u-boot0 -D u-boot.bin

    This will flash u-boot to the u-boot0 partition. In the first terminal window you may watch the flashing to complete.

        #  
        DFU complete CRC32: 0xf340088e  
        DOWNLOAD ... OK  
        Ctrl+C to exit ...  
        boot > reset  
        resetting ...  

### Fixing up the u-boot environment
U-boot uses a sort of macro's that you can run after you have interrupted the boot process (see `run do_force_flash_os` above).

Inside u-boot you can see this environment by using the command:

        printenv

From when running linux and logged into the Edison you can see the environment using:

        fw_printenv

You can change a line by using `setenv/fw_setenv`. 

*   The following lines need to be changed since the keyword mmc has changed to raw. For example inside u-boot:

        setenv dfu_alt_info "ifwi${hardware_id} raw 0 8192 mmcpart 1;ifwib${hardware_id} raw 0 8192 mmcpart 2;u-boot0 part 0 1;u-boot-env0 part 0 2;u-boot1 part 0 3;u-boot-env1 part 0 4;boot part 0 7;rootfs part 0 8;update part 0 9;home part 0 10;vmlinuz fat 0 7;initrd fat 0 7"
        setenv do_dfu_alt_info_ifwi 'setenv dfu_alt_info "ifwi${hardware_id} raw 0 8192 mmcpart 1;ifwib${hardware_id} raw 0 8192 mmcpart 2"'
        setenv do_dfu_alt_info_mmc 'setenv dfu_alt_info "ifwi${hardware_id} raw 0 8192 mmcpart 1;ifwib${hardware_id} raw 0 8192 mmcpart 2;u-boot0 part 0 1;u-boot-env0 part 0 2;u-boot1 part 0 3;u-boot-env1 part 0 4;boot part 0 7;rootfs part 0 8;update part 0 9;home part 0 10;vmlinuz fat 0 7;initrd fat 0 7"'

*   Inside linux replace `setenv` with `fw_setenv`.

*   Inside u-boot you will want to permanently store the above using `saveenv`. Inside linux, the environment is automatically stored.

*   Further on you will like to boot the new kernel. Add the following commands:

        fw_setenv edsboot 'setenv bootargs ${bootargs_edsboot}; run load_edsboot; run boot_edsboot'
        fw_setenv bootargs_edsboot 'tty1 console=ttyS2,115200n8 root=/dev/mmcblk1 rootfstype=ext4 systemd.unit=multi-user.target hardware_id=00'
        fw_setenv load_edsboot 'load mmc 0:9 0x100000 bzImage-initramfs'
        fw_setenv boot_edsboot 'zboot 0x100000'  

*   When we're done you you be able to boot the new system using the command: `run edsboot`

    The parameters `root` and `rootfstype` tell the initramfs `init` script to mount `mmcblk1` (this should be your sdcard). It will wait for 30 seconds and search for `/sbin/init` on the `rootfs`. If the `rootfs` does not appear or `init` is not found it will mount all partitions possible and then fall back to a prompt for you to investigate the situation. The remaining parameters are passed on to the new `init` (`systemd`).

### Flashall (old image)
If at any point you messed up the Edison or want to go back to the factory state, you need to flash the original image. The image actually consists of several parts, i.e. u-boot (boot loader), ifwi (intel firmware binaries), kernel and root file system. It should not be necessary except after you did Recovery (see below), but just in case of emergency you can download an [Edison 2.1 image](https://drive.google.com/open?id=0B272plWyW_YWcTlhX1IyZ0xDLUk) here.

1.  Ungzip the file

2.  Run sudo ./flashall.sh

### Recovery
As described above, u-boot can update itself. However, if u-boot itself is broken (you built a non-functioning image) interrupted flashing, or whatever, if won't boot, and consequently won't be able to re-flash it self.

Fortunately, u-boot is loaded by the PSH KERNEL (microkernel), and this can flash a new u-boot. For this the flashall script needs to be run with an option:

        sudo ./flashall.sh --recovery

The script will be requiring another tool, xfstk for which you can download the sources here: [https://sourceforge.net/projects/xfstk/files/?source=navbar](https://sourceforge.net/projects/xfstk/files/?source=navbar). Unfortunately this has not been updated since 2015-05-14. I found I needed to build that for an old version of Ubuntu, which on installation required an old library package. If you are in need of recovery, you must likely are in a hurry to fix things, so I provide a pre-packaged [xfstk](binaries/xfstk-downloader-0.0.0.ubuntu12.04-amd64.deb) together with the required [library](binaries/libboost-program-options1.46.1_1.46.1-7ubuntu3_amd64.deb) that together will install on the amd64 (64 bits version of) Ubuntu 17.04 (Zesty).

To install on Ubuntu:

        sudo dpkg -i libboost-pro*
        sudo dpkg -i xfstk*

After, installing flashall recovery should work.