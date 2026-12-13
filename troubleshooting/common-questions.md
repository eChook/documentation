# Common Questions

**Does it work with an iPhone?**\
No. iPhones do not support the Bluetooth serial connection the eChook uses. Use an Android phone; an old one is fine. For eChook Live the phone needs a SIM, or a hotspot from another phone.

**Can I log to a laptop instead?**\
The eChook sends data over USB serial and Bluetooth serial, so a laptop can read it on the bench, but there is no ready-made logging software. See [Bluetooth Communication](../bluetooth-communication/) for the data format.

**Can one phone run two cars?**\
Yes, but you must change the Bluetooth device, car name and eChook Live login each time. One phone per car is easier.

**Can I use a different speed sensor?**\
Yes. Any 5V sensor with a pulse output, magnetic or optical, will work. See [Wheel and Motor RPM](../connecting-the-echook-to-the-car/wheel-and-motor-rpm.md).

**Do I need to upgrade from V1.3 to V2?**\
Not if V1.3 works. V2 is more robust and easier to use, but adds no new data. The Arduino and Bluetooth module move across.

**Do I need the external launch button?**\
Not with the Omni app, which starts lap counting from the throttle. See [External Buttons and Brake](../connecting-the-echook-to-the-car/external-buttons-and-brake.md).

**Can I see km/h on eChook Live?**\
Yes. Change the speed unit in Settings on live.echook.uk.

**Can I get my data from the server?**\
Live data is available through the API; see Settings on live.echook.uk and [Node-RED Integration](../telemetry-live-data/node-red-integration.md). History is not available through the API yet, so keep the log on the phone: see [Logging Data](../using-the-app/logging-data.md).
