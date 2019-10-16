## Install required packages
```
sudo apt update
sudo apt install -y git devscripts build-essential debhelper libusb-1.0-0-dev lighttpd
sudo apt install -y librtlsdr-dev pkg-config dh-systemd libncurses5-dev libbladerf-dev
```

## Get the source:

```
git clone https://github.com/flightaware/dump1090.git
cd dump1090
git pull -f
git checkout -f
```

## Build and install the package:

```
rm ../dump1090-fa_*.deb
dpkg-buildpackage -b
sudo dpkg -i ../dump1090-fa_*.deb
```

