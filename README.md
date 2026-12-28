# custom-epaper-ereader
 
Designing a custom e-reader based on the ESP32-S3 microcontroller.
 
![pcb design](https://github.com/rafailpapastamou/custom-epaper-ereader/blob/main/pics/pcb.png)
 
> **Status: unfinished and on pause.** The firmware is not complete, the PCB has not been ordered or tested, and there is no case yet. I plan to continue this project when I have time available.
 
## Info and Features
 
- 4.2" Waveshare e-ink display, 400×300
- ESP32-S3-WROOM-1 (N16R8)
- microSD card slot (SPI)
- 5 navigation buttons (up, down, left, right, menu), plus reset and boot
- USB-C with ESD protection
- LiPo battery with on-board charging (BQ24073)
- 3.3 V regulator (AP2114H)
- Battery voltage and charging status monitoring
- E-paper boost circuit and 24-pin FPC connector
- Test points for debugging
 
## Phases of Creation
 
### Phase 1: testing everything on a breadboard and programming the firmware
 
I first wired the main parts together on a breadboard to test them and start writing the firmware.
 
![breadboard](https://github.com/rafailpapastamou/custom-epaper-ereader/blob/main/pics/breadboard.jpg)
 
#### Item list
 
- ESP32-S3 development board (ESP32-S3-WROOM module, dual core 240 MHz, 2.4 GHz Wi-Fi, 32 MB flash, 16 MB PSRAM)
- 4.2" 400×300 e-paper display module (SPI)
- Micro SD card reader module (SPI)
- 5x buttons (for navigation)
 
### Phase 2: designing the custom PCB
 
I designed the schematic and the board in KiCad, turning the breadboard setup into a single two-layer PCB:
 
1. Drew the schematic: power, charging, USB-C, microSD, display circuit, buttons and the ESP32-S3.
2. Placed the components, with the display on the back and the electronics and battery on the front.
3. Routed the tracks and added ground planes.
4. Reviewed the design and ran the Design Rules Check (DRC) to find and fix problems.
 
### What's left to do
 
- [ ] Finish the PCB checks
- [ ] Order the PCBs and components
- [ ] Assemble and test the board
- [ ] Finish the firmware
- [ ] Design and 3D print a case
 
## Use of my code or files
 
You're free to use my code and my design files. Everything is open source.
 
Please keep in mind that the hardware is **untested**, so check the design carefully before ordering it.
 
