Grab bag of things which need to be packaged for TimVideos project;


### HDMI2USB related stuff

 * Package up "libFPGALink" - libFPGALink is toolchain for flashing / programming FPGA boards such as the Atlys.
   * See https://github.com/timvideos/HDMI2USB/wiki/libFPGALink
   * https://github.com/timvideos/HDMI2USB/blob/master/tools/flash.sh

 * Package up mithro's hdl-pretty - https://github.com/mithro/hdl-pretty

 * Packaging up fx2lib - https://github.com/djmuhlestein/fx2lib

 * Packaging up ixo-usb-jtag - https://github.com/mithro/ixo-usb-jtag - Altera USB Blaster Emulation with a FX2

 * Package xc3sprogs

 * Figure out a way to take the pain out of Xilinx ISE installation

 * exar-uart-driver for the usb-uart on the Digilent Atlys board.
   * Mithro's attempt at packaging - https://github.com/mithro/exar-uart-driver/blob/master/README.Debian
   * https://github.com/timvideos/HDMI2USB-misoc-firmware/blob/master/scripts/get-env.sh#L110-L119

##### HDMI2USB "original" Firmware

 * Figure out how to package firmware.

##### HDMI2USB "misoc" Firmware

 * Script for getting build environment set up - https://github.com/timvideos/HDMI2USB-misoc-firmware/blob/master/scripts/get-env.sh

 * Package migen + misoc?
   * https://migen.readthedocs.org/en/latest/introduction.html#installing-migen
   * https://migen.readthedocs.org/en/latest/simulation.html#vpisetup

 * Package gcc-lm32 port?

```
4. Compile and install binutils. Take the latest version from GNU.
  mkdir build && cd build
  ../configure --target=lm32-elf
  make
  make install
```

 * Package final firmware stuff

### "Streaming System" Stuff

#### Flumotion

 * Figure out how to package aps-sids gstreamer1.0 port of flumotion
   * Rename the project and create conflicting packages? 
   * Take over the flumotion name as fluendo has abandoned it?
   * Something else?

 * Create some way of packaging the watchdog / register tools?

#### DVSwitch

 * Updated packages for gst-plugin-dvswitch - https://github.com/timvideos/gst-plugins-dvswitch
   * Create a package for aps-sids gstreamer1.0 port.
 * Package up dvsource-v4l-other - https://github.com/timvideos/dvsource-v4l2-other

## Carl's stuff

#### DVS-mon

  * has debian/ worked once not sure now.  https://github.com/CarlFK/dvsmon   (easy!)

#### richard

  * django site - https://github.com/willkg/richard
  * fabric script I use to deploy - https://github.com/CarlFK/richard-deploy