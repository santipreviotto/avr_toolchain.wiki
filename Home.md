## AVR Toolchain

### Getting Started

First download the repository [avr-toolchain](https://gitlab.com/santipreviotto/avr-toolchain.git) and then go to the repository directory.

Then you need to give privileged permissions to the serial port. It is done with the following commands:

This command is first copied to view all ports. Now the arduino is connected and the previous command is rewritten. To see what name is assigned to it.

```
ls /dev/tty*
```

The following line shows under which serial group the port is located.

```
ls -l "your port"
```

For example `/dev/ttyUSB0`. That should display something like this:

```
crw-rw----- 1 root dialout 188, 0 Apr  9 18:18 /dev/ttyUSB0
```

The only part that matters is the one that shows `dialout`, the group.

Bearing that in mind, continue with:

```
sudo usermod -a -G "the previously displayed group" "your user" 
```

Then, reboot the system to make this change effective.

A requirement that you need to have previously installed is [docker](https://docs.docker.com/engine/install/) and follow the [post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/). Then move to `avr-toolchain/src` and type `make` or `make dockeride` for enter to [docker image](https://hub.docker.com/r/santipreviotto/avr-utils), if not installed it will be installed automatically. Once inside with `make build` it is compiled, with `make lint` the syntax is checked, with `make flash` the .hex is burned in the microcontroller and with `make clean` the binary and the generated output files are deleted .

### Configuration in to Makefile

You need to configure the constants defined within the makefile. According to the available avr microcontroller, the following parameters are used.

##### Arduino Nano board

```
DEVICE = atmega328p
BAUD = 57600
PORT = /dev/ttyUSB0
PROGRAMMER = arduino
```

##### Arduino Uno board

```
DEVICE = atmega328p
BAUD = 115200
PORT = /dev/ttyACM0
PROGRAMMER = arduino
```

##### Arduino Mega board

```
DEVICE = atmega2560
BAUD = 115200
PORT = /dev/ttyUSB0
PROGRAMMER = wiring
```

##### LORa 32u4 II BsFrance board

```
DEVICE = atmega32u4
BAUD = 57600
PORT = /dev/ttyACM0
PROGRAMMER = avr109
```