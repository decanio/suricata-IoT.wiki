Welcome to the suricata-IoT wiki!

This repository contains extensions to the Suricata IDS/IPS/NSM to support Internet of Things (IoT) protocols, platforms and devices.

Extensions found here currently include support for the following:

## Protocols

+ 802.15.4 protocol decode
+ ZigBee protocol decode
+ 6LoWPAN protocol decode

## Platforms:
+ Raspberry Pi w/ OpenLabs 2.4Ghz 802.15.4 radio
+ Itron Riva w/ Riva RF 900Mhz OpenWay 802.15.4 radio

## Setting up Suricata IoT on Raspberry Pi

Surcata has been built and tested on both the Raspberry Pi 2 and Raspberry Pi 3 boards running the Raspbian OS using the [OpenLabs Raspberry Pi 802.15.4 radio](http://openlabs.co/OSHW/Raspberry-Pi-802.15.4-radio).

A picture of the Raspberry Pi with the OpenLabs radio installed can be found [here](https://goo.gl/photos/Gr1hqFieQ25DzXts9).

The Suricata setup on the Raspberry Pi with the OpenLabs 802.15.4 radio monitors raw 802.15.4 packets delivered to suricata from the network stack.  Suricata is able to decode the 802.15.4 packets containing both the ZigBee protocol or alternatively IPv6 carried over the 6LoWPAN encapsulation.

ZigBee carries network packets that generally do not contain IP packets.  Suricata has been extended to decode ZigBee packets and track flows between ZigBee endpoints.  Suricata's eve-log logging facility will log ZigBee flows in a manner similar to IP flows.  The ability to write rules against ZigBee traffic is being developed but has not yet been completed to the point where I'm making it available in this github repository.

6LoWPAN is an adaption layer that enables carrying IPv6 traffic over an 802.15.4 radio network.  With the addition of the ability to decode 6LoWPAN traffic all of suricata's IPv6 capabilities become available over a 6LoWPAN packet network.

### Building a Linux kernel for the Raspberry Pi with OpenLabs 802.15.4 radio support

The Linux kernel delivered with Raspbian does not properly support the OpenLabs 802.15.4 radio with a working network stack.  To get things to work requires cross compiling a more up-to-date kernel and installing it on the Raspberry Pi.

Follow the instructions here [https://github.com/RIOT-OS/RIOT/wiki/How-to-install-6LoWPAN-Linux-Kernel-on-Raspberry-Pi](https://github.com/RIOT-OS/RIOT/wiki/How-to-install-6LoWPAN-Linux-Kernel-on-Raspberry-Pi) to build an install the required kernel.

### Building Suricata for the Raspberry Pi

Log into your Raspberry Pi running your newly installed kernel.

Prepare your Raspberry Pi's build environment using:

    sudo apt-get -y install libpcre3 libpcre3-dbg libpcre3-dev \
    build-essential autoconf automake libtool libpcap-dev libnet1-dev \
    libyaml-0-2 libyaml-dev pkg-config zlib1g zlib1g-dev libcap-ng-dev libcap-ng0 \
    make libmagic-dev libjansson-dev

    sudo apt-get install git-core

Now download the suricata source code from this repository using:

    git clone -b feature/IoT-v7 git@github.com:decanio/suricata-IoT.git

Now build the code:

    cd suricata-IoTgit
    git clone https://github.com/OISF/libhtp
    ./autogen.sh
    ./configure
    make

And finally install suricata and along with a full configuration:

    sudo make install-full
    sudo ldconfig

To prepare the 802.15.4 radio for monitoring perform the following steps:

    sudo iwpan phy phy0 set channel 0 11
    sudo iwpan dev wpan0 del
    sudo iwpan phy phy0 interface add mon0 type monitor
    sudo ifconfig mon0 up promisc

Alternatively, I've created a startup.sh script I use to avoid running these commands repeatedly containing the following:

    #!/bin/sh
    iwpan phy phy0 set channel 0 11
    iwpan dev wpan0 del
    iwpan phy phy0 interface add mon0 type monitor
    ifconfig mon0 up promisc

which can be run with:

    sudo ./startup.sh

Now to run suricata capturing packets from the 802.15.4 radio mon0 monitoring interface we created use:

    suricata -c suricata/suricata.yaml --pcap=mon0 --runmode=single



## Setting up Suricata IoT on the [Itron Riva](https://itronriva.com/)

A picture of a small network of Itron Riva boards can be found [here](https://goo.gl/photos/ZjNTkjpnfr19Hyv38).


