This guide is try to help you to build stepper-ninja from ground step by step.


1. sudo apt update
2. sudo apt install git cmake unzip gcc-arm-none-eabi binutils-arm-none-eabi
3. git clone https://github.com/raspberrypi/pico-sdk
4. cd pico-sdk
5. git submodule update --init
6. export PICO_SDK_PATH=/home/username/pico-sdk _(change username to your user name)_
7. `open .bashrc for editing and in the very end of the file put the same line in the 6. step making the setting remain when restart the machine`
8. cd ~
9. git clone https://github.com/atrex66/stepper-ninja
10. cd stepper-ninja/firmware _(/w5100s-evb-pico if you use older tags before v1.0.3)_
11. mkdir build && cd build
12. cmake ..           _(if you using W5500 use __"cmake -DWIZCHIP_TYPE=W5500 .." for pico2 build add -DBOARD=pico2__)_
13. make               _(this makes the .uf2 file you need to copy to the pico in this directory)_
14. cd ~/stepper-ninja/hal-driver
15. ./install.sh (use __./rip_install__ if your linuxcnc build from source and run in place)

the step 15 is installing the hal driver for linuxcnc (if your linuxcnc is run-in-place i add later a workaround)

you are finished with the installing but you need to add the stepper-ninja hal driver to the machine hal configuration
like this:

loadrt stepgen-ninja ip_address="192.168.0.177:8888"

addf stepgen-ninja.0.watchdog-process servo-thread

addf stepgen-ninja.0.process-send servo-thread

addf stepgen-ninja.0.process-recv servo-thread


the hal driver now loading when you start linuxcnc, if you are get a watchdog error on linuxcnc start, make sure
the W5500 or the w5100s-evb-pico is connected to the network, to troubleshooting try to ping the pico from the terminal
or if you use the w5500 module also check spi connection.
