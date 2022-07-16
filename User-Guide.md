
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

* Once installed run the configuration tool

```
./HASviolet config
```
* In the screen that follows you will need to assign the node a name and a SSID. This naming
convention follows the model used in Packet Radio for AX.25 (and APRS) communications. The name
can be seven characters while the SSID should be a number from 0 to 99.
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

* Select Options 1 to change the name, then Option 2 to changed the SSID
* Select 51 to save then 0 to exit

# Quick Start

All commands are run from the `hasviolet` directory and need to be prefaced with `./`
Basic functions are supported by the `./HASviolet` script with arguments supplied

```
./HASviolet RX             Receive mode
./HASviolet TX <DEST> <MESSAGE>
                           Where <DEST> is some nodename  (ie NE2Z-15)
                           Where <MESSAGE> is your message within double qoutes  (ie "Hey now")
./HASviolet BEACON <DEST> <MESSAGE>
                           Where <DEST> is some nodename  (ie NE2Z-15)
                           Where <MESSAGE> is your message within double qoutes  (ie "Hey now")
                           Beacons <MESSAGE> for eternity every 5 seconds

./HASviolet BEACON         Send canned beacon message set via HASviolet config to BEACON-99 for eternity every 5 seconds

./HASviolet CHAT           Start interactive chat program
```
# Usage

## Background

When HASviolet was conceived, we chose simple chat exchange as an initial use case and leveraging [APRS message structures](http://www.aprs.org/doc/APRS101.PDF). We figured this would be a good starting point for easy reference in developing future use cases. An example of this in the
LoRa payload would look like:

```
VIOLET-15>NE2Z-90 | hey now
```
Where `VIOLET-15` is the source node, `NE2Z-90` is the destination node together forming the header, the vertical bar as demarc to the message.
An attempt has been made to expand into an experimental specification called XARPS. More on that in its own (section)[https://github.com/hudsonvalleydigitalnetwork/hasviolet/wiki/XARPS].

## Use Cases

The [apps directory](https://github.com/hudsonvalleydigitalnetwork/hasviolet/tree/master/apps/sensors) includes python code for use with various sensors.
