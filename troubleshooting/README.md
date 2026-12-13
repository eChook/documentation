# Troubleshooting

Find what you are seeing in the table below, then follow the link. Work through the checks in order: most problems are fixed by the first two.

## Before you start

Note which hardware you have. Most fixes depend on it.

* **Board version:** printed on the board, and on the kit box label. V1.x boards are through-hole; V2.x boards come pre-assembled.
* **Arduino:** Nano Every (newer kits) or Nano (older kits).
* **Firmware version:** on a Nano Every, it is shown near the top of the [boot log](bluetooth.md#read-the-boot-log).

## Find your symptom

| What you see                                                       | Go to                                                                                |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Phone lists the module as "HC-05"                                  | [Bluetooth: module shows as HC-05](bluetooth.md#module-shows-as-hc-05)               |
| Paired, but the Omni Bluetooth icon stays red                      | [Bluetooth: no data in the app](bluetooth.md#no-data-in-the-app)                     |
| Module does not appear on the phone at all                         | [Bluetooth: no lights on the module](bluetooth.md#no-lights-on-the-module)           |
| App connects and disconnects over and over                         | [Bluetooth: app connects and disconnects](bluetooth.md#app-connects-and-disconnects) |
| Data on the phone, nothing on live.echook.uk                       | [eChook Live Data](../telemetry-live-data/echook-live-data.md)                       |
| Arduino hot to the touch, or 24V fault LED on                      | [Arduino: hot or failed Arduino](arduino.md#arduino-hot-to-the-touch)                |
| Red fault LED next to a connector                                  | [Power: fault LEDs](power.md#fault-leds)                                             |
| Code will not compile or upload                                    | [Arduino: compiling and uploading](arduino.md#arduino-compiling-and-uploading)       |
| Current reads high with the motor off, or zero                     | [Current Sensor](current-sensor.md)                                                  |
| Battery voltages wrong, negative, or split badly between B1 and B2 | [Incorrect Data: voltage readings](incorrect-data.md#voltage-readings)               |
| Speed or RPM missing, jumpy, or low resolution                     | [Incorrect Data: speed and RPM](incorrect-data.md#speed-and-rpm)                     |

## What to send us

If the guides do not fix it, ask on the [forum](https://echook.boards.net), use the webchat, or email info@echook.uk. Include:

* Board version and kit date (printed on the board, and on the box label)
* Arduino type and firmware version
* The boot log from the Serial Monitor (115200 baud), copied as text
* Which app you use, and what the Bluetooth and cloud icons show
* Your eChook Live car name and the date and time, if the problem is with live data
* Photos of both sides of the board and the wiring
* What you have already tried
