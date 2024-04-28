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
* Pop up mechanism that can pop up the core with the push of a button. A micro switch facing downwards will be attached to the core so that it can sense when the core is pressed down and another one facing the place of the button so that it can activate along with a latch mechanism outside from the core. The micro switch facing downwards needs to be able to be activated without the core being popped up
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
* Sleep mode for power saving
* Energy system
* Aliens saved in vector so that their order can be changed depending on usage
* More advanced animation with fade outs and smoother transitions

# Prototype Roadmap
I have thought three ways a prototype can be build. Here they are measured by difficulty:
## Use of esp32-s3 LCD 1.28 and custom shield
Use of [ESP32-S3-LCD-1.28](https://www.waveshare.com/wiki/ESP32-S3-LCD-1.28) by Waveshare and a custom shield for it's 1.27 mm header pins. Will not test the battery
## Use of a custom esp32-s3 board with parts from the market
## Use of a custom esp32-s3 board with custom LCD Display shield

