# ECE 387 Final Project Wiki
## Introduction
This goal of this project was to make a smart clock using a 64x64 led matrix and an Arduino to control it. This project main problems came from the automatic time and date setting aspect that was one of the final milestones that I wanted to implement. Otherwise it is just a regular clock digital clock that would be much cheaper to buy.


## Implementation
There were three implementations that were developed each building off the other and offering a feature that the last didn't offer. All three implementations used the Arduino Mega as it was the only Arduino board that could adequately drive the matrix as well as drive other chips or peripherals as needed.

### Implementation 1: Arduino Mega and 4 pushbuttons
This implementation was the most rudimentary one created as the user was required to manually set the date and time each time the clock was powered on. This was a great way to get comfortable with the matrix and how it worked. The program file can be found under the name Arduino_No_RTC.ino. The wiring diagram for this setup is as follows:


[Insert video of this implementation] 

### Implementation 2: Arduino Mega, 4 pushbuttons, and an RTC chip
This implementation was the next logical step in building any sort of clock as the RTC chip will save the time date even when the Arduino driving it is powered down through a small watch battery on the board of the chip. This implementation works pretty well however you still have the manually set the time and date the first time it is powered on. The program file can be found under the name Arduino_RTC.ino. The wiring diagram for this is as follows:

[Insert video of this implementation]

### Implementation 3: Arduino Mega and Arduino Nano 33 IOT
This implementation was what I really wanted to create, a system that when powered on automatically fetches the time from an NTP server and prints that time to the LED matrix. The first thing that must be done though is getting internet capability to the Arduino of the two options that were presented to me I chose the Arduino Nano 33 IOT a relatively new board from Arduino coming out over the summer of 2019, but one that had great capabilities and ease of use. Through readily available WiFi libraries for the Arduino. The plan for this implementation was simple, or so I thought. On startup the Arduino Nano would connect to a 2.4Ghz WiFi network and fetch the time from an NTP server, the Nano would then send that data to the Mega and the Mega would convert the UNIX time (time in the form of seconds from January 1st, 1970) to time that humans would understand. There were a few problems with this implementation that I wasn't aware of from the start in the form of serial communication between these two Arduinos and the fact that its a newer board that I wasn't able to find a bunch of information on. 

The first plan for sending the data between the Arudinos was to use software serial as it is a simple implementation and is pretty reliable. This was the first problem that I ran into when making this as the Nano IOT doesn't support software serial which shouldn't be a huge problem as instead of software serial the Nano IOT supports I/O multiplexing basically allowing for the programming of hardware serial ports on specific pins. After I ran into this problem I figured that I can simply use hardware serial communication on the Nano, however when trying to do this the 

## Features
    1. Clock is working and accurate
    2. Date in dd/mm/yr format
    3. Automatic Date and Time fetching
    4. Weather data fetching

## Materials
- Arduino Uno
- 8x32 led matrix (Just for the clock feature)
- 64x64 rgb led matrix (For further functionality)
- Raspberry Pi Model 3 b+
- Corresponding shield for Raspberry Pi