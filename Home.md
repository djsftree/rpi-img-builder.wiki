Welcome to the rpi-img-builder wiki!

to do list

```

add "isolcpus=3" to cmdline.txt


Ivestigate LXQT 1.1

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
LXQT_PREFIX=/usr ./build_all_cmake_projects.sh


```