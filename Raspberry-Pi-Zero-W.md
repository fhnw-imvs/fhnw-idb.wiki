## Buy
* https://www.raspberrypi.org/products/raspberry-pi-zero-w/ (~15$)

## Remarks
Setting up a Pi is more complex than with a microcontroller. The route via Wi-Fi, either in the home network or with a mobile hotspot, is easier than a direct connection via a USB cable.

Choose a simple way first. Make sure that both devices are ultimately on the same Wi-Fi network so that they can communicate with each other. Another Wi-Fi network can be added to the Pi at any time.

Here’s a step-by-step guide to setting up a **Raspberry Pi Zero W** using **Raspberry Pi OS (Bookworm)** and connecting it to a **mobile hotspot**:

## Setup

### **1. Flash Raspberry Pi OS (Bookworm) onto an SD Card**
1. **Download the Raspberry Pi Imager** from [[here](https://www.raspberrypi.com/software/)](https://www.raspberrypi.com/software/).
2. Insert your microSD card into your computer.
3. Open Raspberry Pi Imager and select:
   - **Operating System:** Raspberry Pi OS Lite (Bookworm, 32-bit)
   - **Storage:** Select your SD card.
4. Click the ⚙️ (Advanced Settings) and configure:
   - **Enable SSH** (Use password or public key authentication)
   - **Set Wi-Fi SSID and Password** (For your mobile hotspot)
   - **Set hostname** (e.g., `pi-zero`)
5. Click **Write** to flash the OS.

---

### **2. Configure Wi-Fi for Mobile Hotspot**
Since Bookworm uses **NetworkManager**, we need to manually configure the connection:

#### Preconfigure Wi-Fi Before Boot (Headless Setup)**
If you enabled Wi-Fi during the imaging process, skip this step. Otherwise:
1. **Remove and reinsert the SD card** into your computer after flashing.
2. Navigate to the `boot` partition.
3. Create a new file:  
   ```
   system-connections/my-hotspot.nmconnection
   ```
4. Add the following content (**replace `Your_Hotspot_SSID` and `Your_Password`**):
   ```
   [connection]
   id=my-hotspot
   type=wifi

   [wifi]
   mode=infrastructure
   ssid=Your_Hotspot_SSID

   [wifi-security]
   key-mgmt=wpa-psk
   psk=Your_Password

   [ipv4]
   method=auto

   [ipv6]
   method=ignore
   ```
5. **Set correct permissions (when in the Pi):**
   ```bash
   sudo chmod 600 /etc/NetworkManager/system-connections/my-hotspot.nmconnection
   ```
6. **Restart NetworkManager:**
   ```bash
   sudo systemctl restart NetworkManager
   ```

---

### **3. Boot the Raspberry Pi and Connect via SSH**
1. Insert the SD card into the **Raspberry Pi Zero W**.
2. Power it on using a **USB cable** connected to a power adapter or computer.
3. Use a mobile hotspot to check connected devices or use an IP scanner app to find the **Raspberry Pi’s IP**.
4. Connect via SSH from your computer or phone:
   ```bash
   ssh pi@<IP_ADDRESS>
   ```
   - **Default username:** `pi`
   - **Default password:** `raspberry`

---

### **4. Update and Configure the System**
1. Update system packages:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
2. Open **Raspberry Pi Config**:
   ```bash
   sudo raspi-config
   ```
   - Change password
   - Set the correct timezone
   - Enable interfaces (I2C, SPI, etc.) if needed

## Setup
### Create a bootable SD card

Please check first [Install an operating system](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system) from Raspberry Pi Documentation. **It is always up to date.**

#### Download Raspberry Pi Imager
- Download the [Raspberry Pi Imager](https://www.raspberrypi.org/downloads/) tool and install it

#### Download and Flash IMG
Use the Raspberry Pi Imager to download and create a bootable SD card
- Insert an SD card to your computer
- Launch the _Raspberry Pi Imager_ tool
- Choose OS _Raspberry Pi OS (other)_ > __Raspberry Pi OS Lite (32-bit)__
- Choose SD Card
- Open the configuration to **setup and enable SSH, Wifi**, ...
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
### Python
* https://www.raspberrypi.org/documentation/linux/software/python.md (Installing Python packages)
* https://github.com/RPi-Distro/python-gpiozero
* https://github.com/Seeed-Studio/grove.py
* http://www.bluez.org/ (BLE)

## Pinout
* https://pinout.xyz/
* https://pinout.xyz/pinout/uart
* https://pinout.xyz/pinout/wiringpi

## Resources
* https://www.raspberrypi.org/products/raspberry-pi-zero-w/
* https://learn.adafruit.com/series/learn-raspberry-pi