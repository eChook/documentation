# Using the App

There are two app options for the eChook: **Omni Telemetry** and the **eChook app (legacy, unsupported)**. Both apps log data locally and can upload data to the eChook Live Data website.

Omni Telemetry is the app to use. Both apps are Android only: iPhones do not support the Bluetooth serial connection the eChook uses. An old Android phone is fine.

A quick comparison:

<table><thead><tr><th width="376"></th><th width="192">Omni Telemetry</th><th>eChook App</th></tr></thead><tbody><tr><td>On Google Play Store</td><td>Yes</td><td>No</td></tr><tr><td>Logs data to csv locally</td><td>Yes</td><td>Yes</td></tr><tr><td>Display data to driver</td><td>Yes</td><td>Yes</td></tr><tr><td>Upload to eChook Live Data</td><td>Yes</td><td>Yes</td></tr><tr><td>Upload to dweet.io public channels</td><td>Yes</td><td>Yes</td></tr><tr><td>Upload to custom Server URL</td><td>Yes</td><td>Yes</td></tr><tr><td>Lap Counting</td><td>Yes - auto start</td><td>Yes - Manual start</td></tr><tr><td>Works with Screen Off</td><td>Yes</td><td>No</td></tr><tr><td></td><td></td><td></td></tr></tbody></table>

A huge thanks to Keith and the Banchory team for sharing their app!

#### Installing the OMNI Telemetry app

Omni Telemetry is available from the Play Store - [https://play.google.com/store/apps/details?id=net.keduro.omni\&hl=en\_GB](https://play.google.com/store/apps/details?id=net.keduro.omni\&hl=en_GB)

#### Reading the Omni app

* **Bluetooth icon green:** the app has received a valid eChook data packet in the last 2 seconds.
* **Bluetooth icon red while the phone says it is connected:** the phone is paired, but the data is not readable. See [Bluetooth troubleshooting](../troubleshooting/bluetooth.md#module-shows-as-hc-05).
* **Cloud icon red:** no data has been uploaded to eChook Live in the last 5 seconds. It stays red until you set up [eChook Live](../telemetry-live-data/echook-live-data.md). It does not affect data on the phone.
* **"Waiting for 30% throttle":** the app is waiting for a race start to begin lap counting. It does not stop data being shown or logged.

#### Installing the eChook app (Legacy, unsupported)

{% hint style="warning" %}
The legacy eChook app is no longer supported. Use Omni Telemetry for new setups.
{% endhint %}

The eChook app is no longer on the play store.

As a lot of teams use older phones for the app we have always kept it at the lowest API level allowed by the play store. This has now come back to bite us as the play store requirements have jumped, and the changes needed to the app to bring it back up to compliance are quite major. If further development occurs on the app it will be provided as a downloadable APK.

Please use the download from [APKPure](https://apkpure.com/echook/com.ben.drivenbluetooth), and follow their [installation instructions](https://apkpure.com/how-to/how-to-install-xapk-apk).
