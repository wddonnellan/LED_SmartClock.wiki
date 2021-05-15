# ECE 387 Final Project Wiki
## Introduction
This goal of this project was to make a smart clock using a 64x64 led matrix and an Arduino to control it. This project main problems came from the automatic time and date setting aspect that was one of the final milestones that I wanted to implement. Otherwise it is just a regular clock digital clock that would be much cheaper to buy.

## Pre-Implementation
The first [Video of This Implementation](https://youtu.be/CMVECezWWec)thing that needed to be done before I could start work on this was to get the LED matrix ready to be used with the Arduino. As there are 4096 leds in the 64x64 matrix power draw is way to much for the Arduino to drive. The solution to this problem was a custom USB wiring harness I made so that I could just plug it into my laptop as at peak draw it never drew more current than the USB port could provide. With that being done it was time to start coding

## Implementation
There were three implementations that were developed each building off the other and offering a feature that the last didn't offer. All three implementations used the Arduino Mega as it was the only Arduino board that could adequately drive the matrix as well as drive other chips or peripherals as needed.

### Implementation 1: Arduino Mega and 4 pushbuttons
This implementation was the most rudimentary one created as the user was required to manually set the date and time each time the clock was powered on. This was a great way to get comfortable with the matrix and how it worked. The program file can be found under the name Arduino_No_RTC.ino. The wiring diagram for this setup is as follows:

![Matrix Wiring Guide](https://hackster.imgix.net/uploads/attachments/515139/chart_KTFw80AioY.PNG?auto=compress%2Cformat&w=680&h=510&fit=max)

Also 4 buttons are needed and I chose pins: 50-53

[Video of This Implementation](https://youtu.be/CMVECezWWec)


### Implementation 2: Arduino Mega, 4 pushbuttons, and an RTC chip
This implementation was the next logical step in building any sort of clock as the RTC chip will save the time date even when the Arduino driving it is powered down through a small watch battery on the board of the chip. This implementation works pretty well however you still have the manually set the time and date the first time it is powered on. The program file can be found under the name Arduino_RTC.ino. The wiring diagram for this is the same as the above with the addition of an adafruit PCF8253 with SEL -> PIN 21 and SDA -> 20

[Video of This Implementation](https://youtu.be/Tezphn-OOzU)

### Implementation 3: Arduino Mega and Arduino Nano 33 IOT
This implementation was what I really wanted to create, a system that when powered on automatically fetches the time from an NTP server and prints that time to the LED matrix. The first thing that must be done though is getting internet capability to the Arduino of the two options that were presented to me I chose the Arduino Nano 33 IOT a relatively new board from Arduino coming out over the summer of 2019, but one that had great capabilities and ease of use. Through readily available WiFi libraries for the Arduino. The plan for this implementation was simple, or so I thought. On startup the Arduino Nano would connect to a 2.4Ghz WiFi network and fetch the time from an NTP server, the Nano would then send that data to the Mega and the Mega would convert the UNIX time (time in the form of seconds from January 1st, 1970) to time that humans would understand. There were a few problems with this implementation that I wasn't aware of from the start in the form of serial communication between these two Arduinos and the fact that its a newer board that I wasn't able to find a bunch of information on. 

The first plan for sending the data between the Arudinos was to use software serial as it is a simple implementation and is pretty reliable. This was the first problem that I ran into when making this as the Nano IOT doesn't support software serial which shouldn't be a huge problem as instead of software serial the Nano IOT supports I/O multiplexing basically allowing for the programming of hardware serial ports on specific pins. After I ran into this problem I figured that I can simply use hardware serial communication on the Nano, however when trying to do this no data is ever sent between the Arduinos and the other problem I ran into is that since the Nano IOT is relatively new it doesn't have a lot of support from the community in order to solve problems like this as trying to find any data on other people who've had similar problems. This problem basically killed this implementation as without a way for the Nano to send the time data there was no way to get the clock to work. The simplest fix for this problem would be to use the Arduino UNO WiFi board or a WiFi shield. However the problem I ran into when trying to get an UNO WiFi board was the price of one as I had already sunk close to $100 into this project, and as a broke college student buying parts like this over the course of a project starts to add up.

So as it stands this implementation has an Arduino Nano that connects to a 2.4GHz WiFi connection and then gets the time from an NTP server which is the first half of what I wanted to accomplish, not the entire goal.

## Materials Used
1. 64x64 LED Matrix
2. Arduino MEGA
3. Arduino Nano 33 IOT
4. Adafruit PCF 8253 
5. Pushbuttons
6. Lots of Jumper Wires

## Takeaways
This was a really challenging project at times and it really tested my ability to problem solve as towards the end I ran into problem after problem. It also allowed me to work on some other skills there weren't just programming, and I really enjoyed working on it and have some upgrades to make to it over this summer.