What WIZTURN SDK does
-------------

WIZTURN SDK is a library which can manipulate WIZTURN beacons(pebBLE) and scan nearby iBeacon compatible beacons. It makes developers to create an Android application communicating with peripherals(e.g. beacons) without delving into Android BLE or Bluetooth API in details. Only Android 4.3+ supported.

Before making use of our library, Android Manifest must be configured as follows.
```
<manifest>
        ...
        <!-- Include following permission for allowing applications to connect to paired bluetooth devices -->
        <uses-permission android:name="android.permission.BLUETOOTH"/>
        <!-- Include following permission for allowing applications to discover and pair bluetooth devices -->
        <uses-permission android:name="android.permission.BLUETOOTH_ADMIN"/>
        ...
    </manifest>
```

To give you an idea, take a look at the following code snippet which scans nearby beacons.
```
public class ExampleActivity extends Activity {
    private final int REQUEST_ENABLE_BT = 1000;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        CentralManager.getInstance().init(getApplicationContext());
        CentralManager.getInstance().setPeripheralScanListener(new PeripheralScanListener() {
            @Override
            public void onPeripheralScan(Central central, final Peripheral peripheral) {
                // TODO do something with the scanned peripheral(beacon)
                Log.i("ExampleActivity", "peripheral : " + peripheral);
            }
        });
        if(!CentralManager.getInstance().isBluetoothEnabled()) {
            Intent enableBtIntent = new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
            startActivityForResult(enableBtIntent, REQUEST_ENABLE_BT);
        }
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if (requestCode == REQUEST_ENABLE_BT) {
            if (resultCode == RESULT_OK) {
                // TODO Okay. Now bluetooth is on. Let's scan.
                CentralManager.getInstance().startScanning();
            }
        }
    }
}
````