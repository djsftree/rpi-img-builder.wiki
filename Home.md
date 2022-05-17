Welcome to the rpi-img-builder wiki!

to do list

add "isolcpus=3" to cmdline.txt

EtherLab keys
```
wget -qO - "https://download.opensuse.org/repositories/home:/bone11111:/branches:/science:/EtherLab/Debian_Testing/Release.key" | \
  sudo gpg --no-default-keyring --keyring gnupg-ring:/etc/apt/trusted.gpg.d/etherlab.gpg --import
chmod a+r /etc/apt/trusted.gpg.d/etherlab.gpg

curl -fsSL https://download.opensuse.org/repositories/home:/bone11111:/branches:/science:/EtherLab/Debian_Testing/Release.key | \ 
  gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/etherlab.gpg > /dev/null
chmod a+r /etc/apt/trusted.gpg.d/etherlab.gpg
```

Ivestigate LXQT 1.1
```
apt install build-essential cmake git qtbase5-private-dev libqt5svg5-dev \
qttools5-dev libqt5x11extras5-dev libpolkit-qt5-1-dev libkf5guiaddons-dev \
libkf5idletime-dev libkf5screen-dev libkf5windowsystem-dev libkf5solid-dev \
bash libstatgrab-dev libudev-dev libasound2-dev libpulse-dev libsensors4-dev \
libconfig-dev libmuparser-dev libupower-glib-dev libpolkit-agent-1-dev \
libpolkit-qt5-1-dev sudo libexif-dev x11-utils libxss-dev libxcursor-dev \
libxcomposite-dev libxcb-composite0-dev libxcb-damage0-dev libxcb-dpms0-dev \
libxcb-image0-dev libxcb-screensaver0-dev libxcb-util0-dev libxkbcommon-x11-dev \
libdbusmenu-qt5-dev libfm-dev libmenu-cache-dev lxmenu-data gtk-update-icon-cache \
hicolor-icon-theme xdg-utils xdg-user-dirs oxygen-icon-theme openbox-dev \
libxi-dev xserver-xorg-input-libinput-dev libxcb-randr0-dev libxdamage-dev \
libjson-glib-dev libx11-xcb-dev libjson-glib-dev libprocps-dev libxtst-dev

https://github.com/lxqt/lxqt-build-tools.git
mkdir build
cd build
cmake ../lxqt-build-tools -DCMAKE_INSTALL_PREFIX=/usr
make
make install

cd ..

git clone https://github.com/lxqt/lxqt.git
cd lxqt
git submodule init
git submodule update --remote --rebase
LXQT_PREFIX=/usr ./build_all.sh

update-mime-database /usr/share/mime && update-desktop-database -q

```