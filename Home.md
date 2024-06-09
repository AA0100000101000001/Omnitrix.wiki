Welcome to the Omnitrix wiki!

# Introduction
This wiki has documentation for the project, the roadmap that will be followed and useful resources.

# Project Objectives
How the project is envisioned in it's final form

## Hardware
* Use of esp32-s3 for the microcontroller
* Display screen with measurements of a smart watch (1.28 inches)
* Touch screen is not necessary
* Rotary mechanism that can control the alien selection. Ideally with four pulses per revolution. The dial will have four holes so light from the LEDs can pass from bellow and so it can rotate infinitely
* Pop up mechanism that can pop up the core with the push of a button. A micro switch facing downwards will be attached to the core so that it can sense when the core is pressed down and another one facing the place of the button so that it can activate along with a latch mechanism outside from the core. The micro switch facing downwards needs to be able to be activated without the core being popped up and the micro switch facing forwards needs to be able to be activated when the core is popped up.
* Buzzer for sound
* RGB LEDs attached to the core bellow the dial. Light can pass through the transparent parts of the core
* USB Type C for re-programming
* On-Off switch for power
* All of the objectives above need to be able to fit in the Omnitrix core
* Battery doesn't need to be able to recharge in the Omnitrix circuit for now but it can be rechargeable. Will try to fit it in the core but it can also be attached somewhere else for easy replacement

## Software
* Settings for testing software and different hardware
* Animation and showcasing of aliens
* Four modes of control
* Sleep mode for power saving, it can wake up by the pop up button and the rotary movement
* Energy system
* Aliens saved in vector so that their order can be changed depending on usage
* More advanced animation with fade outs and smoother transitions

# Prototype Roadmap
## Software
For the software I will mostly focus on some bare essentials to better focus on the hardware:
* Settings for testing software and different hardware
* Animation and showcasing of aliens
* Four modes of control
* Sleep mode for power saving
## Hardware
I have found three ways a prototype can be build. Here they are measured by difficulty:
### V0. Use of Esp32-S3-Pico shield
Use of Esp32-S3-Pico by Waveshare and custom shields. The board shield has the battery, an on-off switch and jst connector for the pins that connects to the peripheral PCB. The peripheral PCB has a hole for the screen board wires (the wire pin connector is down) so that it can move up and down. It also has a buzzer, a dual hall effect sensor and two buttons. The select button is below the screen.
#### PCBs that need to be designed for testing:
- [ ] Lipo battery step-down PCB
#### PCBs that need to be designed for final:
- [ ] Esp32-S3-Pico shield with battery
- [ ] Peripheral shield
### V1. Use of esp32-s3 LCD 1.28 and custom shield
Use of [ESP32-S3-LCD-1.28](https://www.waveshare.com/wiki/ESP32-S3-LCD-1.28) by Waveshare and a custom shield for it's 1.27 mm header pins. It can be a good starting point to test the MCU in a small board. For the rotary mechanism a dual hall sensor and magnets with a bearing will be used. The micro switches can be placed the way they are described above. Some pins are connected to an accelerometer/gyroscope so they are kind of limited. Will not test the battery and won't add LEDs for this one. <br>
#### PCBs that need to be designed for testing:
- [ ] Test PCBs for SMD micro switches (To test the correct connection for active high implementation)
- [ ] Testing shield for the Esp32-S3 LCD 1.28 Inch board (Header conversion to 2.54 mm)
#### PCBs that need to be designed for final:
- [ ] Omnitrix shield for the Esp32-S3 LCD 1.28 Inch board
### V2. Use of a custom esp32-s3 board with parts from the market
Use of a ready LCD display with board and a rotary encoder that is used in some smart knobs. The custom board will be based on the [ESP32-S3-LCD-1.28](https://www.waveshare.com/wiki/ESP32-S3-LCD-1.28) board. [Esp32-s3r2 Dev Board](https://www.waveshare.com/wiki/ESP32-S3-Pico) can be used to test the MCU. Will also test with a battery on this one and later will try LEDs.
#### PCBs that need to be designed for testing:
- [ ] Lipo battery step-down PCB
- [ ] Test PCBs for SMD micro switches (To test the correct connection for active high implementation)
- [ ] Test PCDs for DMG1012T-7 (for LCD) and ME6217C33M5G (for battery) to test these specific components that are not through hole
- [ ] Bare minimum Esp32-S3 board
#### PCBs that need to be designed for final:
- [ ] Esp32-S3 round Omnitrix board
- [ ] Battery PCB that connects to the board
### V3. Use of a custom esp32-s3 board that is connected to a custom LCD Display board
Use of a custom LCD Display board that also has a dual hall effect sensor for rotary. It will be connected to the custom esp32-s3 board that has on-off switch, USB for programming, external flash, buzzer, micro switches, LEDs and battery monitoring circuit (no recharging for now).
#### PCBs that need to be designed for testing:
- [ ] Lipo battery step-down PCB
- [ ] Test PCBs for SMD micro switches (To test the correct connection for active high implementation)
- [ ] Test PCDs for DMG1012T-7 (for LCD) and ME6217C33M5G (for battery) to test these specific components that are not through hole
- [ ] LCD Display with dual hall effect sensor (2.54 mm pin headers that can be placed on a breadboard)
- [ ] Bare minimum Esp32-S3 board
#### PCBs that need to be designed for final:
- [ ] Esp32-S3 round Omnitrix board
- [ ] LCD Display with dual hall effect sensor
- [ ] Battery PCB that connects to the board

