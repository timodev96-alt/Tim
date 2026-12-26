---
Title : "Tim"
Author: "Timothy Fouad"
Description : "-"
Created at: "13th Of December, 2026"
---
# Total time spent on this project: 7 Hours

<p align="right">
  <img src="Media/Journal%20Media/AmazonReceipt.png" alt="Amazon Receipt" width="220" align="right" hspace="12" />
  <img src="Media/Journal%20Media/LampatronicsReceipt.png" alt="Lampatronics Receipt" width="220" align="right" hspace="12" />
</p>

<p>
    Well, Before anything I want to talk a bit about myself and how I decided to start making a Hardware project! So if you don't know me, I'm Timo, a 16-year-old who has been super into tech since I was ~8! I had never built a hardware project before, but one of my friends showed me how cool this field actually is, check his <a href="https://github.com/OmarKamel-7">GitHub</a> :D. So I went straight out and bought a ton of tools and parts to start my journey!... I know I shouldn't just spend 12,000 EGP (that's alot for a 16yo trust...) but I'm just taking the risk and believing that good tools will make my journey alot shorter.
</p>
<br clear="all" />

# Day 1, 13th Of December.. 4H
I'm not really sure if I should count this day but I believe yes cuz today I opened all 32 of my new parts and tools and tested each one individually... Of course I won't use them all in this project, I also drafted the main idea for *Tim*: it will be an RF multi-tool comparable to [Hizmos](https://github.com/Hiktron/Hizmos) (yep yep inspired by my friend Omar :D). and also will contain a Wifi and Bluetooth jammers, Maybe also a Signal Jammer :D

I also pretty much locked in the main parts I'll be using:
- ESP32-38pin (CP2102)
- Serial Character LCD 4x20 Display (i2c)
- 2X NRF24L01 with Antennas
- Micro SD Card Module For
Arduino or MCU
- Joystick Module
- push buttons
- Battery Polymer (3.7V 
1000mAh)

And I might also add:
- RFID Kit 13.56 Mhz Read/
Writer With Card and Tag
- Wireless RF Kit 433Mhz
(Transmitter+Receiver)
- RDM6300 RFID Reader
Module – 125KHZ
- Universal IR Infrared Receiver
TL1838 VS1838B 38Khz - 3Pin
- IR 3mm (Receiver
+Transmitter)Infrared Diode LED

These two lists cover a big portion of the items I ordered so I didn't just buy random electronics, I bought what I thought would help make *Tim* a memorable first project! I didn't get too deep into building today since I spent the whole day testing all the parts.
<p align="center">
  <img src="Media/Journal%20Media/MyMessySetup.jpg" alt="Messy desk after testing 32 parts" width="650" /><br />
  <sub><i>My Messy setup right now!</i></sub>
</p>

---


# Day 2, 25th Of December.. 3H
Today wasn't really a productive day. I tried to fix a dead `20x4 LCD screen` by replacing the `I2C module`, which ended up not working :( ... so that made me think of a better solution rather than buying a new screen. I'll make Tim a device without any built-in input functions and control it using my phone instead!

So I didn't really do much today, though I did make a charging circuit to make Tim portable using a `TP4056 Lithium Battery Charger Board` and a `3.7V 1000mAh LiPo battery`. I also decided to use a multi-MCU connection to control Tim. Not sure if that's practical or not but I wanted to learn how to connect two MCUs (`Raspberry Pi Pico` & `38-pin ESP32`) and it was much easier than I thought... just wired the RX and TX together, let the MCUs share the same ground and BOOM it works!
<p align="center">
  <img src="Media/Journal%20Media/RX-TX_Connection.jpeg" alt="Messy desk after testing 32 parts" width="650" /><br />
  <sub><i>RX-TX Connection between Raspberry Pi Pico and 38-pin ESP32</i></sub>
</p>

---