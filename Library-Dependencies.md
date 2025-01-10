Part of setting up to build a new project is acquiring the dependent libraries.

Here is the Arduino library summary that is printed at the end of each successful compile.

Multiple libraries were found for "SD.h"
  Used: C:\Users\k7mdl\AppData\Local\Arduino15\packages\m5stack\hardware\esp32\2.1.3\libraries\SD
  Not used: C:\Users\k7mdl\AppData\Local\Arduino15\libraries\SD
Using library M5Unified at version 0.2.2 in folder: D:\Documents\Arduino\libraries\M5Unified 
Using library M5GFX at version 0.2.3 in folder: D:\Documents\Arduino\libraries\M5GFX 
Using library Update at version 2.0.0 in folder: C:\Users\k7mdl\AppData\Local\Arduino15\packages\m5stack\hardware\esp32\2.1.3\libraries\Update 
Using library Wire at version 2.0.0 in folder: C:\Users\k7mdl\AppData\Local\Arduino15\packages\m5stack\hardware\esp32\2.1.3\libraries\Wire 
Using library FS at version 2.0.0 in folder: C:\Users\k7mdl\AppData\Local\Arduino15\packages\m5stack\hardware\esp32\2.1.3\libraries\FS 
Using library SPI at version 2.0.0 in folder: C:\Users\k7mdl\AppData\Local\Arduino15\packages\m5stack\hardware\esp32\2.1.3\libraries\SPI 
Using library SD at version 2.0.0 in folder: C:\Users\k7mdl\AppData\Local\Arduino15\packages\m5stack\hardware\esp32\2.1.3\libraries\SD 
Using library ESP32 BLE Arduino at version 2.0.0 in folder: C:\Users\k7mdl\AppData\Local\Arduino15\packages\m5stack\hardware\esp32\2.1.3\libraries\BLE 
Using library Time at version 1.6.1 in folder: D:\Documents\Arduino\libraries\Time 
Using library BluetoothSerial at version 2.0.0 in folder: C:\Users\k7mdl\AppData\Local\Arduino15\packages\m5stack\hardware\esp32\2.1.3\libraries\BluetoothSerial 
Using library MODULE_4IN8OUT at version 0.0.1 in folder: D:\Documents\Arduino\libraries\MODULE_4IN8OUT 
Using library M5Module-4Relay at version 0.0.3 in folder: D:\Documents\Arduino\libraries\M5Module-4Relay

All the libs in the AppData path should already be installed, so just hunt down the others, usually located in the Documents\Arduino\libraries path.