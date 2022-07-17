# Introduction

```
Transmitter hunting (also known as T-hunting, fox hunting, bunny hunting, and bunny chasing), is an activity wherein participants use
radio direction finding techniques to locate one or more radio transmitters hidden within a designated search area. This activity is most popular among amateur radio enthusiasts, and one organized sport variation is known as amateur radio direction finding. --- Wikipedia
```
Radio beacons used in transmitter Hunting are often simple low power transmitters sending a pre-recorded message (voice or CW) at pre-defined intervals. But what if we make the beacon smarter and give it the will and smarts not to be easily found. Smarts that include being aware of its environment and the ability to react to any changes in it. We would refer to these as Ducks with finding them called DuckHunts. Thus the HASduck concept
was born.

# Configure
A default configuration is included for HASduck to behave as a simple beacon sending one group of commands starting with the message
“Quack Quack Quack” every ten seconds for one hour using N0CALL-99 or the call/handle you setup with `./HASviolet duck config`

We can change the “duck behavior” within HASduck config which writes to a JSON config file `HASduck.json`. Before we run the config, you need to understand the five simple commands used in setting the ducks behavior;

* **message** is the text you want to send
* **interval** is how many seconds between re-transmission of message
* **trigger** is an event you can set that leads to an action. The command has two arguments of type and value. Types include;
  * **none** does nothing for the duration of the workload. Value 0 is assigned
  * **gps** changes in location (duck moved) or some other gps value
  * **bluetooth** is detection of any or specific BLE signal
  * **wifi** is detection of any or specific WiFi signal
  * **custom** as written by yourself
* **action** is taken when the trigger has been tripped. Action has one argument which could be
  * **next** which runs a new group of commands
  * **reset** which re-runs the last set of commands
  * **quit** which stops beaconing altogether
* **duration** is time-out in seconds for the current group of commands

NOTE: Triggers remain under development as of this release and will be made available as plug-ins. For now trigger needs to remain none as type and 0 for value. Only one group of commands is supported.
