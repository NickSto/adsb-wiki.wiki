```
sudo apt update
sudo apt install -y git build-essential debhelper libusb-1.0-0-dev
sudo apt install -y librtlsdr-dev librtlsdr0 pkg-config dh-systemd 
sudo apt install -y libncurses5-dev lighttpd
```

```
git clone --depth 1 https://github.com/Mictronics/readsb.git -b dev
cd readsb
sed -i -e 's/, libblade.*//' debian/control
sed -i -e 's/LIBS = -lpthread/LIBS = -pthread -lpthread/' Makefile
rm ../readsb_*.deb
dpkg-buildpackage -b --build-profiles=rtlsdr
sudo dpkg -i ../readsb_*.deb
```
