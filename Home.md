Welcome to the OSFabless wiki!

## Submodule
- ucb-bar/chipyard
- efabless/openlane

### chipyard
https://chipyard.readthedocs.io/en/latest/

#### Tutorial (Ubuntu-20.04)

if you got the error, check the below link.  
https://chipyard.readthedocs.io/en/latest/Chipyard-Basics/Initial-Repo-Setup.html#initial-repository-setup

```
#!/bin/bash

# apt update / upgrade
sudo apt update
sudo apt upgrade -y

# install prerequisites
sudo apt install -y git make autoconf g++
sudo apt install libglib2.0-dev
sudo apt install libpixman-1-dev

set -ex

sudo apt install -y build-essential bison flex
sudo apt install -y libgmp-dev libmpfr-dev libmpc-dev zlib1g-dev vim git default-jdk default-jre
# install sbt: https://www.scala-sbt.org/release/docs/Installing-sbt-on-Linux.html
echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
curl -sL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x2EE0EA64E40A89B84B2DF73499E82A75642AC823" | sudo apt-key add
sudo apt update
sudo apt install -y sbt
sudo apt install -y texinfo gengetopt
sudo apt install -y libexpat1-dev libusb-dev libncurses5-dev cmake
# deps for poky
sudo apt install -y python3.8 patch diffstat texi2html texinfo subversion chrpath git wget
# deps for qemu
sudo apt install -y libgtk-3-dev gettext
# deps for firemarshal
sudo apt install -y python3-pip python3.8-dev rsync libguestfs-tools expat ctags
# install DTC
sudo apt install -y device-tree-compiler

# install verilator
git clone http://git.veripool.org/git/verilator
cd verilator
git checkout v4.034
autoconf && ./configure && make -j$(nproc) && sudo make install
```
------
```
git clone https://github.com/OSFabless/OSFabless.git
cd OSFabless
git submodule update --init chipyard
cd chipyard
./scripts/init-submodules-no-riscv-tools.sh
```
------
```
./scripts/build-toolchains.sh riscv-tools # for a normal risc-v toolchain
```
------
```
source ./env.sh
```
------
```
cd sims/verilator
make debug
./simulator-chipyard-RocketConfig-debug -v rv64ui-p-add.vcd $RISCV/riscv64-unknown-elf/share/riscv-tests/isa/rv64ui-p-add
```