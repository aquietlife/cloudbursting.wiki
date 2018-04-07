# Installing on a Raspberry Pi

## Installing Raspian with SSH Enabled

This is unfortunately way more painful than I wish it had to be, but anyways...

As of 2/25/17, these instructions were the best:

https://gist.github.com/celeryclub/8f74c76a641310462ab3

For posterity, in case that gist goes missing...

I recommend starting with Jessie for development projects. Jessie Lite doesn't include the build tools that most projects require. It's easier to just start with them in place rather than spend a lot of time installing things.

Download the latest Raspbian image from https://www.raspberrypi.org/downloads/raspbian/.

Insert your SD card and determine where it's mounted.

```sh
diskutil list
```

Find the one that matches your SD card and unmount it.

```sh
diskutil unmountDisk [path to disk, e.g. "/dev/disk1"]
```

Burn the image to your SD card. This can take several minutes.

```sh
sudo dd bs=1m if=[path to img file, e.g. "2017-01-11-raspbian-jessie.img"] of=[path to disk]
```

Enable SSH.

```sh
# This command doesn't actually work for some reason. You have to create this separately and move it here.
touch [path to disk]/ssh
```

Eject your SD card.

```sh
diskutil eject [path to disk]
```

Connect the Raspberry Pi to your Mac via an ethernet cable and turn on internet sharing to ethernet.

Copy your public SSH key the the Pi.

```sh
cat ~/.ssh/id_rsa.pub | ssh pi@raspberrypi.local "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
# From https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server
```

Then set up basic configuration.

```sh
ssh pi@raspberrypi.local

sudo raspi-config
```

## Setting up internet sharing with Mac's Wifi

https://galem.wordpress.com/2014/10/14/configuring-the-raspberry-pi-to-share-a-macs-internet-connection/

## Setting up Pd on RPi

`sudo apt-get install pd-comport`

http://log.liminastudio.com/programming/running-puredata-on-the-raspberry-pi

http://www.fredrikolofsson.com/f0blog/?q=node/630

https://github.com/alx-s/RPi_tutorials/tree/master/OSC_python-pd

``



----

## Instructions to get things working:

### Get vim for debugging

`sudo apt-get install vim`

### Get Pd

`git clone git://github.com/umlaeute/pd-iemnet.git`

`cd pd-iemnet`

`make`

`sudo make install`

### Get library to manage OSC

`wget http://puredata.info/downloads/osc/releases/0.1/OSC-0.1.tar.gz`

`tar -xzvf OSC-0.1.tar.gz`

`cd OSC-0.1/`

`make`

`sudo make install`

### Get Repo

`git clone https://github.com/aquietlife/cloudbursting/`


## Startup tightvncserver for debugging

## Setting up VNC

`sudo apt-get install tightvncserver`

then run tightvncserver:

`tightvncserver`

set up your password then vnc into your raspberry pi:

`vnc://raspberrypi.local:5901`

https://smittytone.wordpress.com/2016/03/02/mac_remote_desktop_pi/

### Check alsamixer that USB mic/speaker work

`alsamixer`

## Run OSC server in python

`python cloudbursting/rpi/gpio-osc.py `

## Load up PD

`pd -audiodev 4 cloudbursting/rpi/cloudbursting.pd`

miyu.wav should auto load and you should be good to go!


# Old, clean up



## Running patch on RPi

```pd -stderr -nogui -verbose -audiodev 4 ~/Documents/cloudbursting/pd/cloudbursting-rpi.pd```

## Auto starting patch

Add the following line to the /etc/rc.local file:

`python cloudbursting/rpi/gpio-osc.py &`

`pd -audiodev 4 -nogui -stderr cloudbursting/rpi/cloudbursting.pd &`

Above the exit 0 line

Note the ampersand: https://www.raspberrypi.org/documentation/linux/usage/rc-local.md

```sudo vi /etc/rc.local```

## GPIO

https://learn.sparkfun.com/tutorials/raspberry-gpio

http://nyu-waverlylabs.org/rpi-gpio/

http://pi.bek.no/pd_wiringPi_GPIO/

## References

On passing values via CLI:

http://forum.pdpatchrepo.info/topic/5497/how-to-pass-a-variable-in-to-puredata

http://forum.pdpatchrepo.info/topic/5724/dollar-signs-in-objects-and-messages

http://forum.pdpatchrepo.info/topic/4020/constructing-a-parameter-list-for-soundfiler/4

Misc: 

https://puredata.info/downloads/pd-extended-0-43-3-on-raspberry-pi-raspbian-wheezy-armhf

Setting up boot scripts:

https://www.raspberrypi.org/forums/viewtopic.php?t=70520

https://www.raspberrypi.org/forums/viewtopic.php?t=162994
