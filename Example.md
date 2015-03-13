This page will explain how to use WIZTURN SDK 2.0.x with code examples.

**Every methods in WIZTURN SDK must be called on Main UI thread. Otherwise unexpected behavior can take place. So be aware of this fact.**

### How to get an instance of CentralManager
There's 2 ways to get an instance of CentralManager which is singleton. Choose the one you'd prefer.

Method 1)
```
CentralManager centralManager = CentralManager.getInstance(getApplicationContext());
```

Method 2)
```
CentralManager centralManager = CentralManager.getInstance();
centralManager.init(getApplicationContext());  // must be invoked before calling other methods in CentralManager
```
### Scanning
#### Start scanning
A peripheral(e.g. beacon) which sends advertisement packet to the central(e.g. your Android phone) will be 
returned on PeripheralScanListener.onPeripheralScan(Central central, Peripheral peripheral) callback
method. And you can play with the returned peripheral accordingly.
```
CentralManager centralManager = CentralManager.getInstance(getApplicationContext());
centralManager.setPeripheralScanListener(new PeripheralScanListener() {
    @Override
	public void onPeripheralScan(Central central, final Peripheral peripheral) {
		// TODO do whatever you want with Peripheral(namely beaocn)
		peripheral.getBDAddress();	// gets Bluetooth Device address
		peripheral.getBDName();	// gets Bluetooth Device Name
		peripheral.getDistance();	// gets distance between peripheral and central device
		peripheral.getProximityUUID();	// gets uuid
		peripheral.getMajor();	// gets major id
		peripheral.getMinor();	// gets minor id
		peripheral.getBroadcastTime();	// gets broadcast time of the peripheral
		peripheral.getMeasuredPower();	// gets measured power in (dBm)
		peripheral.getProximity();	// gets proximity
		peripheral.getRssi();	// gets RSSI(Received Signal Strength Indicator) in (dBm)
	}
});
// if bluetooth is disabled, then turn on before going further
if(!centralManager.isBluetoothEnabled()) {
    Intent enableBtIntent = new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
	startActivityForResult(enableBtIntent, 100);
}
...
centralManager.startScanning();
```
#### Stop Scanning
To stop scanning, only call CentralManager.stopScanning() as follows.
```
CentralManager centralManager = CentralManager.getInstance(getApplicationContext());
centralManager.stopScanning();
```
### Connection
Through connecting to a peripheral(e.g. beacon), you can change beacon properties, 
UUID, major id, minor id, txPower, time interval and so on. And **keep in mind that 
a peripheral can be connected to only a single central,e.g. smartphone, at a time. Multiple connection will fail.**

#### Connecting
Having scanned some peripherals, connection to the found peripheral is now available.
```
CentralManager centralManager = CentralManager.getInstance(getApplicationContext());
// Use either connect() or connectWithDelay(). connectWithDelay() is recommended for safely connection
// centralManager.connect(peripheral, onConnectListener);
centralManager.connectWithDelay(peripheral, onConnectListener);
...
...

private OnConnectListener onConnectListener = new OnConnectListener() {
    @Override
	public void onDisconnected(final Peripheral peripheral) {
        // TODO the peripheral is now disconnected, do whatever you want
	}
		
	@Override
	public void onError(final Peripheral peripheral) {
        // TODO connection to the peripheral has errors, do whatever you want
	}
		
	@Override
	public void onConnected(final Peripheral peripheral, 
        final boolean needAuthentication) {
		// TODO the peripheral is now connected, do whatever you want
	}
};
```
#### Disconnecting
Disconnectin to a peripheral is very easy like below. **Also keep in mind that 
disconnection must be perforemd after connecting to one of peripherals.** Otherwise 
your Android bluetooth behaves unexpectedly.
```
CentralManager centralManager = CentralManager.getInstance(getApplicationContext());
if(centralManager.isConnected()) {
    // Use either disconnect() or disconnectWithDelay(). disconnectWithDelay() is recommended for safely disconnection.
    // centralManager.disconnect();
    centralManager.disconnectWithDelay();
}
```

### Changing properties of peripherals(beacons)
#### Changing single property
Changing peripheral properties(txPower, time interval, UUID, major id, minor id and so on) is little bit tricky than others.
Suppose a peripheral is already connected and you want to change properties of it.
Also **Keep in mind that you only change a single property at a time. After changing is completed, change another property.**
```
CentralManager centralManager = CentralManager.getInstance(getApplicationContext());
final BluetoothGattWriter writer = centralManager.getBluetoothGattWriter();
writer.setPeripheralAccessListener(accessListener);
// Use either authenticate() or authenticateWithDelay(). authenticateWithDelay() is recommended for safely authencating.
// writer.authenticate("000000");
writer.authenticateWithDelay("000000"); // authenticates to the peripheral by password '000000'
...
...
private PeripheralAccessListener accessListener = new PeripheralAccessListener() {
    @Override
    public void onChangingCompleted(final Peripheral peripheral, 
        final PeripheralChangeEvent event) {
        // TODO  one of peripheral properties successfuly completed. Do whatever you want.
        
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
			case PeripheralChangeEvent.CHANGE_UNKNWON:
				break;
		}
	}
		
    @Override
	public void onChangingFailed(final Peripheral peripheral, 
        final PeripheralChangeEvent event) {
        // TODO changing one of peripheral properties failed. Do whatever you want.
        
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
			case PeripheralChangeEvent.CHANGE_UNKNWON:
				break;
		}
	}
		
    @Override
    @Deprecated
	public void onPasswordChangingCompleted(final Peripheral peripheral) {
	    // This callback method is deprecated. Instead make use of onChangingCompleted()
        // TODO chaing password completed successfuly. Do whatever you want
	}
		
	@Override
	@Deprecated
	public void onPasswordChangingFailed(final Peripheral peripheral) {
	    // This callback method is deprecated. Instead make use of onChangingFailed()
        // TODO changing password failed. Do whatever you want
	}
		
	@Override
	public void onAuthenticatingCompleted(final Peripheral peripheral) {
        // TODO authentication is successfuly completed. Do whatever you want
        // Either use changeMajor() or changeMajorWithDelay(). changeMajorWithDelay() is recommended for safely changing properties
        // writer.changeMajor(100);    // changes major id
        writer.changeMajorWithDelay(100);
	}
		
	@Override
	public void onAuthenticatingFailed(final Peripheral peripheral) {
		// TODO authentication failed. Do whatever you want
	}
};
```

#### Changing multiple properties
There's a nice fancy way to change multiple properties by just several lines of codes. **MultiplePropertyChangeBuilder** is present to provide a way to change multiple properties simply. The following codes demonstrates how change multiple properties. Suppose central is already connected to a beacon and authenticated. 
```
...
BluetoothGattWriter writer = CentralManager.getInstance().getBluetoothGattWriter();
...
MultiplePropertyChangeBuilder mpcBuilder = writer.createMultiplePropertyChangeBuilder(onChangeMultiplePropertyListener);
mpcBuilder.addChangeAction(MultiplePropertyChangeBuilder.CHANGE_MAJOR, Integer.valueOf(100));
mpcBuilder.addChangeAction(MultiplePropertyChangeBuilder.CHANGE_MINOR, Integer.valueOf(200);
mpcBuilder.addChangeAction(MultiplePropertyChangeBuilder.CHANGE_PROXIMITY_UUID, "3e369d18-bfa1-460a-81ee-42b1bea0e444");
mpcBuilder.addChangeAction(MultiplePropertyChangeBuilder.CHANGE_TX_POWER, Integer.valueOf(-9));
mpcBuilder.addChangeAction(MultiplePropertyChangeBuilder.CHANGE_ADVERTISEMENT_INTERVAL, Float.valueOf(1.0));
mpcBuilder.addChangeAction(MultiplePropertyChangeBuilder.CHANGE_PASSWORD, "111111");
mpcBuilder.commit(true);
mpcBuilder = null;
...
private OnChangeMultiplePropertyListener onChangeMultiplePropertyListener = 
			new OnChangeMultiplePropertyListener() {		
		@Override
		public void onChangeMultiplePropertyFailed(
				MultiplePropertyChangeBuilder builder, int indexFaileAt,
				int rollbackState) {
			Log.d(TAG, "onChangeMultiplePropertyFailed() : indexFailedAt : " + indexFaileAt + 
					", rollbackState : " + rollbackState);
		}
		
		@Override
		public void onChangeMultiplePropertyCompleted(
				MultiplePropertyChangeBuilder builder) {
			Log.d(TAG, "onChangeMultiplePropertyCompleted() : builder : " + builder);
		}
	};
```