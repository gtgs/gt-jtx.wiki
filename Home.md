# gt-jtx
What is gt-jtx? I feel it's cool to control an airplane with a 3d joystick rather than gimbals. It's intuitive and real aircraft pilots (or those trained on MSFS) can appreciate. See Yoke and HOTAS ("Hotass")

After a good amount of self provocation, I embarked on the journey of doing a joystick based 4 analog and 1 digital channels transmitter for controlling Airplanes. Additionally, this system needs to have a basic menu system, settings (Expo/Dr, Rev etc..) and a monitor

## How does it work?
The gt-jtx uses a 3d joystick for controlling an RC airplane. The X axis map to ailerons (roll), Y to Elevator (pitch) and the joystick grip twist/Z axis map to Rudder (Yaw) control. The throttle control has a separate pot on the base of the joystick. Digital push buttons 5-12 on the joystick base are trim switches for the four channels and pressing unique combos on these switches along with power switch navigates through the menu and settings screen.

## ATMEGA 8 Version - V1.0 Available
m8 is a basic version with support upto 4 analog and 1 digital channel.

As of now the microcontroller (ATMEGA 8) generates a PPM stream based on the inputs it receives from the pots. This input can be fed to your choice of radio module or to the trainer port of your Tx. My setup is currently hooked up to an FrSky Tx Module. While on the home screen, press menu and you will be taken to the menu system navigable and settings changed via the trim keys

Everything on the menu system and other items are shown on a LCD display mounted to the joystick.

You can clone the repo, build and flash the firmware to the ATMEGA chip. For having this setup, you'll need:

* A 3D joystick such as thrustmaster
* A Breakout board to fit the joystick: The brains of the joystick are on the same circuit board as the trim switches. We will need to rip out the brain and create our own board using the same micro push switches. Hardware Schematic Board Layout. Right Click > Save Link as... (This breakout board depends on the joystick used so if you plan to use a different joystick, this download might be of little use.
* The gt-jtx board fabricated. This is simple if you know PCB etching, if not, its fun learning. Checkout the hardware section for schematics and pcb layout
* An ATMEGA 8,
* An LED,
* A 10K resistor,
* A 10K variable POT,
* A 16x2 LCD screen,
* Berg strips, one M/F pair is enough,
* Loads of wires for routing
* A USBASP Atmel programmer. If you have one, good; If not you can send over your chip, I will have it flashed. Usbasp
* A radio module. I use Fr-Sky (bought from hobbyking) but you can use any as long as it has PPM input. Get one here
* m8 version programmed on the ATMEGA 8

## ATMEGA 32 Version - Work in Progress
m32 is a slightly advanced version with support upto 8 analog and 8 digital channel + trims on analog channels.

As of now the microcontroller (ATMEGA 32) generates a PPM stream based on the inputs it receives from the pots. This input can be fed to your choice of radio module or to the trainer port of your Tx. m32 uses a separate unit for configuration and management of the joystick The separate program is Artrix and is available here (coming soon)

## Arduino 2560 Version - V1.2 available
The Arduino 2560 version is a quick build version based on NextSteps RC DIY 2560 design with OpenTx as the firmware. This is not a from the ground-up design, only a hardware motherboard has been added to the original DIY 2560 design for quickly building a super radio on a budget!

You will need:

* Arduino Mega x 1
* 2560 Conversion Shield x 1
* Additional Boards x 1
* 3d joystick x 1
* Rotary Encoders x 2
* 5 way navigation switch x 3
* Linear flat Potentiometer (5k) x 1
* Female Audio Jack (307-5 type) x 1
* Push switch On/Off (DPDT) x 1
* Linear Potentiometers x 4
* Linear Potentiometers caps x 5
* Berg Strips (40 pin) x 10
* JST Connectors 3 pin x 4
* JST Connectors 8 pin x 8
* Frsky DIY kit x 1
* LCD ST7920 x 1
* Toggle Switches (SPDT) x 5
* Toggle Switches (SPTT) x 1
* JST-XH connector set for battery x 1
* Casement for radio x 1
* Socket Head M3 x 8 x 6
* Screws M3 x 10  x 6


# Disclaimer
All you do to your electronics, your models, your stuff, your money or yourself is at your risk. I am relinquished of any responsibilities.