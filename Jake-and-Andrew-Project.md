# Abstract
Vector Network Analyzers are used to test component specifications and verify design simulations to make sure systems and their components work properly together. These devices are very useful during while designing circuits that have various components that must interact with each other. However, vector network analyzers are very expensive; in the thousands of dollars range. Dr. Frohne wanted to design and build a vector network analyzer that would provide accurate results while being affordable. For the past few years, he has been trying to improve his VNA design by assigning the VNA as a class project. Picking up from the progress made by previous classes, the goal has to been to reduce the noise during high frequency testing that is causing poor performance. The main attempts at a solution are a combination of hardware and software improvements.

# Project Definition
This project has been in development for a few years now; being worked on by Dr. Frohne's "ENGR 357" classes each spring quarter. The project goal was to design, improve, and calibrate a "Vector Network Analyzer", VNA, device. The previous classes from years before had come far with their designs with each year improving the previous. Now, picking up where the previous year left off, testing needs to be done to determine how the VNA can be improved to be an accurate and reliable device as its purpose is a precision measurement tool.

# Initial Testing
In order to begin testing, a PCB from a previous design needed to be assembled and attached to an MSP432. Shown below is the schematic of the design and the PCB layout:
### Schematic of Revision 0.4 (Original)
[[/images/JandA/Schematic04.PNG|Schematic]]
### PCB Layout of Revision 0.4 (Original)
[[/images/JandA/PCB04.PNG|PCB design]]
### Initial Hardware Troubleshooting
After the PCB was assembled, software testing was conducted as described below; however, the ref was not receiving any information. First, the software was checked to ensure it was properly configured since it was possible that the data being sent to the board was not reaching the ADC due to not being configured properly; however, this didn't seem to be the case. Since the software seemed to be working properly the next step was to test the PCB at each test point. Testing showed proper waveforms on the oscilloscope at the first two test points and on the oscillator itself. However, when testing the pins on the mixer, the results were not as desired. It was found that there was a two solder bridges on the mixer and one solder bridge on the other mixer. Once the solder bridges were fixed, the correct data was now being measured in CCS.
### Initial Software Configuration
The board needed to be tested after the build was complete to verify it was assembled correctly. Since the PCB is driven by the MSP432, which is a Texas Instruments development board, "Code Composer Studios", CCS, was used during software development. To get started, an "Energia" sketch designed by Dr. Frohne was imported to CCS, this allowed CCS to know exactly how the MSP432 development board is configured and its exact specifications. This is important because when writing code for the MSP432, if a specific component or GPIO pin is referenced, CCS needs to know where and how to send signals to the specified references. Next the MSP432 with the PCB attached is flashed with the VNA program designed by Dr.Frohne and the previous class. This software tells the MSP432 how to interact with any information that it receives and how to interact with PCB. To ensure that the PCB was assembled correctly and the software was properly flashed, an "Octave" script was run, which sends data to the VNA. To check whether the VNA is receiving the data, the ADC on the MSP432 can be measured in CCS. The ADC input is known as "ref" in the VNA software. During initial testing, the ref can be plotted in CCS and should look like a sine wave; showing the device was assembled correctly and properly flashed.
### Conclusion
After building the PCB, fixing hardware issues, and the first run of the [software](https://github.com/frohro/WWU-VNA/tree/master/2018%20Simple%20VNA) was done. Measurements were taken using the python script [TestTime.py](https://github.com/frohro/WWU-VNA/tree/master/Python) on the revision 0.4 board. It was found that the measurements were not very repeatable. This sparked testing revision 0.4 for the accuracy of the ADC, noise from processor or other source, aliasing, and the efficiency of components used. 

# ADC Accuracy
The first test that was done was to determine the accuracy of the ADC converter. This was done by putting a DC power supply into pins A14 and A13 on the MSP432P401R. Then running a python script to run the command (^TIME,1000000$) and collect data from the MSP. Using the data it sent back a standard deviation and average were found at various input voltages and are outlined in the table below.
[[images/JandA/ADCTest.PNG]]
### Conclusion
Therefore it was concluded that the ADC was not the issue since it was giving such accurate readings. 
### Suggestions
The power supply for DC had a very low impedance which is not reflective of our board. Therefore it was a good test for the accuracy of the ADC but not not very characteristic of our board. The next test to be done would be to use a 50 Ohm sinusoidal source at varying IF frequencies in order to see how well the ADC will perform under conditions closer to that of our board. 

# Noise
## Shielding
The simplest source of noise that we could think of was noise coming from the processor. Since the board is mounted above the MSP432 and many of the low pass filtering components are on the bottom of the revision 0.4 board it is possible that clocking frequency of the processor was leaking into the low pass filter. To test this theory a grounded piece of aluminum was placed in between the processor and the bottom of the board. One test using the [python](https://github.com/frohro/WWU-VNA/tree/master/Python/Test/TestTIme.py) script determined that there was a slight improvement. It was not investigated further as changes to the new board would just include moving all components on the bottom of the board to the top of the board. This was a very easy implementation and can be seen in revision 0.5. 
### Conclusion
The use of the aluminum foil shielding proved effective. Therefore, all components on the bottom of the board were moved to the top of the board to better establish a ground plate on the layer closest to the MSP432 processor. 
### Suggestions
The investigation of the aluminum foil test were not very extensive so for the future perhaps more concrete evidence could be found. 
## Ferrite Beads
[[/images/JandA/compare_new.PNG]]
