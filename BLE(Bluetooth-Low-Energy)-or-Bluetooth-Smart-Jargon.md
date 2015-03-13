In this page, jargon used commonly in BT(Blueooth) or BLE(Bluetooth Low Energy) will be explained as simple as it can be.

##### BLE(Bluetooth Low Energy) or Bluetooth Smart
Bluetooth low energy (Bluetooth LE, BLE, marketed as Bluetooth Smart) is a wireless personal area network technology designed and marketed by the Bluetooth Special Interest Group aimed at novel applications in the healthcare, fitness, beacons, security, and home entertainment industries. Compared to Classic Bluetooth, Bluetooth Smart is intended to provide considerably reduced power consumption and cost while maintaining a similar communication range.

referenced from [Wikipedia](http://en.wikipedia.org/wiki/Bluetooth_low_energy)


##### Peripheral or Peripheral role
BLE device is said to have peripheral role if it broadcasts its advertisement signal around. It radiates wireless radio frequency around and the behavior is called advertising.


##### Central or Central role
A device which can receive advertisement signal from nearby peripherals. Android smartphones, since Lollipop, can be either peripheral or central.


##### RSSI(Received Signal Strength Indicator)
Indicator how strong the advertisement signal is. The bigger RSSI is, The strong the advertisement signal is.

Unit : dBm


##### TX Power(Transmission Power)
Literally the strength of advertisement signal when it's transmitted from peripherals.

Unit : dBm

##### Measured Power
Strength of advertisement signal from peripherals measured in 1 meter.

Unit : dBm


##### Advertising frequency(Time interval)
This indicates how many signals a peripheral radiates per a second.

Unit : Hz


##### UUID(Universally Unique Identifier)
This is a 16 byte string used to differentiate a large group of related beacons. For example, if Coca-Cola maintained a network of beacons in a chain of grocery stores, all Coca-Cola beacons would share the same UUID. This allows Coca-Cola’s dedicated smartphone app to know which beacon advertisements come from Coca-Cola-owned beacons.

Example : 
de305d54-75b4-431b-adb2-eb6b9e546013

referenced from [www.ibeacon.com](http://www.ibeacon.com/what-is-ibeacon-a-guide-to-beacons/)

##### Major
This is a 2 byte string used to distinguish a smaller subset of beacons within the larger group. For example, if Coca-Cola had four beacons in a particular grocery store, all four would have the same Major. This allows Coca-Cola to know exactly which store its customer is in.

Example :
22

referenced from [www.ibeacon.com](http://www.ibeacon.com/what-is-ibeacon-a-guide-to-beacons/)

##### Minor
This is a 2 byte string meant to identify individual beacons. Keeping with the Coca-Cola example, a beacon at the front of the store would have its own unique Minor. This allows Coca-Cola’s dedicated app to know exactly where the customer is in the store.

Example : 
2

referenced from [www.ibeacon.com](http://www.ibeacon.com/what-is-ibeacon-a-guide-to-beacons/)