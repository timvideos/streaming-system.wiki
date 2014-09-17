Grab bag of things which need to be packaged for TimVideos project;


### HDMI2USB related stuff

 * Package up "libFPGALink" - libFPGALink is toolchain for flashing / programming FPGA boards such as the Atlys.
   * See https://github.com/timvideos/HDMI2USB/wiki/libFPGALink
   * https://github.com/timvideos/HDMI2USB/blob/master/tools/flash.sh

 * Package up mithro's hdl-lint - http://github.com/mithro/hdl-lint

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