# I. RaspberryPi AD HOC Mode Enable
> This description is change wifi mode of RaspberryPi.
> interfaces file backup of `/etc/network` directory and new write

## 1. Original file Back-up.

```
$ sudo cp /etc/network/interfaces /etc/network/interfaces.orig
```

## 2. New file write.
> nano run `interfaces` file into add contents.

```
sudo nano /etc/network/interfaces
```

<pre><code>
# interfaces(5) file used by ifup(8) and ifdown(8)

# Please note that this file is written to be used with dhcpcd
# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'

# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo
iface lo inet loopback

iface eth0 inet dhcp

auto wlan0
iface wlan0 inet static
  address 10.0.0.1
  netmask 255.255.255.0
  wireless-channel 1
  wireless-essid RPiAdHocNetwork
  wireless-mode ad-hoc
</pre></code>

## 3. restart wlan0

```
$ sudo ifdown wlan0
```

```
$ sudo ifup wlan0
```

# II. DHCP Server install and setting

```
$ sudo apt-get install dhcp3-server
```

## 1. add `/etc/dhcp/dhcpd.conf`

```
$ sudo nano /etc/dhcp/dhcpd.conf
```

<pre><code>
ddns-update-style interim;
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;
subnet 10.0.0.0 netmask 255.255.255.0 {
  range 10.0.0.5 10.0.0.150;
}
</pre></code>

### [Reference Site]
 * [
ad-hoc wifi network rtl 8188cu](https://www.raspberrypi.org/forums/viewtopic.php?f=36&t=18771)
 * [Ad Hoc setup in RPi 3](https://raspberrypi.stackexchange.com/questions/49660/ad-hoc-setup-in-rpi-3)
 * [Wireless Communication Between Raspberry Pi and Your Computer](https://spin.atomicobject.com/2013/04/22/raspberry-pi-wireless-communication/)