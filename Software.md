
# Programming

## Useful Links
[Arduino esp32](https://docs.espressif.com/projects/arduino-esp32/en/latest/index.html)  
[Esp32 Performance](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32/api-guides/performance/index.html)

# Mode States

### State Index

# Deep Sleep Mode

## Useful Links

[Esp32 Deep Sleep Arduino IDE Wake Up Sources by randomnerdtutorials](https://randomnerdtutorials.com/esp32-deep-sleep-arduino-ide-wake-up-sources/)  
[System Time - ESP32 System API](https://docs.espressif.com/projects/esp-idf/en/v6.1/esp32s3/api-reference/system/system_time.html)  

# User Input Programming

## Useful Links

# LCD Display Programming

## Animation
From a test on the main project:
- Free Internal Heap: 297860
- Min Free Internal Heap: 292712
- Total PSRAM Size: 2097152
- Free PSRAM: 2093384
That means free PSRAM is 2 MB and free flash is 297 KB

### Animation frames for certain CPU frequencies
This is the speed of the animation frames in 80Mhz:
```C
Time passed since frame: 46
Time passed since frame: 48
Time passed since frame: 50
Time passed since frame: 51
Time passed since frame: 52
Time passed since frame: 53
Time passed since frame: 65
Time passed since frame: 59
Time passed since frame: 55
Time passed since frame: 54
Time passed since frame: 53
```
Animation speed for 160 Mhz:
```c
Time passed since frame: 25
Time passed since frame: 27
Time passed since frame: 29
Time passed since frame: 29
Time passed since frame: 30
Time passed since frame: 32
Time passed since frame: 38
Time passed since frame: 35
Time passed since frame: 33
Time passed since frame: 32
Time passed since frame: 32
```  
Animation speed for 240 Mhz:
```C
Time passed since frame: 18
Time passed since frame: 20
Time passed since frame: 22
Time passed since frame: 23
Time passed since frame: 24
Time passed since frame: 24
Time passed since frame: 30
Time passed since frame: 27
Time passed since frame: 26
Time passed since frame: 26
Time passed since frame: 25
```
- **For 80 Mhz:**  
Average frame rate: 53.00  
Total start_animation time length : 584   
FPS = 1000/53 = 18.8 frames per second  
- **For 160 Mhz:**  
Average frame rate: 31.18  
Total start_animation time length : 344  
FPS = 1000/31.18 = 32 frames per second  
- **For 240 Mhz:**  
Average frame rate: 24.18  
Total start_animation time length : 266  
FPS = 1000/24.18 = 41.4 frames per second  


## Useful Links
[Locating Problems Using Guru Meditation Error Printing](https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/advanced-development/debugging/guru-meditation.html#locating-problems-using-guru-meditation-error-printing)  
[Guru Meditation Error solution for arduino core 3.x](https://github.com/Bodmer/TFT_eSPI/issues/3332#issuecomment-2198238894)  
[Another potential solution for Guru Meditation Error](https://github.com/Bodmer/TFT_eSPI/issues/3464#issuecomment-2330776514)  

# Sound

### Sound Files Index

## Useful Links