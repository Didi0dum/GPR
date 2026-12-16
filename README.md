# FMCW Ground-Penetrating Radar
 
A cart-mounted FMCW (Frequency Modulated Continuous Wave) ground-penetrating radar for archaeological survey, built from scratch as my graduation project at TUES (Sofia, Bulgaria).
 
> **Status:** work in progress. The transmitter board is built; the receiver board is designed and about to be sent for manufacturing.
 
## What is it?
 
A radar that sends a 600-800 MHz frequency sweep (200 MHz bandwidth) into the ground and listens for the echoes. Buried walls and foundations reflect part of the signal, and the delay of each echo tells how deep it is. Mounted on a cart and pushed over a site, it should show what is hidden up to about 1-2 m below the surface, without digging.
 
Main parts:
 
- **Transmitter ("FMCW Chirp Source"):** ADF4158 PLL synthesizer + VCO generating the chirp, followed by a power amplifier.
- **Receiver:** LNA, LTC5584 IQ mixer and a differential ADC driver on a custom 4-layer PCB.
- **Digitizer and control:** external AD7380 ADC and a dual-core STM32H7 (NUCLEO-H755ZI-Q).
- **Antennas:** ready-made Vivaldi/dipole antennas for TX and RX.
- **Software:** firmware in C/C++ and a Python pipeline for processing and visualizing the scans.
 
## Why did I make it?
 
Archaeological sites are often surveyed by digging, which is slow and destroys what it finds. Commercial georadars are expensive, so I wanted to understand and build a low-cost one myself, from the RF design to the software. It is also a way to learn radar theory, PCB design and embedded programming on one real system.
 
## How to use it
 
1. **Hardware:** open the KiCad projects (transmitter and receiver are separate projects) to view the schematics and PCBs, or order boards from the gerber files.
2. **Firmware:** build and flash the STM32H7 firmware to a NUCLEO-H755ZI-Q. It configures the ADF4158 chirp and reads samples from the AD7380.
3. **Scanning:** connect the boards and antennas, mount them on the cart and push it along a line over the area.
4. **Processing:** run the Python scripts on the recorded data to turn the echoes into a depth image.
 
## Tech
 
STM32H7 (C/C++), ADF4158, LTC5584, AD7380, KiCad, Python, Git.
 
