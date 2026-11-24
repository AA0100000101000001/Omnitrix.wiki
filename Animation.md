# Precompiled Animation

## Memory test
From a test on the main project:
- Free Internal Heap: 297860
- Min Free Internal Heap: 292712
- Total PSRAM Size: 2097152
- Free PSRAM: 2093384
That means free PSRAM is 2 MB and free flash is 297 KB

## Time test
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

# Procedural Animation

<img width="240" height="240" alt="omnitrix-start" src="https://github.com/user-attachments/assets/4734d59a-c219-407e-a7cc-b3d69cc09681" />

## Time test
This is the speed of the animation frames in 80Mhz:
```C


````


must add sidebar for the pages
