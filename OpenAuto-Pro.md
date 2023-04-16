>Pre-install
Please see [this issue](https://github.com/bgunson/onboardpi/issues/37) as OAP 16 comes with an incompatible package and must be updated before installing with docker. 

# Configuration
To integrate OnBoardPi with OpenAuto Pro a few things need to be configured on the Pi, namely in the `/home/pi/.openauto/config` directory.

First, disable OBD connection in `/home/pi/.openauto/config/openauto_system.ini` by setting device type to 0. See [openauto pro system configuration](https://www.bluewavestudio.io/community/showthread.php?tid=2042&pid=11931#pid11931).

```
[Obd]

; Type of the ELM327 adapter.
; (0 - None, 1 - USB, 2 - Bluetooth).
; Setting this value to 0 (None) disables OBD-II feature.
; This parameter cannot be adjusted in settings menu of OpenAuto Pro application.
ObdDeviceType=0
```

OnBoardPi will control the serial connection and  automatically read the OBD pid and gauge configuration file and know which commands to inject. Now just go to settings in OnBoardPi and find 'OpenAuto Pro' and enable it. You should see a status icon appear on the OAP toolbar promptly.

![188324567-04117053-fc58-4870-aac9-db1e2b11b282](https://user-images.githubusercontent.com/47361247/217398784-6f92d304-56b2-488d-b110-6b77fa7ea9d8.png)

## External Application Icon
To create an icon for OnBoardPi in the 'Applications' menu of OAP, add the following to `/home/pi/.openauto/config/openauto_applications.ini`:
```
[Application_X]
Name=OnBoardPi
Path=/usr/bin/chromium-browser
IconPath=/home/pi/path/to/desired/icon
Arguments=--app=http://localhost --start-maximized
Autostart=false
```

You can download [this icon](https://github.com/bgunson/onboardpi/blob/main/web/client/src/assets/touch-icon.png?raw=true) to use as the icon file.

And increment the number of applications:
```
[Applications]
Count=X
```