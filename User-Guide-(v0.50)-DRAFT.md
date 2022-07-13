# Install

* Create Raspberry Pi OS Lite image on 4GB microSDHD card are greater size
* Login as pi, run `sudo raspi-config` and enable SSH, SPI, and i2c. Exit and reboot
* Login in as pi and run the following

```
git clone https://raw.githubusercontent.com/hudsonvalleydigitalnetwork/hasviolet
cd hasviolet
./HASviolet install
```

# Setup

* Once installed configure

```
./HASviolet config
```


* Options 1 and 2 change the nodename/callsign and SSID respectively
* Select 51 to save then 0 to exit

# Quick Start

# Web UI (Experimental)