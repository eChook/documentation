# Bluetooth

{% hint style="danger" %}
**A number of V2.0 kits were supplied with an incompatible Bluetooth module in 2025.** See [Incompatible HC-05 Bluetooth Modules](bluetooth.md#incompatible-hc-05-bluetooth-modules) below to check whether your kit is affected, and for next steps if it is.
{% endhint %}

## Reading the Omni app

{% hint style="info" %}
* **Bluetooth icon green:** the app has received a valid eChook data packet in the last 2 seconds.
* **Bluetooth icon red while the phone says it is connected:** the phone is paired, but the data is not readable. This almost always means the Bluetooth module has not been configured (it still shows as "HC-05" in the phone's Bluetooth list). Go to [Module shows as HC-05](bluetooth.md#module-shows-as-hc-05).
* **Cloud icon red:** no data has been uploaded to eChook Live in the last 5 seconds. It stays red until you set up eChook Live in the app settings. It does not affect data on the phone.
* **"Waiting for 30% throttle":** the app is waiting for a race start to begin lap counting. It does not stop data being shown or logged.
{% endhint %}

## Module shows as HC-05

If your phone lists the module as "HC-05" (or similar) instead of the name you set, the eChook has not configured it yet. Work through these steps in order.

1. **Cold boot the board.** Unplug all power, including USB, wait 5 seconds, and plug it back in. Pressing the reset button is not enough: configuration only runs on a full power-up.
2. **Check you are on the latest release.** Release 2.04.2 had a bug that stopped automatic configuration; it is fixed in 2.04.3. Use the newest release marked Latest on the [releases page](https://github.com/eChook/eChook-Arduino-Nano/releases), not a pre-release or beta. If you are not sure which version you have, re-flash the latest release.
3. **Read the boot log** (Nano Every only). See [Read the boot log](bluetooth.md#read-the-boot-log) below.
4. **Force configuration by hand.** This works on every board version. Unplug the Bluetooth module. Hold the small button on the module while you plug it back in; its LED should blink slowly (about 2 seconds on, 2 off). Release the button and press reset on the Arduino. With a Nano Every you can power the board from USB and watch the boot log while you do this.
5. **Check jumper JP3.** On V2 boards, if JP3 on the back has been cut, automatic configuration is off and you must use step 4 each time you change the name.
6. **Re-pair.** Remove the old "HC-05" pairing on the phone, pair the new name (passcode 1234), and select it again in the Omni app settings.

See [Setting up the Bluetooth](../setting-up-the-bluetooth/) for more on configuring the module.

### Read the boot log

On a Nano Every, the eChook reports what it is doing over USB when it starts up.

1. Open the Arduino IDE and select the Arduino's port.
2. Open the Serial Monitor and set it to **115200 baud**. If the text is scrambled, the baud rate is wrong.
3. Unplug and replug the USB cable to restart the board, and watch the log.

A successful Bluetooth setup looks like this:

```
eChook Nano Starting Setup
Firmware Version: 2.04
Attempting to Configure Bluetooth (HC-05 Module)
HC-05 AT MODE Entered
...
HC-05 Configuration Successful, Resetting...
```

What other lines mean:

* **No "Firmware Version" line:** the firmware is old. Update it.
* **"HC-05 not in AT Mode":** the module was not ready to be configured. Cold boot the board (step 1), or force configuration by hand (step 4).
* **"ERROR - HC-05 Name NOT Set"** (or Baud Rate, or Password): the module entered setup but did not accept the setting. Try step 4, and if it repeats, send us the log.
* **"WARNING - This is not an HC-05 compatible Bluetooth module":** you have a Bluetooth Low Energy module. Go to [Incompatible HC-05 Bluetooth Modules](bluetooth.md#incompatible-hc-05-bluetooth-modules).

## No data in the app

This section assumes the module is paired and connected to your phone, you select the Bluetooth device in the Omni app, and no data appears.

**Does the Omni app crash?** If so, this is the first sign of an incompatible Bluetooth module.

#### Check if data is being transmitted

To do this, install a Bluetooth Serial Terminal app, such as [Bluetooth Serial Terminal by Kai Morich](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal\&hl=en-US).

Open the app. In settings, change the display mode to HEX, then in the devices menu, select the Bluetooth module. There are two tabs in the devices menu, one for 'Bluetooth Classic' devices and one for 'Bluetooth LE'. Your eChook board should appear in the Bluetooth Classic tab.

_If it appears in the Bluetooth LE tab, you have an incompatible Bluetooth module. Go to the Incompatible Module section below._

If your module appeared in the Bluetooth Classic tab, tap it to connect to it. If data is being transmitted you will see something like this:

<figure><img src="../.gitbook/assets/Screenshot_20250514-085552~2.png" alt="" width="188"><figcaption><p>HEX Data being received</p></figcaption></figure>

**If you see data as above:**

If you are running unmodified eChook Arduino code, the eChook board is working as it should and the issue is app-related. Double-check that the correct Bluetooth device is selected in the Omni app. If that does not fix it, try reinstalling the app.\
If you have modified the eChook Arduino code, re-flash the latest release from GitHub.

**If you don't see data as above:**

The Arduino is not sending data out. Re-flash the latest Arduino code release from GitHub and try again.

## App connects and disconnects

The Omni app drops the connection and tries again when it gets no data from the Arduino. Look at the TX LED on the Arduino while the app is connected:

* **TX LED flashing:** the Arduino is sending data. Check the wiring between the Arduino TX pin and the Bluetooth module's RX pin.
* **TX LED not flashing:** the Arduino is not running the eChook code. Re-flash the latest release, and see [Arduino](arduino.md) if it still does not run.

## No lights on the module

If the module LED never lights, measure the voltage on the Bluetooth header's 5V pin, with the module plugged in and with it unplugged. On V2 boards each 5V output has its own overcurrent protection, so a shorted module makes the output read 0V and lights the red fault LED beside it. 5V with the module out but 0V with it in means the module has failed.

{% hint style="warning" %}
Some replacement HC-05 modules are thicker than the original. Do not force one into the plastic module support: it can crack the clip, and the module may not seat properly.
{% endhint %}

## Incompatible HC-05 Bluetooth Modules

As of late 2024, a new 'HC-05' compatible module has started being sold. It's being advertised as a standard HC-05 module, but is actually a Bluetooth Low Energy device. This uses a completely different wireless communication protocol than HC-05 modules and as such, is incompatible. Suppliers selling this module appear generally (and genuinely) unaware, and are still marketing it as a Bluetooth 2.0 device. These new Bluetooth Low Energy devices look very similar to the compatible HC-05 modules so easily slip under the radar.

Unfortunately, the batch of HC-05 modules I bought for the V2.0 kits appears to have been a mix of good modules and Low Energy modules. The random ones I sampled before kitting were all good, and at the time I was not aware of the incompatible versions existing.

On a Nano Every running firmware 2.04 or later, the [boot log](bluetooth.md#read-the-boot-log) shows a warning if the module is a Low Energy device. Replacement modules bought online can also be Low Energy devices, so check any replacement the same way before fitting it.

If you have purchased an eChook Nano V2.0 kit from Greenpower and have verified that your module is a Bluetooth Low Energy device, email support@greenpower.co.uk, cc'ing info@echook.uk, with a screenshot showing the eChook appearing in the Bluetooth LE tab of the Bluetooth Serial app (or the boot log warning), a picture of the Bluetooth module, and an invoice of your original kit purchase.

## Still stuck?

Ask on the [forum](https://echook.boards.net), use the webchat, or email info@echook.uk. The [what to send us](./#what-to-send-us) list helps us answer faster.
