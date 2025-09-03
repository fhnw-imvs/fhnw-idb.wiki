## Buy
* https://www.raspberrypi.org/products/raspberry-pi-zero-w/ (~15$)

## Remarks
Setting up a Pi is more complex than with a microcontroller. The route via Wi-Fi, either in the home network or with a mobile hotspot, is easier than a direct connection via a USB cable.

Choose a simple way first. Make sure that both devices are ultimately on the same Wi-Fi network so that they can communicate with each other. Another Wi-Fi network can be added to the Pi at any time.

## Setup

### **1. Flash Raspberry Pi OS (Bookworm) onto an SD Card**
1. **Download the Raspberry Pi Imager** from [here](https://www.raspberrypi.com/software/).
2. Insert your microSD card into your computer.
3. Open Raspberry Pi Imager and select:
   - **Raspberry Pi Model:** Raspberry Pi Zero 2 W
   - **Operating System:** Raspberry Pi OS Lite (Bookworm, 32-bit), Look under "Raspberry Pi OS (other)"
   - **Storage:** Select your SD card.
4. Click button *Continue* and configure clicking *Edit settings*:
   - **Username and password**
   - **Set Wi-Fi SSID and Password** (For your mobile hotspot)
   - Under Services: **Enable SSH** (Use password or public key authentication)
   - Optional: **Set hostname** (e.g., `pi-zero`)
5. Click **Write** to flash the OS.
---

### **2. Boot the Raspberry Pi and Connect via SSH**
1. Check that your mobile hotspot is activated.
2. Connect **your computer to the same hotspot.**
3. Insert the SD card into the **Raspberry Pi Zero W**.
4. Power it on using a **USB cable** connected to a power adapter or computer.
5. **Be patient. This step can initially take several minutes.**  
   Use the mobile hotspot from step 1 to check connected devices or use 
   - [mDNS](https://www.raspberrypi.com/documentation/computers/remote-access.html#resolve-raspberrypi-local-with-mdns) and 
     ```bash
     ping raspberrypi.local
     ```
     or the hostname you set during the flash process.
   - an [IP scanner](https://www.raspberrypi.com/documentation/computers/remote-access.html#find-devices-with-nmap) app to find the **Raspberry Pi’s IP**.
6. Connect via SSH from your computer or phone:
   ```bash
   ssh pi@<IP_ADDRESS>
   ```
   - **Default hostname:** `raspberrypi`
   - **Default username:** `pi`
   - **Default password:** `raspberry`

---

### **3. Update and Configure the System**
1. Update system packages:
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
2. If you want to reconfigure some system parameters, open **Raspberry Pi Config**:
   ```bash
   sudo raspi-config
   ```
   - Change password
   - Set the correct timezone
   - Enable interfaces (I2C, SPI, etc.) if needed

**Now, the Raspberry Pi Zero W is ready!**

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