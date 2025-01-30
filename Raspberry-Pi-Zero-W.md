## Buy
* https://www.raspberrypi.org/products/raspberry-pi-zero-w/ (~15$)

## Remarks
Setting up a Pi is more complex than with a microcontroller. The route via Wi-Fi, either in the home network or with a mobile hotspot, is easier than a direct connection via a USB cable.

Choose a simple way first. Make sure that both devices are ultimately on the same Wi-Fi network so that they can communicate with each other. Another Wi-Fi network can be added to the Pi at any time.

## Setup
### Create a bootable SD card

Please check first the [Install an operating system](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system) from Raspberry Pi Documentation. **It is always up to date.**

#### Download Raspberry Pi Imager
- Download the [Raspberry Pi Imager](https://www.raspberrypi.org/downloads/) tool and install it

#### Download and Flash IMG
Use the Raspberry Pi Imager to download and create a bootable SD card
- Insert an SD card to your computer
- Launch the _Raspberry Pi Imager_ tool
- Choose OS _Raspberry Pi OS (other)_ > __Raspberry Pi OS Lite (32-bit)__
- Choose SD Card
- Open the configuration to setup SSH, Wifi, ...
- Flash the (zipped) Raspbian Lite IMG to the SD card
- Remove and re-insert the SD card to your computer
- There should now be a disk drive named _bootfs_

Further information can be found in the official documentation, see [Install using Imager](https://www.raspberrypi.com/documentation/computers/getting-started.html#raspberry-pi-imager).

#### Enable SSH (if not done in step 1)
Create an _ssh_ marker file on the SD card
- The following file will enable _sshd_, the SSH daemon, on the Raspberry Pi
- Navigate to the disk drive named _bootfs_ and create an empty file named _ssh_ with<pre>
    $ cd /Volumes/bootfs
    $ touch ssh</pre>
    or on Windows, assuming the _bootfs_ drive is _E:_<pre>
    C:\> E:
    E:\> type nul > ssh</pre>
- Note: once _sshd_ is enabled, the Raspberry Pi will remove the _ssh_ file

#### Enable RNDIS (optional)
Edit configuration files on the SD card. The SD card must be inserted in your host computer.
Follow these [instructions](https://forums.raspberrypi.com/viewtopic.php?t=376578) on how to configure a headless Raspberry Pi.

#### Configure Wi-Fi (if not done in step 1)
**WARNING**: _wpa_supplicant.conf_ is not supported on _bookworm_ and higher OS-releases.

- On the disk drive named _bootfs_, create a file named _wpa_supplicant.conf_<pre>
    $ cd /Volumes/bootfs
    $ nano wpa_supplicant.conf
- For file content and options, see [Configure Wi-Fi](#configure-wi-fi)

#### Connect the USB
- Insert the SD card into the Raspberry Pi (it is the Pi's "hard disk")
- Connect the USB cable, use the **left USB connector** on the Raspberry Pi
- Be patience; depending on the Raspberry Pi model the initial boot and configuration **may take a few minutes and a few reboots**.

### Get USB access from Windows
#### Install RNDIS driver on Windows
- Download https://modclouddownloadprod.blob.core.windows.net/shared/mod-duo-rndis.zip<br/>
  (see https://forum.moddevices.com/t/rndis-driver-for-windows-10/299)
- Open device management (_WINDOWS-R_, type _cmd_, _RETURN_, type _devmgmt.msc_, _RETURN_)
- Find the new USB device in the device tree (e.g. COM3, usually showing a warning)
- Right click the USB device, click _Update driver software..._
- Choose _Install from disk_, select the _mod-duo-rndis.zip_ downloaded above
- The USB device should now show up as an _RNDIS_ device

#### Install Bonjour 3.x on Windows
- Download iTunes installer https://www.apple.com/itunes/download/win64
- Unpack the installer EXE/ZIP, find the _Bonjour64.msi_ installer inside
- Run _Bonjour64.msi_, select Bonjour uninstall old version
- Run _Bonjour64.msi_, select Bonjour install *3.0*

#### Share Internet to RNDIS
- _Wi-Fi > Properties > Sharing > [✓] Allow_

### Get USB access from Mac
#### Share Internet to RNDIS
- _System Preferences > Sharing > [✓] Internet_
- _Sharing_ > Share your connection from: _Wi-Fi_ to computers using _RNDIS Ethernet Gadget_

### Get USB access from Linux
#### Share Internet to RNDIS
- https://superuser.com/questions/1150562/how-to-connect-to-a-raspberry-pi-zero-to-an-ubuntu-laptop-by-usb/1219319#1219319

### Find your Pi
Further information can be found in the official documentation, see [Find the IP address of your Raspberry Pi](https://www.raspberrypi.com/documentation/computers/remote-access.html#ip-address).

To find your Pi Zero via USB (if Internet Sharing is enabled), type

    $ dns-sd -G v4 raspberrypi.local

Or, use _ifconfig_ (or _ipconfig_ on Windows) you find the local IP prefix, e.g. 192.168.0.

    $ ifconfig
    en0: flags…
        ether…
        inet6…
        inet 192.168.0.23
        …

Then use [nmap](https://nmap.org/download.html) to scan the subnet for open ssh ports (port=22), e.g.

> Note: make sure port scanning is fine with the local network admin, e.g. at FHNW it's not allowed.

    $ nmap -A -p22 192.168.0.23/24
    Nmap scan report for 192.168.0.42
    …
    ORT    STATE SERVICE VERSION
    22/tcp open  ssh     OpenSSH 8.4p1 Raspbian 5+b1 (protocol 2.0)

Be patient - and it is possible that your new device is not found on the first run. Search for an entry from the **Raspbian** OS.

> Note: If nmap returns just your device, use `sudo`:

    $ sudo nmap -A -p22 192.168.0.23/24
    Nmap scan report for 192.168.0.42
    …
    ORT    STATE SERVICE VERSION
    22/tcp open  ssh     OpenSSH 8.4p1 Raspbian 5+b1 (protocol 2.0)

### Access your Pi
With _ssh_ (or [PuTTY](http://www.putty.org/) on Windows), default password _raspberry_

    $ ssh pi@192.168.0.42

Or, via USB, if there's only one Pi

    $ ssh pi@raspberrypi.local

Or [via FTDI Serial](http://makezine.com/2014/02/28/talking-to-the-raspberry-pis-serial-console-with-an-ftdi-breakout-board/) (up to Pi 2, or with [this fix for Pi 3](http://spellfoundry.com/2016/05/29/configuring-gpio-serial-port-raspbian-jessie-including-pi-3/)).

    3V3 (!), Pin 6 = GND, 8 = TX, 10 = RX

### Remotely access your Pi

Use a relay service like [Ngrok](https://ngrok.com/), [Pagekite](https://pagekite.net/) or [Yaler.net](http://yaler.net).

### Configure Wi-Fi
https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md

Open the Wi-Fi config file _wpa_supplicant.conf_ (or create it on the SD card)

    $ sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

The file should contain the following content (using your credentials)

    country=UK
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1

    network={
        ssid="MY_SSID"
        psk="MY_PASSWORD"
        key_mgmt=WPA-PSK
    }

Consider using the hashed version of psk, see output of

    $ sudo wpa_passphrase 'MY_SSID' 'MY_PASSWORD'

To activate the new config, type

    $ sudo ifconfig wlan0 up

### Configure interface priorities

To display the priority metric, use

    $ route -n

To change the priority metric (here wlan0 before usb0), type

    $ sudo nano /etc/dhcpcd.conf

    interface wlan0
        metric 200

    interface usb0
        metric 300

### Get the MAC Address

<pre>$ cat /sys/class/net/wlan0/address</pre>

### Install git
#### Install the git client
    $ sudo apt-get update
    $ sudo apt-get install git
    $ git

#### Configure git user
    $ git config --global user.email "USER_EMAIL"
    $ git config --global user.name "USER_NAME"

#### Create an SSH key
    $ ssh-keygen -t rsa -b 4096 -C "USER_EMAIL"
    $ eval "$(ssh-agent -s)"
    $ cat ~/.ssh/id_rsa.pub

#### Register the key
- Go to https://github.com/settings/keys<pre>
    User Icon > Settings > SSH and GPG keys > New SSH key > {Paste SSH key}</pre>

#### Store the key
    $ sudo apt-get install keychain
    $ keychain ~/.ssh/id_rsa
    $ . ~/.keychain/$HOSTNAME-sh

(Until next reboot)

## Tools
### SCP
#### Copy a file from the computer to the Pi
    $ scp -P 22 LOCAL_FILE pi@RASPI_IP:RASPI_PATH

#### Copy a file from the Pi to the computer
    $ scp -P 22 pi@RASPI_IP:RASPI_FILE LOCAL_PATH

## Code
### Java
#### Install
* https://www.raspberrypi.org/blog/oracle-java-on-raspberry-pi/<pre>
    $ sudo apt-get update && sudo apt-get install oracle-java7-jdk</pre>
* Optional: <pre>$ sudo apt-get install maven</pre>

#### Libraries & Examples
* http://pi4j.com/ (wiringPi wrapper in Java)<pre>
    $ curl -s get.pi4j.com | sudo bash</pre>
* http://pi4j.com/example/serial.html
* http://pi4j.com/example/control.html
### Javascript with Node.js
* https://nodejs.org/
#### Install Node.js
* Get the latest LTS (long term support) version from https://nodejs.org/en/download/ e.g. v10.15.3
* Or use a previous version from https://nodejs.org/en/download/releases/ (for compatibility)
* Use the following commands with the selected version, e.g. for v10.15.3<pre>
    $ wget https://nodejs.org/dist/v10.15.3/node-v10.15.3-linux-armv6l.tar.gz
    $ tar -xzf node-v10.15.3-linux-armv6l.tar.gz
    $ cd node-v10.15.3-linux-armv6l/
    $ sudo cp -R * /usr/local/
    $ node -v
    v10.15.3</pre>

#### Install Noble (BLE Central)
* Update _apt-get_ with<pre>
    $ sudo apt-get update</pre>
* Install prerequisites with<pre>
    $ sudo apt-get install bluetooth bluez libbluetooth-dev libudev-dev</pre>
* Install the [abandonware fork](https://github.com/abandonware/noble) of _noble_ with<pre>
    $ npm install @abandonware/noble</pre>

#### Libraries & Examples
* https://www.npmjs.com/package/rpi-gpio
* https://nodejs.org/api/stream.html
* https://github.com/abandonware/noble (BLE Central)
* https://github.com/abandonware/bleno (BLE Peripheral)
### Python
* https://www.raspberrypi.org/documentation/linux/software/python.md (Installing Python packages)
* https://github.com/RPi-Distro/python-gpiozero
* https://github.com/Seeed-Studio/grove.py
* http://www.bluez.org/ (BLE)
### C
* http://wiringpi.com/
* https://github.com/tamberg/fhnw-syspr

## Pinout
* https://pinout.xyz/
* https://pinout.xyz/pinout/uart
* https://pinout.xyz/pinout/wiringpi

## Resources
* https://www.raspberrypi.org/products/raspberry-pi-zero-w/
* https://learn.adafruit.com/series/learn-raspberry-pi
* http://www.tamberg.org/fhnw/2019/Syspr00Einfuehrung.pdf (p.21 ff.)