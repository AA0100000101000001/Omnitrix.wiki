Documentation for the hardware.

# Components

## Microcontroller

Esp32 is going to be used as it's cheap, can utilize deep sleep and it's fast for use of display.

### Board Comparisons

There are some ready boards with a rotary encoder, an LCD Display and a MCU from the market that can be used. This is a list comparing them on how suitable they are for the project specifications:  

| Board | Pros | Cons |
|----|----|----|
| [ESP32-S3-Touch-LCD-1.28](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-1.28) | LiPo battery charging header | Few free pins to use for peripherals |
| | Touch Display | No Rotary Encoder |
| [M5Dial](https://docs.m5stack.com/en/core/M5Dial)| Rotary Encoder | Bulky size |
| | Buzzer | Can't add support to this code (Hey I should probably use this board in the future) |
| | Under-screen button| Unusual connector for pins |
| | Built-in charging circuit| | 
| | Touch Display | | 
| | Free pins to use for peripherals | |
| | Touch Screen | | 
| [MaTouch ESP32 Rotary](https://www.makerfabs.com/matouch-esp32-s3-rotary-ips-display-with-touch-2-1-st7701.html) | Rotary Encoder | Too big display screen for a watch |  
| | Touch Screen | Few free pins to use for peripherals | 
| [ZX2D10GE01R](https://www.aliexpress.us/item/3256804935405680.html) | Rotary Encoder | Too big display screen for a watch | 
| [ESP32-S3-LCD-1.28](https://www.waveshare.com/wiki/ESP32-S3-LCD-1.28) | A lot of free pins to use for peripherals | No Embedded Rotary Encoder |
| | LiPo battery charging header | Have to make own PCB shield to use pins |
| | Can make 4 pulse rotary encoder to be more accurate | Have to learn more about electronics | 
| | Cheap price | |

### Chip selection

For the MCU the Esp32-S3R2 chip is going to be used since it is also used in similar boards by Waveshare. The Esp32-S3-Pico Dev Board can be used for testing it. If the code uses up to 4 mb then potentially a ESP32-S3FH4R2 chip can be used in the PCB instead of the ESP32-S3R2 so no additional flash needs to be included.

### Memory Partition

Since the images are going to be saved in program memory no SPIFFS will be needed. The partition can also include setup for Over The Air Updates (OTA).

### Useful Links

[ESP32-S3 Datasheet](https://files.waveshare.com/upload/f/f7/Esp32-s3_datasheet_en_%281%29.pdf) <br>
[ESP32-S3 Technical Reference Datasheet](https://files.waveshare.com/upload/9/9e/Esp32-s3_technical_reference_manual_en_%281%29.pdf) <br>
[Waveshare ESP32-S3-LCD-1.28](https://www.waveshare.com/wiki/ESP32-S3-LCD-1.28) <br>
[Waveshare ESP32-S3-Pico Dev Board](https://docs.waveshare.com/ESP32-S3-Pico)

## LCD Display

The GC9A01 1.28 Inch Round LCD Display is appropriate for the project.

### Useful Links

[GC9A01 Driver Datasheet](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-1.28/GC9A01A.pdf) <br>
[LQ128R-IG01 TFT LCD MODULE Datasheet](https://p.globalsources.com/IMAGES/PDT/SPEC/260/K1192291260.pdf) (Contains mechanical drawing, pin description and electrical characteristics for the LCD Module)

## Micro Switches

### Component Comparisons

### Useful Links

## Rotary Encoder

### The Classic Rotary Encoder

#### Component Comparisons

mechanical, optical, magnetic, and electromagnetic induction

#### Useful Links

[Reliably debouncing rotary encoders with Arduino and ESP32](https://garrysblog.com/2021/03/20/reliably-debouncing-rotary-encoders-with-arduino-and-esp32/)

### Micro Switch Rotary Encoder

An alternative to a rotary encoder using micro switches and 3D printed parts. 

#### Useful Links

[Better rotary encoder | 3D printed](https://www.youtube.com/watch?v=I41c4Bo2q7I)

### Hall Effect Sensor

#### Component Comparisons

#### Useful Links

## Sound

### Component Comparisons

### Useful Links

## LEDs

### RGB LEDs

#### Useful Links

### NeoPixel Ring

#### Useful Links

### IR

#### Useful Links

## Battery

For the testing phase a 18650 Li-on battery can be used. Ideally with protection and marked as 3.7 V. It can be recharged with a battery charger externally. For connection with the Esp32-S3-Pico the VSYS pin can be used as it leads to the MP28164 High efficiency DC-DC buck-boost chip that has 1.2V to 5.5V Input Work Range. 

### Useful Links
[MP28164 Datasheet](https://www.monolithicpower.com/en/documentview/productdocument/index/version/2/document_type/datasheet/lang/en/sku/MP28164GD-Z/document_id/1764)

## Wi-Fi
Wi-Fi can be used to upload the firmware while the ESP32 is inside the Omnitrix case. The ADC2 pins that are connected to the LCD can normally be used as digital pins but not as analog they just need to be initialized as digital pins. 

### Useful Links

# PCB Design

## Useful Links
[PCB Layout Design for Esp32-S3](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html#pcb-layout-design)

# Soldering

## Useful Links