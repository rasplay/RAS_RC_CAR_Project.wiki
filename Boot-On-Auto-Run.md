### [Example] RAS RC CAR Python Script Auto run on boot using systemctl.

#### 1. write pad_usb.py File

```
$ sudo nano /lib/systemd/system/game_pad.service
```

**Add typing code :**
<pre><code>
[Unit]
Description=RAS RC CAR control through USB GAME PAD
After=multi-user.target

[Service]
Type=idle
ExecStart=/usr/bin/python /home/pi/RAS_RC_CAR_Project/pad_usb.py

[Install]
WantedBy=multi-user.target
</code></pre>

```
$ sudo chmod 644 /lib/systemd/system/game_pad.service
```

#### 2. Configure systemd

<pre><code>$ sudo systemctl daemon-reload
$ sudo systemctl enable game_pad.service
$ sudo reboot
</code></pre>

#### 3. Check status of pad_usb.py

```
$ sudo systemctl status game_pad.service
```