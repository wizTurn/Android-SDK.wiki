In this page, jargon used commonly in BT(Blueooth) or BLE(Bluetooth Low Energy) will be explained as simple as it can be.

##### BLE(Bluetooth Low Energy) or Bluetooth Smart
Bluetooth low energy (Bluetooth LE, BLE, marketed as Bluetooth Smart) is a wireless personal area network technology designed and marketed by the Bluetooth Special Interest Group aimed at novel applications in the healthcare, fitness, beacons, security, and home entertainment industries. Compared to Classic Bluetooth, Bluetooth Smart is intended to provide considerably reduced power consumption and cost while maintaining a similar communication range.

referenced from [Wikipedia](http://en.wikipedia.org/wiki/Bluetooth_low_energy)


##### Peripheral or Peripheral role
BLE device is said to have peripheral role if it broadcasts its advertisement signal around. It radiate wireless radio frequency around and the behavior is called advertising.


##### Central or Central role
A wireless device which can receive advertisement signal from nearby peripherals. Since android smartphones, since Lollipop, can be either peripheral or central.


##### RSSI(Received Signal Strength Indicator)
Indicator how strong the advertisement signal is. The bigger RSSI is, The strong the advertisement signal is.

Unit : dBm


##### TxPower(Transmission Power)
Strength of advertisement signal from peripherals measured in 1 meter.

Unit : dBm


##### Advertising frequency(Time interval)
This indicates how many signals a peripheral radiates per a second.

Unit : Hz

##### UUID(Universally unique identifier)
A universally unique identifier (UUID) is an identifier standard used in software construction. A UUID is simply a 128-bit value. The meaning of each bit is defined by any of several variants.

For human-readable display, many systems use a canonical format using hexadecimal text with inserted hyphen characters. For example:

de305d54-75b4-431b-adb2-eb6b9e546013
The intent of UUIDs is to enable distributed systems to uniquely identify information without significant central coordination. In this context the word unique should be taken to mean "practically unique" rather than "guaranteed unique". Since the identifiers have a finite size, it is possible for two differing items to share the same identifier. This is a form of hash collision. The identifier size and generation process need to be selected so as to make this sufficiently improbable in practice. Anyone can create a UUID and use it to identify something with reasonable confidence that the same identifier will never be unintentionally created by anyone to identify something else. Information labeled with UUIDs can therefore be later combined into a single database without needing to resolve identifier (ID) conflicts.

Adoption of UUIDs is widespread with many computing platforms providing support for generating UUIDs and for parsing/generating their textual representation.

referenced from [Wikipedia](http://en.wikipedia.org/wiki/Universally_unique_identifier)

##### Major

##### Minor 