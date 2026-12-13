# Setting up the App

Omni Telemetry is the app to use. The legacy eChook app is no longer supported; its instructions are kept for teams still running it.

{% tabs %}
{% tab title="Omni Telemetry" %}
Enter app settings through the three-dot menu in the top-right corner.

Select the paired eChook Bluetooth device from the Bluetooth devices menu.

Select which (if any) data upload service to use from the Data Upload menu (you may need to dismiss the "waiting for throttle" notification to see the "Upload To" option).

Note that the Omni app continues running when exited. To exit the app, select 'Close' from the three dot menu. When running in the background a notification is displayed to inform you.

For what the Bluetooth and cloud icons mean, see [Reading the Omni app](./#reading-the-omni-app).
{% endtab %}

{% tab title="eChook App (Legacy, unsupported)" %}
{% hint style="warning" %}
The legacy eChook app is no longer supported and does not install from the Play Store. Use Omni Telemetry for new setups.
{% endhint %}

The app needs a little configuring before it is ready to log data. Open the app and go into the Settings menu.

First select which bluetooth device to log data from. Tap ‘Select Bluetooth Device’ and select the eChook you just paired from the list:

![](https://lh4.googleusercontent.com/0fcERsnDiOh8gwiviShl6VkA5J02BN9nO7cvUQvSF18ySnlY94RSfV2Hu51TrA-pbZAaHlHqmfoDWkAIJRNtT823fafFztlEsxj5Qzu-neZZFWxoeTRkwDV_sgIl9AITX6k8aCWN)

Now enter the car name. This will be added to the log files.<br>

![](https://lh6.googleusercontent.com/LwBKw6g2Q682w7FpkR3qWOjdPKIHjOXHelr1qPBJvD2wN-yw06mThy0yx7yYPiD7jy0cfV1bT_b4_mKGmSbc0JQJOtD856524fK9A7VpX4InZQZc42hKdvjWbjIwXtKAe0nJaSXF)

If the car is running gears, enter the number of teeth on the motor sprocket and the number of teeth on each gear on the wheel side. The app will calculate the possible gear ratios and try to identify and log which the car is running on. If the RPM and speed data is too noisy or too low resolution, this feature may not work very well.

While you are here you can enable Location tracking, which will enable logging of GPS speed, location and altitude and is needed in order for the app to detect laps.
{% endtab %}
{% endtabs %}
