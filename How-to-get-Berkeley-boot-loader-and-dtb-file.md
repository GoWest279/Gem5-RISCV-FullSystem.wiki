1. RISCV-tool-chain
1.1 Get code
mkdir riscv-linux

cd riscv-linux/

git clone --recursive https://github.com/riscv/riscv-gnu-toolchain
1.2 Compile
sudo apt-get install autoconf automake autotools-dev curl libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev
cd riscv-gnu-toolchain
./configure --prefix=/opt/riscv --enable-multilib
make newlib -j8
make linux -j8
export PATH=$PATH:/opt/riscv/bin
export RISCV=/opt/risc
2. RISCV-qemu
cd..
git clone https://github.com/john-liu2039/riscv-qemu-2039.git
cd riscv-qemu-2039
./configure --target-list=riscv64-softmmu,riscv32-softmmu
make -j8
sudo make install
3. RISCV-linux
cd..
git clone https://github.com/john-liu2039/riscv-linux-2039.git
cd riscv-linux-2039
git checkout riscv-linux-4.14
cp ../busybear-linux/conf/linux.config .config
make ARCH=riscv olddefconfig
make ARCH=riscv vmlinux -j8
4. Berkeley Boot Loader + Linux
cd..
git clone https://github.com/john-liu2039/riscv-pk-2039.git
cd riscv-pk-2039
mkdir build
cd build
../configure --enable-logo --host=riscv64-unknown-elf --with-payload=../../riscv-linux-2039/vmlinux
make -j8
5. Dump dtb
qemu-system-riscv64 -nographic -machine virt,dumpdtb=cpu.dtb -kernel bbl



