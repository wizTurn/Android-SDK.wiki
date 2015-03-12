In this wiki page, code fragments to support new WIZTURN beacon models(LB2030C, LB3000, LB2050) will be explained. Of course, you can just consult to the given [sample code app and its source codes](https://github.com/wizTurn/Android-SDK/tree/master/Examples/WizTurnBeaconSample).
In order to provide newly added characteristics, some methods and helper classes are added.
The following code is to check whether it's new models or old models by invoking the static method.
```
Peripheral peripheral = null;
// gets an instance of Peripheral and assigns it in peripheral variable
if(DeviceInfoHelper.isNordicModel(peripheral.getModelNumber())) {
	// found the new beacon model, LB2030C, LB3000, LB2050.
} else {
	// found old beacon model, LB2030B, LB2030
}
```

### Changing characteristics
```
BluetoothGattWriter writer = CentralManager.getInstance().getBluetoothGattWriter();
writer.setPeripheralAccessListener(accessListener);
// note, for showing example, the following codes are written. Do not call 
// BluetoothGattWriter.change~() method one right after another. They must be handled asynchronously. The following codes are only for examples.
// changes BD Name
writer.changeBdName((String)data);
// changes LED mode
writer.changeLEDMode((Integer)data);
// changes current time
writer.changeSleepTime((SleepTime)data);
// changes sleep time
writer.changeCurrentTime((Time)data);

...
private PeripheralAccessListener accessListener = new PeripheralAccessListener() {		
		@Override
		public void onChangingCompleted(final Peripheral peripheral, 
				final PeripheralChangeEvent event) {
			final int changeEvent = event.getEvent();			
			switch(changeEvent) {
				case PeripheralChangeEvent.CHANGE_ADVERTISEMENT_INTERVAL:
					break;
				case PeripheralChangeEvent.CHANGE_MAJOR:
					break;
				case PeripheralChangeEvent.CHANGE_MINOR:
					break;
				case PeripheralChangeEvent.CHANGE_PROXIMITY_UUID:
					break;
				case PeripheralChangeEvent.CHANGE_TX_POWER:
					message = "Changing txPower";
					// read measured power
					if(DeviceInfoHelper.isNordicModel(peripheral.getModelNumber())) {					
						centralManager.getBluetoothGattWriter().readMeasuredPower();
					}
					break;
				case PeripheralChangeEvent.CHANGE_PASSWORD:
					break;
				case PeripheralChangeEvent.CHANGE_CURRENT_TIME:
					break;
				case PeripheralChangeEvent.CHANGE_SLEEP_TIME:
					break;
				case PeripheralChangeEvent.CHANGE_BDNAME:
					if(centralManager.isScanning()) {
						centralManager.stopScanning();
						centralManager.startScanning();
					}
					break;
				case PeripheralChangeEvent.CHANGE_LED_MODE:
					break;
			}			
		}
		
		@Override
		public void onChangingFailed(final Peripheral peripheral, 
				final PeripheralChangeEvent event) {			
			final int changeEvent = event.getEvent();			
			switch(changeEvent) {
				case PeripheralChangeEvent.CHANGE_ADVERTISEMENT_INTERVAL:
					break;
				case PeripheralChangeEvent.CHANGE_MAJOR:
					break;
				case PeripheralChangeEvent.CHANGE_MINOR:
					break;
				case PeripheralChangeEvent.CHANGE_PROXIMITY_UUID:
					break;
				case PeripheralChangeEvent.CHANGE_TX_POWER:
					break;
				case PeripheralChangeEvent.CHANGE_PASSWORD:
					break;
				case PeripheralChangeEvent.CHANGE_CURRENT_TIME:
					break;
				case PeripheralChangeEvent.CHANGE_SLEEP_TIME:
					break;
				case PeripheralChangeEvent.CHANGE_BDNAME:
					break;
				case PeripheralChangeEvent.CHANGE_LED_MODE:
					break;
			}			
		}				

		@Override
		public void onReadingCompleted(Peripheral peripheral,
				PeripheralEvent event) {
			final int changeEvent = event.getEvent();			
			switch(changeEvent) {
				case PeripheralEvent.READ_CURRENT_TIME:
					break;
				case PeripheralEvent.READ_MEASURED_POWER:
					break;
			}			
		}

		@Override
		public void onReadingFailed(Peripheral peripheral, PeripheralEvent event) {
			final int changeEvent = event.getEvent();
			switch(changeEvent) {
				case PeripheralEvent.READ_CURRENT_TIME:
					break;
				case PeripheralEvent.READ_MEASURED_POWER:
					break;
			}
		}
	};

```

### Reading characteristics
Also PeripheralAccessListener has new callback methods to read some properties(characteristics) as shown above code snippets.
- public void onReadingCompleted(Peripheral peripheral,PeripheralEvent event);
- public void onReadingFailed(Peripheral peripheral, PeripheralEvent event);