## Connecting to your host machine

To connect to the CoopCycle server running on your machine, use the special address `10.0.2.2` 

> Also note that the address 127.0.0.1 on your development machine corresponds to the emulator's own loopback interface. If you want to access services running on your development machine loopback interface (a.k.a. 127.0.0.1 on your machine), you should use the special address 10.0.2.2 instead.

[Set Up Android Emulator Networking](https://developer.android.com/studio/run/emulator-networking)

## Simulating location

When the emulator is running, in Android Studio go to Tools > Android > Android Device Monitor. 

In the Emulator Controls tab, you can set the location manually, or load GPX file to simulate location changes. 