# Intro
Welcome to the nuttx for yamama wiki 

This is guide for building and running nuttx for the same70-xplained board.

`$ mkdir nuttx-workspace`

> TODO: explain UART vs USART and why we need a separate UART1.

# Dependencies
## 1- gcc

The default gcc arm toolchain is not working properly, thus it must be installed from the following ppa:

`$ sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`

`$ sudo apt-get update`

`$ sudo apt install gcc-arm-embedded`

## 2-  kconfig
> TODO

`$ git clone https://bitbucket.org/nuttx/tools`

`$ ./configure --enable-mconf`

## 3- openocd

> TODO 

`$ git clone https://github.com/ntfreak/openocd.git`

`$ ./configure --enable-cmsis-dap`

# Sources:

## 1- Nuttx RTOS
The development branch is yamama/master, thus after cloning the projet you should checkout this branch

`$ git clone https://github.com/HackInventOrg/nuttx.git`

`$ cd nuttx`

`$ git checkout yamama/master`

`$ cd ..`

## 2- Nuttx App

> TODO for nuttx-app

# Build

`$ source setenv.sh`

`$ make oldconfig`

`$ cp configs/same70-xplained/nsh/yamama.defconfig .config && make`

# Running

First start the openocd server to be able to load the nuttx binary on the target board: 

`$ ./same70-xplained/tools/oocd.sh $PWD`

open a console on the uart with your favorite terminal emulator (I'm using here cu):

`$ cu -lttyUSB0 -s115200`

And lunch the nuttx with help of gdb/openocd: 

`$ arm-none-eabi-gdb -x configs/same70-xplained/gdbinit`

# References
