# Welcome to the CTAG multi-audio IO wiki!

Here you can find information regarding CTAG audio cards (FACE and BEAST) in combination with **ALSA drivers** (native Linux audio backend).

## Getting Started

### SD card image
A ready-to-use Debian based **SD card** image can be found [here](https://github.com/ctag-fh-kiel/bela-ctag/releases). The image includes JACK, SuperCollider and other useful tools.

Instructions how to flash the image to a SD card can be found in the [BeagleBoard Wiki](http://beagleboard.org/getting-started).

### Network
If the BeagleBone is connected to a machine via USB, the machine should get an IP address via the DHCP server running on the BeagleBone. The IP address of the BeagleBone is 192.168.7.2.
A connection to the BeagleBone can be established using ssh. The username is **debian** and the password **temppwd**.

### Loading of ALSA drivers
The audio card drivers (i.e. kernel modules) have to be loaded via a [device tree overlay](https://elinux.org/Device_Tree_Reference), which configures the audio card drivers. 
There are two different device tree overlays for the FACE version (8 channels) and BEAST version (16 channels).
The file names of the dt overlays are BB-CTAG-SW-8CH-00A0.dtbo and BB-CTAG-SW-16CH-00A0.dtbo for the FACE and BEAST respectively.

Scripts are provided to reset audio codec(s) and correctly load required drivers:

`sudo ./load-ctag-face-8ch-drivers.sh`

or

`sudo ./load-ctag-beast-16ch-drivers.sh`

depending on your audio capes.

After the device tree or rather the drivers have been loaded, the audio card can be displayed via `aplay -l`. Now the audio card can be used like any other audio card under GNU/Linux.

### Run application using audio card
The audio channels of the audio card can be accessed via ALSA hardware interface (i.e. hw:0). Every application (with ALSA support) can use the audio card now. In the SD card image, there is only a single audio card available. Hence, every audio application should automatically select a CTAG audio card as audio backend.

### Testing
ALSA provides several test tools for audio cards. To test the audio card **speaker-test** can be used. speaker-test generates a test signal (e.g. sine with specific frequency) and outputs the test signal on a **single** channel for a specific duration, e.g.

`speaker-test -D hw:0 -c 8 -r 48000 -t sine -f 1000`

Furthermore the SD card image includes a multi-channel delay example project based on DSPatch. The multi-channel delay can be started with **/home/debian/multichannel-delay.sh**. This is also a good starting point for developing own ALSA applications.

### Useful resources
* [BeagleBone Black Wiki](https://elinux.org/Beagleboard:BeagleBoneBlack) 
* [Debian ALSA Wiki](https://wiki.debian.org/ALSA)
* [Building JACK and SuperCollider from Source](https://supercollider.github.io/development/building-beagleboneblack)
