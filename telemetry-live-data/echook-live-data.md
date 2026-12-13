---
description: An intro to the eChook Private live data website.
---

# eChook Live Data

eChook Live shows your car's data in a web browser while it is on track, at [live.echook.uk](https://live.echook.uk).

Data is sent from your phone to the website privately over an encrypted connection and can be viewed only by people with your login. Each car needs its own account, so if your team is running more than one car, you'll want an account per car.

{% hint style="info" %}
**Each car has two names.** The Bluetooth name is set at configure.echook.uk and is what your phone pairs with. The eChook Live car name is set when you register on live.echook.uk and is what you log in with. They are separate, and they do not have to match.
{% endhint %}

## Setting up

1. Go to [live.echook.uk](https://live.echook.uk) and register your car. Choose a password you are happy to share with your team.
2. In the Omni Telemetry app, open the three-dot menu, then Settings. Scroll to eChook Private Live Data, enter the car name and password exactly as registered, and turn it on.
3. Force close Omni (swipe it away from recent apps) and reopen it, so it logs in with the new details. Do the same any time you change the login.
4. On the start screen, press Go to send demo data. Log in to live.echook.uk on a computer: the demo data should appear within a few seconds.
5. Connect to your eChook as normal. The cloud icon in Omni turns green when uploads are working.

There will be a few seconds' delay between the phone screen and the website.

<figure><img src="../.gitbook/assets/data.echook.uk_data (1).png" alt=""><figcaption><p>Overview of data website</p></figcaption></figure>

One phone per car is easiest. A phone can be moved between cars, but you then need to change the Bluetooth device, car name and login each time.

Speed units (mph or km/h) can be changed in Settings on live.echook.uk. Settings also explains how to read live data through the API; see [Node-RED Integration](node-red-integration.md).

## If the website shows nothing

1. **Check the password has no space at the end.** Android keyboards sometimes add one.
2. **Check the car name** is the eChook Live car name, not the Bluetooth name.
3. **Check the phone has internet.** Open live.echook.uk in the phone's browser. School Wi-Fi sometimes blocks the upload; try mobile data.
4. **Restart the app.** Force close Omni and reopen it.
5. **Test with demo data.** Press Go on the Omni start screen. If demo data reaches the website, the phone to server link works and the problem is between the eChook and the phone: see [Bluetooth troubleshooting](../troubleshooting/bluetooth.md).

Still nothing? Ask on the [forum](https://echook.boards.net), use the webchat, or email info@echook.uk with your eChook Live car name and the time you tried, and we can check the server side.

{% hint style="success" %}
**Your data is safe on the phone.** Omni keeps a full log on the phone, at a higher rate than the website, even if the server is down or the upload fails. Data on the server is cleared from time to time, so always keep the phone log. See [Logging Data](../using-the-app/logging-data.md) to get it off the phone.
{% endhint %}

## Known issues

On some phones set to a language that uses a decimal comma (for example Dutch), the website can show 'NaN' instead of numbers for voltage, temperature and other values. Setting the phone language to English (UK) may fix it. If it does not, or you see this with another language, please let us know which language your phone uses.
