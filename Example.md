This page will explain how to use WIZTURN SDK 2.0.x with code examples.

## How to get an instance of CentralManager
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