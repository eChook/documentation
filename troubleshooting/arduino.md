# Arduino

## Arduino hot to the touch

Arduino failures are rare. Most reports have been on V1 boards, with one on a V2 board. The key sign is the Arduino chip becoming hot to the touch (too hot to comfortably hold a finger against).

A hot Arduino has failed and needs replacing. Any Arduino Nano Every, or a Nano with an ATmega328P, will work. A failed Arduino can also light the 24V fault LED, because it draws more current than the board allows.

Before fitting a new one, find the cause so it does not happen again:

* **Voltage fed into a 5V pin.** Every 5V pin on the eChook is an output. Never connect another 5V supply (for example from a motor controller) to them, and check no 12V or 24V wire can touch them. This is the one fault the board cannot protect against.
* **Loose or intermittent connections.** These can cause voltage spikes. Pull-test and continuity-test every power and sensor wire.
* **Conductive items under the board,** such as washers or loose wire strands.

Then check the new Arduino's 5V and 3.3V pins read correctly before refitting everything.

If you have had a failure, please tell us your board version, Arduino model, purchase date, how long it had been in use, what was happening when it failed, and which part of the Arduino got hot. It helps us find the cause.

## Arduino Compiling and Uploading

While we have tested the code we provide, there are many factors that can stop it compiling and uploading on different computers.

The error log given in the Arduino IDE is not much help by default. Go into preferences and [enable verbose logging](../programming-the-arduino/programming-the-arduino.md#compilation-errors) to get more detailed logs.

The most common issues can be addressed with the following checks:

* Install the latest [Arduino IDE](https://www.arduino.cc/en/Main/Software).
* Install the [CH340 Drivers](../programming-the-arduino/arduino-ch340-drivers.md).
* Select the [correct board and COM port](../programming-the-arduino/). Selecting Nano when you have a Nano Every (or the other way round) stops recent releases compiling.
* Install the [Bounce2 Library](../programming-the-arduino/download-the-echook-arduino-code.md).
* Re-download the [eChook code](https://github.com/eChook/eChook-Arduino-Nano/releases) to ensure no local changes have been made. Use the newest release marked Latest; pre-release and beta versions are untested.

{% hint style="info" %}
On a Nano Every, the message `jtagmkII_initialize(): Cannot locate flash and boot memories in description` can be ignored if the upload completes.
{% endhint %}

## Still stuck?

Ask on the [forum](https://echook.boards.net), use the webchat, or email info@echook.uk. For upload problems, include a copy of the errors. The [what to send us](./#what-to-send-us) list helps us answer faster.
