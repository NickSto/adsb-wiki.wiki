Condensed information mainly from: https://discussions.flightaware.com/t/odroid-n2-airspy-now-running/48505

Getting airspy-conf or fr24feed/planefinder to run on the Odroid N2 requires a few extra steps:

```
sudo dpkg --add-architecture armhf
sudo apt update
sudo apt dist-upgrade
sudo apt install libc6:armhf libstdc++6:armhf libusb-1.0-0:armhf
sudo ldconfig
```

Now try installing dump1090-fa, this might not work:
```
cd /tmp
wget -q -O /tmp/repository.deb http://flightaware.com/adsb/piaware/files/packages/pool/piaware/p/piaware-support/piaware-repository_3.7.1_all.deb
sudo dpkg -i /tmp/repository.deb
sudo apt update
sudo apt install dump1090-fa
sudo apt install pia
```

If it doesn't work, you will have to compile dump1090-fa from source: [[Building dump1090-fa from source]]

Try installing piaware:
```
sudo apt install piaware
```
If it doesn't work: [[Building piaware from source]]
