Welcome to the OSFabless wiki!

## Submodule
- ucb-bar/chipyard
- efabless/openlane

### chipyard
https://chipyard.readthedocs.io/en/latest/

#### Tutorial (Ubuntu-20.04)

if you got error, check below link.  
https://chipyard.readthedocs.io/en/latest/Chipyard-Basics/Initial-Repo-Setup.html#initial-repository-setup

```
#!/bin/bash

sudo apt-get update
sudo apt-get upgrade

set -ex

sudo apt-get install -y build-essential bison flex
sudo apt-get install -y libgmp-dev libmpfr-dev libmpc-dev zlib1g-dev vim git default-jdk default-jre
# install sbt: https://www.scala-sbt.org/release/docs/Installing-sbt-on-Linux.html
echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
curl -sL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x2EE0EA64E40A89B84B2DF73499E82A75642AC823" | sudo apt-key add
sudo apt-get update
sudo apt-get install -y sbt
sudo apt-get install -y texinfo gengetopt
sudo apt-get install -y libexpat1-dev libusb-dev libncurses5-dev cmake
# deps for poky
sudo apt-get install -y python3.8 patch diffstat texi2html texinfo subversion chrpath git wget
# deps for qemu
sudo apt-get install -y libgtk-3-dev gettext
# deps for firemarshal
sudo apt-get install -y python3-pip python3.8-dev rsync libguestfs-tools expat ctags
# install DTC
sudo apt-get install -y device-tree-compiler

# install autoconf
sudo apt-get install -y autoconf

# install verilator
git clone http://git.veripool.org/git/verilator
cd verilator
git checkout v4.034
autoconf && ./configure && make -j$(nproc) && sudo make install
```
------
```
git clone https://github.com/OSFabless/OSFabless.git
cd OSFabless/chipyard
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