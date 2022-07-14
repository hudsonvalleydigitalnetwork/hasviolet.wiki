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
* you will get the following screen
```
      -===- HASviolet Config Tool -===- 
 
  - - - - - - - - - - - - - - - - - - - - -
  1     Change my Call / Handle  NOCALL
  2              Change my SSID  99
  3            Change my Beacon  quack quack
  4   Change dest Call / Handle  BEACON
  5            Change dest SSID  99
  - - - - - - - - - - - - - - - - - - - - -
 11                Change Radio  RFM9X
 12       Change Frequency (Hz)  911250000
 13       Change Transmit Power  10
 14                Change Modem  0
 15       Change Bandwidth (Hz)  125000
 16        Change Spread Factor  7
 17          Change Coding Rate  8
  - - - - - - - - - - - - - - - - - - - - -
 40      Show current HASviolet.json 
 41  Generate ModemRegister settings 
  - - - - - - - - - - - - - - - - - - - - -
 51  Write changes to hasVIOLET.json 
  - - - - - - - - - - - - - - - - - - - - -
 99           About HASviolet-config 
  0                     Exit program 
 
Select menu item: 
```

* Options 1 and 2 change the nodename/callsign and SSID respectively
* Select 51 to save then 0 to exit

# Quick Start

# Web UI (Experimental)