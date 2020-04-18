## Install required packages:

```
sudo apt update
sudo apt install -y git build-essential debhelper libusb-1.0-0-dev
sudo apt install -y librtlsdr-dev librtlsdr0 pkg-config dh-systemd 
sudo apt install -y libncurses5-dev lighttpd
```

## Compile and install readsb:

```
cd /tmp
rm /tmp/readsb -rf
git clone --depth 1 https://github.com/Mictronics/readsb.git -b dev
cd readsb
sed -i -e 's/, libblade.*//' debian/control
rm ../readsb_*.deb
dpkg-buildpackage -b --build-profiles=rtlsdr --no-sign
sudo dpkg -i ../readsb_*.deb
```

If you want to use the `--enable-biastee` function, replace the line before the last one with this line:
```
dpkg-buildpackage -b --build-profiles=rtlsdr,biastee --no-sign
```

-----

## Install the rtl-sdr udev rules
```
wget -O /tmp/rtl-sdr.rules https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/osmocom-rtl-sdr.rules
sudo cp /tmp/rtl-sdr.rules /etc/udev/rules.d/
sudo reboot
```

### webinterface: http://192.168.XX.YY/radar

In your browser, use the IP address of your Pi and add /radar at the end to view the webinterface.


### configuration:

```
sudo nano /etc/default/readsb
# make changes, save with Ctrl-O and enter, exit with Ctrl-X
sudo systemctl restart readsb
```

#### example configuration for net-only mode:

Change the RECEIVER_OPTIONS line to this:
```
RECEIVER_OPTIONS="--net-only --net-connector 192.168.2.7,30005,beast_in"
```
The IP address / port is where your beast data source is.

### wiedehopf's dev branch

Only use this if you really know what you're doing and need this branch for some reason.

```
cd /tmp
rm /tmp/readsb -rf
git clone --depth 1 https://github.com/wiedehopf/readsb.git -b dev
cd readsb
sed -i -e 's/, libblade.*//' debian/control
rm ../readsb_*.deb
dpkg-buildpackage -b --build-profiles=rtlsdr --no-sign
sudo dpkg -i ../readsb_*.deb
```


### replacing dump1090-mutability on the 1.28 adsbx image:

```
cd
rm -rf readsb
git clone --depth 1 https://github.com/Mictronics/readsb.git -b dev
cd readsb
sed -i -e 's/, libblade.*//' debian/control
rm ../readsb_*.deb
dpkg-buildpackage -b --build-profiles=rtlsdr --no-sign
sudo dpkg -i ../readsb_*.deb
sudo systemctl disable --now readsb
wget -O /home/pi/adsbexchange-dump1090_maint.sh https://raw.githubusercontent.com/wiedehopf/adsb-scripts/master/adsbexchange-dump1090_maint.sh
chmod 755 /home/pi/adsbexchange-dump1090_maint.sh
sudo reboot
```
