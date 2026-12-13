# Incorrect Data

## What normal looks like

{% hint style="info" %}
**Typical readings on a Greenpower car**

* Standing start: a current spike of about 130A for a moment, then a fast drop.
* Steady running: under 30A.
* Battery voltage sag: about 4V during the start spike, 1 to 2V while running.
* Motor off the drivetrain: should spin over 2,000 RPM and draw under 5A.
{% endhint %}

Readings far outside these, with low speed, usually mean something on the car is drawing current. Check for hot parts, binding brakes or chain, or a failing motor before suspecting the sensor.

## Slightly wrong values being shown

If values move as expected but are slightly off, they likely need calibration.

{% content-ref url="../calibrating-the-echook/" %}
[calibrating-the-echook](../calibrating-the-echook/)
{% endcontent-ref %}

## Very wrong values being shown

If obviously wrong values are being reported in the app (for example, voltage when the batteries are not plugged in, or high current when the motor is off), the most likely cause is an incorrect resistor value in the circuit for that sensor. Use a multimeter and compare the resistor values to the schematics [here](../circuit-schematics/).

If a value is far higher than expected, power off the board quickly. An incorrect circuit could be sending more voltage to the Arduino than it is designed for, with potential to cause damage.

These issues are unlikely on the V2 pre-assembled boards.

## Voltage readings

* **Calibration survives a code update.** Calibration is stored on the Arduino, so re-flashing the code does not clear a bad value. If voltages are impossible, use the Reset button at [configure.echook.uk](https://configure.echook.uk) to return to the default calibration, then calibrate again.
* **Negative or very wrong voltages.** Check continuity from the GND test point to battery negative, then measure the voltages at the BattTotal and Batt1 test points and compare them with the batteries.
* **Wrong split between B1 and B2.** Check the 12V sense wire is on the lower battery's positive terminal, then [calibrate](../calibrating-the-echook/voltage.md).

## Speed and RPM

* **Check the magnet count.** On firmware 2.0 and later it is set at [configure.echook.uk](https://configure.echook.uk). More magnets give a smoother speed reading.
* **Check the wheel circumference.** It must match the tyre's rolling circumference.
* **Check the code version.** Re-flash the newest release if you are not sure.
* Any 5V sensor with a pulse output (magnetic or optical) can be used for speed or RPM.

## Still stuck?

Ask on the [forum](https://echook.boards.net), use the webchat, or email info@echook.uk. The [what to send us](./#what-to-send-us) list helps us answer faster.
