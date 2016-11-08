### launch browser to webpage

```
sudo nano ~/.config/lxsession/LXDE-pi/autostart
```

Add this line:

```
chromium-browser --kiosk www.google.com
```

### disable screen blanking

* Info: http://raspberrypi.stackexchange.com/a/2103


```
sudo nano /etc/lightdm/lightdm.conf
```

Add under `[SeatDefaults]`

```
[SeatDefaults]
xserver-command=X -s 0 -dpms
```

