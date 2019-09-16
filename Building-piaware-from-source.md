## Install required packages
```
sudo apt install -y git devscripts build-essential debhelper  
sudo apt install -y tcl8.6-dev autoconf python3-dev python3-venv  
sudo apt install -y virtualenv dh-systemd zlib1g-dev tclx8.4  
sudo apt install -y tcllib tcl-tls itcl3 net-tools 
sudo apt install -y libboost-system-dev libboost-program-options-dev 
sudo apt install -y libboost-regex-dev libboost-filesystem-dev
```

## Get the source:

```
git clone https://github.com/flightaware/piaware_builder.git  
cd  piaware_builder
git pull -f
git checkout -f
```

## Build and install the package:

```
./sensible-build.sh stretch
cd package-stretch
rm ../piaware_*.deb
dpkg-buildpackage -b
sudo dpkg -i ../piaware_*.deb
```