## General Description

![image](https://github.com/SequentMicrosystems/SmartFan-rpi/assets/63238534/c94d614e-ddbf-4dd0-9ad9-9b64f4ef3d8c)

The Smart Fan is the most elegant, compact and inexpensive cooling
solution for your Raspberry Pi. It has the form factor of the Raspberry
Pi HAT. It receives commands from Raspberry Pi through the I2C
interface. A step-up power supply converts the 5 Volts provided by
Raspberry Pi to 12 Volts, ensuring precise speed control. Using pulse
width modulation, it powers the fan just enough to maintain a constant
temperature of the Raspberry Pi processor.

The Smart Fan preserves all the GPIO pins, allowing any number of cards
to be stacked on top of Raspberry Pi. If another add-on card has to
dissipate power, a secondary Smart Fan can be added to the stack.

## Features

- 40x40x10mm fan with 6 CFM airflow
- Step-up 12V power supply for precise fan speed control
- PWM Controller modulates the fan to keep constant Pi temperature
- Draws less than 100mA of power
- Fully stackable allows adding other cards to Raspberry Pi
- Uses only I2C interface, leaves full use of all GPIO pins
- Super quiet and efficient
- All mounting hardware included: brass stand-offs, screws and nuts
- Command line, Node-RED, Python drivers

## What's in Your Kit

1. Smart Fan add-on card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/SmartFan-rpi/assets/63238534/5f63be72-b5f5-46d0-b5c8-c322b2ba26d0)

2.40x40x10mm fan with mounting screws

![image](https://github.com/SequentMicrosystems/SmartFan-rpi/assets/63238534/740ff745-6c7d-4c16-8143-c8923fc264a4)


3.Mounting hardware
    - Four M2.5x19mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/SmartFan-rpi/assets/63238534/1fcd1928-185e-417a-b715-6fd8642665a2)


## Quick Start-up Guide

1. Plug your Smart Fan Card on top of your Raspberry Pi and power up the system

2. Enable I2C communication on Raspberry Pi using raspi-config.

3. Install the Smart Fan software from github.com:

```bash
cd
git clone https://github.com/SequentMicrosystems/SmartFan-rpi.git
cd SmartFan-rpi
sudo make install
```

4. Run the software:
```bash
fan
```

> The program will respond with a list of available commands.


## Board Layout

The Smart Fan comes with appropriate mounting hardware. All surface
mount components are installed on the bottom. The fan is power from the
Raspberry Pi GPIO connector and it draws less than 100mA. One or two
fans can be installed on each Raspberry Pi. If the second fan is
present, a jumper has to be installed on connector J4.


## Block Diagram

![image](https://github.com/SequentMicrosystems/SmartFan-rpi/assets/63238534/70a7ba81-0567-4a21-a53f-2bda8dfbbcea)


## Power Requirements

The Smart Fan is powered from the Raspberry Pi GPIO connector. It draws
less than 100mA at 5V. The fan is powered by the on-board 12V step-up
power supply which permits precise speed control.


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/SmartFan-rpi/assets/63238534/60b1a4b2-40e3-4b5e-a94f-e4ea8294dd1b)

- The Smart Fan has the same form factor with the Raspberry Pi HAT.


## Software Setup

1. Have your Raspberry Pi ready with the [latest OS](https://www.raspberrypi.com/software/).

2. Enable I2C communication:
```bash
sudo raspi-config
```

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4b93204a-8db0-468b-a18e-b60b4f5c4a14)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/affc465d-70b1-48da-9c72-4738f5d4d634)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/e6b73bcf-a14a-4588-b693-0d00064c00dd)

3. Install the `fan` software from github.com:

```bash
cd
git clone https://github.com/SequentMicrosystems/SmartFan-rpi.git
cd SmartFan-rpi
sudo make install
```

4. Run the software:
```bash
fan
```
> The program will respond with a list of available commands.

- Run `fan -h` for online help.

- After installing the software, you can update it to the latest version with the commands:
```bash
cd ~/SmartFan-rpi
git pull
sudo make install
```

## Smart Fan Software

The Smart Fan can be controlled from any program using simple Command Line Python functions.
A Node-Red interface let's you set and monitor the temperature from the browser. The software can
maintain the temperature history in a log file which can be plotted in Excel, an example loop can be
found at github.com:

https://github.com/SequentMicrosystems/SmartFan-rpi/tree/main/python/examples

#### Controlling The Fan Speed

Since the Smart Fan is slave to the I2C interface, Raspberry Pi must tell it what to do. Command line and
Python functions are available to control the fan speed. Raspberry Pi needs to monitor the processor
temperature and control the fan speed accordingly. A PID loop sample program can be downloaded
from GitHub. In case of malfunction, if the temperature exceeds a safe limit, Raspberry Pi must shut
itself off to prevent burnout.

#### Self Test

The Smart Fan has a LED controlled by the local processor. At power up, the processor powers up the
fan for 1 second, so the user can make sure the system is functional. The on board LED shows the status
of the fan. When the fan is off, the LED blinks 1 time per second. When the fan is turned on, the LED
blinks between 2 to 10 times per second, proportional with the speed of the fan