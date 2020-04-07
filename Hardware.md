![PiNode-XMR logo](https://github.com/shermand100/pinode-xmr/blob/master/Screenshots/PiNode-XMR%20logo.jpg)

# Hardware

The creation of the PiNode-XMR self install script has now allowed the project to break free of the limitations of the Raspberry Pi platform.

As of April 2020 PiNode-XMR can be built on top of any ARM based single board computer running [Armbian's Debian Buster OS](https://dl.armbian.com/) *(link to Armbian official download site)* or [Raspbian Buster](https://www.raspberrypi.org/downloads/). Where possible, as the project runs 'headless' the minimal or lite versions were used.

### Confirmed

| Device          | Base disk Image | Tested?|   Status  | Build time        | Notes |
| :--------------:| :-------------: |:------:| :------:  |:-----------------:|:-----:|
| Raspberry Pi 3b+| [Raspbian Buster lite 2020-02-13](https://www.raspberrypi.org/downloads/raspbian/)   | ✅ | ✅ |Approx 8hrs|        |
| Raspberry Pi 4  | [Raspbian Buster lite 2020-02-13](https://www.raspberrypi.org/downloads/raspbian/)   | ✅ | ✅ |Approx 4hrs|         |
| Odroid XU4      | [Buster_current_5.4.28_minimal](https://dl.armbian.com/odroidxu4/) | ✅ | ✅ |Approx 4hrs|    |
| Orange Pi Plus 2E| [buster_current](https://dl.armbian.com/orangepiplus2e/)  | ✅  | ✅ | Approx 4-6 hours  | Community tested by @dalecooper  |


### Also Compatible (but so far untested)

Devices with less than 2GB RAM may still be compatible if augmented with a 2GB swap-file. You will be given the opportunity to create this swap file during installation.

The following list of devices will require members of the community to participate in the testing and feedback process. The goal is to move devices from the table below to the confirmed table above.


| Device          | Base disk Image | Tested?|   Status  | Build time        | Notes |
| :--------------:| :-------------: |:------:| :------:  |:-----------------:|:-----:|
| Pine A64-LTS    | [buster_current](https://dl.armbian.com/pine64/)  | PENDING| ❓        |❓                 |     |
| Rock 64 | [buster_current](https://dl.armbian.com/rock64/)  | PENDING| ❓        |❓                 |     |
| Le Potato| [buster_current_minimal](https://dl.armbian.com/lepotato/)  | PENDING| ❓        |❓                 |     |
| Banana Pi M64| [buster_current_minimal](https://dl.armbian.com/bananapim64/)  | PENDING| ❓        |❓                 |     |
| Odroid C2 | [buster_current_minimal](https://dl.armbian.com/odroidc2/)  | PENDING| ❓        |❓                 |     |
| Rock Pi 4B| [buster_current](https://dl.armbian.com/rockpi-4b/)  | PENDING| ❓        |❓                 |     |
| NanoPC-T3 Plus| [buster](https://dl.armbian.com/nanopct3plus/)  | PENDING| ❓        |❓                 | Legacy base images listed    |
|Asus Tinkerboard| [buster_current_minimal](https://dl.armbian.com/tinkerboard/)  | PENDING| ❓        |❓                 |     |


#### I'd love to hear from other users of their installation experience. Including devices not listed above or variants of. If you would like to contribute by being a tester please see [https://github.com/shermand100/pinode-xmr/issues/17](https://github.com/shermand100/pinode-xmr/issues/17) and leave your results there as a comment or the usual means via the PiNode-XMR [Reddit](https://www.reddit.com/r/pinode/) or [telegram](t.me/PiNodeXMR)

