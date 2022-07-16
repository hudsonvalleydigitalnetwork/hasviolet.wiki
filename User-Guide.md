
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


## Web UI (Beta)

![hasviolet_ui.png](https://github.com/hudsonvalleydigitalnetwork/hasviolet/blob/master/docs/hasviolet_ui.png)

### Overview
A WebUI is available. To install it run **HASViolet websox install**. A web SSL daemon listening on port 8000 is installed under systemd. **HASviolet websox stop**, **HASviolet websox start**, **HASviolet websox remove** can be used to stop/start/remove the server respectively.

When a new client connects the following occur in order;
- Client is served **HASviolet_LOGIN.html** made pretty with **HASviolet_LOGIN.css**
- Client is required to authenticate using ID/password in **HASviolet.pwf** file
- Once authenticated, the client is redirected to the Dashboard **HASviolet_INDEX.html** made pretty with **HASviolet_INDEX.css**.
- After the page is made pretty, **HASviolet_INDEX.html** tells the browser to load javascript from **HASviolet.js** 
- Javascript instructs the client to the server and load **HASviolet.json**

### Server flow

The server runs two async processes;

- Tornado Web Framework providing web and websocket services
- LoRa Transceiver function (HASviolet)

When HASviolet sees a LoRa packet, it captures the message and sends a WebSocket client broadcast. When a TX request comes from the browser (client) via WebSockets, **HASit.transmit** function is called, transmits the LoRa packet and then trips a conditional inner-loop to restart recieving. We also use this trick if we want to change channels from the client which includes frequency, spreadfactor, coding, and bandwidth.

### Functions

### SSL Certificate and Key
The framework uses SSLv3/TLS only. A untrusted self-signed certificate and server key are provided **HASviolet.crt** and **HASviolet.key**, respectively. But it is HIGHLY RECOMMENDED these be replaced with your own trusted credentials. Know until you have done that you will see (harmless) iostream errors from the websocket server like the following.

`[SSL: SSLV3_ALERT_CERTIFICATE_UNKNOWN] sslv3 alert certificate unknown (_ssl.c:852)`

#### User Authentication
**HASviolet.pwf** is a password file that stores ID and password pairs. An account management program is included called **HASviolet_account.py** to generate your own ID and password pairs into the password file. Passwords are stored as hashes to protect them. The password file is pre-populated with three ID:Password pairs provided as examples only and should be immediately replaced using the account program.

### Front-end

While initial login screen directed to **HASviolet_LOGIN.htm**` uses minimal glitz with **HASviolet_LOGIN.css** once logged into **HASviolet_INDEX.html** the corresponding **HASviolet_INDEX.css** makes the WebUI shine. The CSS file is commented into sections that reference the grid containers they serve. The Tuner-Container CSS is the most complex out of all the sections. To best grasp CSS use start with reviewing the Button and Controls CSS sections. They serve the radio-controls, cmd-controls, and msg-control containers.

Once logged in, Javascript code **HASviolet_INDEX.js**is loaded and run by the browser. To see it in action on the browser, after loading the web page (in Chrome) right click on empty page space and select **Inspect** then click on the **Console tab** The code generates alot of console.log info here.

An annoying thing all browsers do is look for a **favicon.ico** file. The file is a small image icon  that some sites host and is displayed in your browser tab with  the title of the web page. I created one cause I go tired of seeing an error in the Browser inspect console while I was building the app.  If you want to create your own FAVICON.ICO, easiest way is from the following website that generates them.

https://www.favicon.cc/
