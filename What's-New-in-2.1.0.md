WIZTURN SDK is updated 2.1.0 to support new WIZTURN beacon models such as LB2030C, LB3000, LB2050.
You can find out what characteristics are supported in [Characteristics supported by Wizturn Beacons](https://github.com/wizTurn/Android-SDK/wiki/Characteristics-supported-by-Wizturn-Beacons).

In addition to characteristics which are already supported in elder pebBLE models(LB2030B), new characteristics are introduced, e.g. ***model number, manufacture name, current time, sleep time and LED mode***.

Table 1. WIZTURN beacons models and characteristics

|Model  | Battery Level | Model Number  | Manufacture Name | Current Time | Sleep Time    | LED mode     |
|:------|:--------------|:--------------|:-----------------|:-------------|:--------------|:-------------|
|LB2030C| Supported     | Supported     | Supported        | Supported    | Supported     | Not supported|
|LB3000 | Supported     | Supported     | Supported        | Supported    | Supported     | Not supported|
|LB2050 | Not supported | Supported     | Supported        | Not supported| Not Supported | Supported    |

And ***BD name can be now changed in LB2030C, LB3000, LB2050 which isn't available in LB2030B***.

Characteristic Explanation
----------
>**Model number :** 

> - model number, e.g. LB2030C, LB3000
> - You can find out which pebBLE model you are using


>**Manufacture name :**

> - DIO INTERACTIVE
> - All Dio Interactive beacon models will have "DIO INTERACTIVE" manufacture name.


>**Current time :**

> - This represents the time of the beacon. You can set the current time of a beacon to be at a specific time by setting it. The beacon can now have its own time ticking like real clock. After current time is set, it increments current time like clocks.


>**Sleep time :**

> - This can make beacon get slept for a period. So the beacon will not advertise packets for the time period which means devices which can scan BLE beacon advertisement signal cannot detect the beacon for the time.


>**LED mode :**

> - Only supported by LB2050 which is usb type beacon. You can not only turn on/off LED attached to the beacon but also make it blink so that it's shining.


You can find out code fragments added to support explained characteristics in [Code fragments added in 2.1.0](https://github.com/wizTurn/Android-SDK/wiki/Code-fragments-added-in-2.1.0)